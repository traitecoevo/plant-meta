# C++ memory safety and sanitizers

Why this matters in scientific C++: an out-of-bounds read on a state vector, a use-after-free, or undefined behaviour (such as signed integer overflow or casting `NaN` to an unsigned integer) rarely crashes cleanly. More often it silently injects wrong floating-point values or passes on macOS while failing on a Linux HPC node.

This document states the standing rules and CI checks shared across the family's compiled C++ packages (`plant`, `odelia`, `phylloptim`, and `standflammability`).

---

## Standing C++ rules

1. **No manual heap management or unsafe casts in hand-written code.**
   - Avoid `new`, `delete`, `malloc`, `calloc`, `realloc`, `free`, `memmove`, `memset`, `alloca`, `reinterpret_cast`, and `const_cast`.
   - Use stack allocation, `std::vector`, `std::array`, `std::optional`, `std::unique_ptr`, and `std::shared_ptr`.
   - For pointer-identity comparisons, cast both pointers with `static_cast<const void*>` rather than `reinterpret_cast`.
   - Exceptions: generated `RcppR6` / `Rcpp::XPtr` ownership hand-offs (`Rcpp::XPtr<T>(ptr.release(), true)`), vendored third-party libraries (e.g. `XAD`), and standard-compliant bit copying (`std::memcpy` / `std::memcmp` between trivially copyable scalars/arrays).
2. **Never bind R-facing arguments directly to unsigned integers (`size_t`) when `NA` or negative values can arrive.**
   - R's `NA` (`NA_logical_` / `NA_REAL`) converts through `double` (`NaN`) inside `Rcpp::as<size_t>`, triggering undefined behaviour (`static_cast<unsigned long>(NaN)`).
   - Accept `int` at the R boundary, reject `NA_INTEGER` and negative values with `Rcpp::stop(...)`, and only then cast to `size_t` (see `plant::quadrature::QK::from_r` / `QAG::from_r` and `plant::util::index`).

---

## Two-tier CI policy

| Tier | Cadence | What it checks | Where it lives |
|---|---|---|---|
| **1. Container bounds checking** | Every PR & push | Traps out-of-bounds `std::vector` / `std::array` reads and invalid container accesses (`-D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE` on macOS `libc++`; `-D_GLIBCXX_ASSERTIONS` on Linux/Windows `libstdc++`) | CI workflow temporary `R_MAKEVARS_USER` and standalone C++ test commands |
| **2. Sanitizers (`ASan` + `UBSan`)** | Monthly (1st of month) + manual `workflow_dispatch` | AddressSanitizer (out-of-bounds heap/stack access, use-after-free) and UndefinedBehaviorSanitizer (signed overflow, `NaN`-to-int casts, null/misaligned pointers) alongside `_GLIBCXX_ASSERTIONS` | `.github/workflows/sanitizers.yaml` / `sanitizers.yml` (runs R tests inside `rocker/r-devel-ubsan-clang` and R-free C++ suites with `g++`) |

**Why bounds checking is not in `src/Makevars`:** `-D_LIBCPP_HARDENING_MODE` and `-D_GLIBCXX_ASSERTIONS` are standard-library-specific (macOS vs Linux/Windows), add ~1–5% runtime overhead in tight ODE loops, and would affect benchmarks (`benchmarks.yml`) and user/HPC installs. Keeping them in CI's temporary `R_MAKEVARS_USER` keeps shipped `src/Makevars` `--as-cran` clean and zero-overhead.

**Sanitizer CI environment options:**
- `ASAN_OPTIONS=detect_leaks=0:print_stacktrace=1`: R keeps process-lifetime allocations that trip LeakSanitizer on exit, so leak detection is disabled while memory-safety checks remain active.
- `UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1`: turns any undefined-behaviour report into an immediate non-zero failure with a stack trace instead of an ignored warning.

---

## Running locally on macOS

1. **Quickest check — hardened `libc++` only** (works directly with normal R; catches out-of-bounds `[]` indexing):
   Use a temporary `R_MAKEVARS_USER` file (rather than editing `~/.R/Makevars` permanently):

   ```sh
   printf 'CXX20FLAGS += -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE\n' > /tmp/Makevars.harden
   R_MAKEVARS_USER=/tmp/Makevars.harden R CMD INSTALL --no-multiarch -l /tmp/lib-harden .
   ```

   *(R's `Makeconf` compiles C++20 with `CXX20FLAGS` and comments out `$(CXX20FLAGS)` in `SHLIB_CXX20LDFLAGS`, so set `CXX20FLAGS`, not just `PKG_CPPFLAGS`, when using `R_MAKEVARS_USER`.)*

2. **Full ASan + UBSan check on an R package (macOS):**
   Because Homebrew/CRAN R binaries are not linked with ASan, `R CMD INSTALL` must skip its post-install load check (`--no-test-load`), and R must be launched with Clang's ASan runtime preloaded via `DYLD_INSERT_LIBRARIES`:

   ```sh
   cat <<'EOF' > /tmp/Makevars.san
   CXX20FLAGS += -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE -fsanitize=address,undefined -fno-omit-frame-pointer -O1
   CXXFLAGS   += -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_EXTENSIVE -fsanitize=address,undefined -fno-omit-frame-pointer -O1
   SHLIB_CXX20LDFLAGS += -fsanitize=address,undefined -Wl,-rpath,/Library/Developer/CommandLineTools/usr/lib/clang/21/lib/darwin
   SHLIB_CXXLDFLAGS   += -fsanitize=address,undefined -Wl,-rpath,/Library/Developer/CommandLineTools/usr/lib/clang/21/lib/darwin
   EOF

   R_MAKEVARS_USER=/tmp/Makevars.san R CMD INSTALL --no-multiarch --no-test-load -l /tmp/lib-san .

   ASAN_LIB=$(clang++ -print-file-name=lib/darwin/libclang_rt.asan_osx_dynamic.dylib)
   R_BIN="$(R RHOME)/bin/exec/R"
   R CMD /usr/bin/env \
     R_LIBS=/tmp/lib-san \
     TESTTHAT_PARALLEL=false \
     NOT_CRAN=true \
     DYLD_INSERT_LIBRARIES="$ASAN_LIB" \
     ASAN_OPTIONS="detect_leaks=0:detect_container_overflow=0:halt_on_error=1:print_stacktrace=1" \
     UBSAN_OPTIONS="print_stacktrace=1:halt_on_error=1" \
     "$R_BIN" --no-init-file --slave -e 'testthat::test_local(load_package = "installed")'
   ```

   Pass `detect_container_overflow=0` whenever the package crosses `.so` boundaries into uninstrumented packages (such as `Rcpp` or a non-ASan `odelia`) to avoid false-positive `std::vector` container-overflow reports. On Linux, `rocker/r-devel-ubsan-clang` avoids all loader workarounds.

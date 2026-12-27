# beman.movable_box: A non-exposition-only movable-box

<!--
SPDX-License-Identifier: Apache-2.0 WITH LLVM-exception
-->

<!-- markdownlint-disable line-length -->
[![Library Status](https://raw.githubusercontent.com/bemanproject/beman/refs/heads/main/images/badges/beman_badge-beman_library_under_development.svg)](https://github.com/bemanproject/beman/blob/main/docs/beman_library_maturity_model.md#the-beman-library-maturity-model)
[![Continuous Integration Tests](https://github.com/bemanproject/movable_box/actions/workflows/ci_tests.yml/badge.svg)](https://github.com/bemanproject/movable_box/actions/workflows/ci_tests.yml)
[![Lint Check (pre-commit)](https://github.com/bemanproject/movable_box/actions/workflows/pre-commit-check.yml/badge.svg)](https://github.com/bemanproject/movable_box/actions/workflows/pre-commit-check.yml)
[![Coverage](https://coveralls.io/repos/github/bemanproject/movable_box/badge.svg?branch=main)](https://coveralls.io/github/bemanproject/movable_box?branch=main)
![Standard Target](https://github.com/bemanproject/beman/blob/main/images/badges/cpp29.svg)

<!-- markdownlint-restore -->

`beman.movable_box` provides `movable_box<T>`, a public library version of the ranges
exposition-only *movable-box*. It wraps a `move_constructible` object and synthesizes copy
and move assignment by destroy-then-construct when `T` itself is not assignable, so the
result always models `movable`.

**Implements**: `std::movable_box` proposed in the draft paper
([papers/movable_box.md](papers/movable_box.md)); paper number not yet assigned.

**Status**: [Under development and not yet ready for production use.](https://github.com/bemanproject/beman/blob/main/docs/beman_library_maturity_model.md#under-development-and-not-yet-ready-for-production-use)

## License

`beman.movable_box` is licensed under the Apache License v2.0 with LLVM Exceptions.

## Usage

`movable_box<T>` stores a `move_constructible` object and gives it assignability, even when `T`
itself is not assignable. Range adaptors use it to hold predicates and projections inside
otherwise-`movable` view types.

```cpp
#include <beman/movable_box/movable_box.hpp>

#include <utility>

constexpr auto make_adder(int captured) {
    return [captured](int x) { return x + captured; };
}

using Adder = decltype(make_adder(0));

int main() {
    // A capturing lambda's closure type has a deleted copy/move assignment operator, so it
    // cannot be stored directly in a type that must remain assignable.
    beman::movable_box::movable_box<Adder> box(make_adder(3));

    // Assignability is synthesized: even though `Adder` has no operator=, `box` can be
    // reassigned. Internally this destroys and reconstructs the contained callable.
    box = beman::movable_box::movable_box<Adder>(make_adder(-3));

    return (*box)(10); // 7
}
```

Full runnable examples can be found in [`examples/`](examples/).

## Documentation

The API reference is published at <https://bemanproject.github.io/movable_box/>, built two ways from the same header:

* [Doxygen](https://bemanproject.github.io/movable_box/doxygen/), with an overview of the design;
* [MrDocs](https://bemanproject.github.io/movable_box/mrdocs/), one page per declaration.

Both include the proposed standard wording for each member.
[docs/README.md](docs/README.md) describes how they are built and published, and how to build them locally.

## Dependencies

### Build Environment

This project requires at least the following to build:

* A C++ compiler that conforms to the C++20 standard or greater
* CMake 3.30 or later
* (Test Only) Catch2

You can disable building tests by setting CMake option `BEMAN_MOVABLE_BOX_BUILD_TESTS` to
`OFF` when configuring the project.

You can disable building examples by setting CMake option `BEMAN_MOVABLE_BOX_BUILD_EXAMPLES` to
`OFF` when configuring the project.

### Supported Platforms

| Compiler   | Version | C++ Standards | Standard Library  |
|------------|---------|---------------|-------------------|
| GCC        | 16-13   | C++26-C++20   | libstdc++         |
| GCC        | 12-11   | C++23-C++20   | libstdc++         |
| Clang      | 22-19   | C++26-C++20   | libstdc++, libc++ |
| Clang      | 18      | C++26-C++20   | libc++            |
| Clang      | 18      | C++23-C++20   | libstdc++         |
| Clang      | 17      | C++26-C++20   | libc++            |
| Clang      | 17      | C++20         | libstdc++         |
| AppleClang | latest  | C++26-C++20   | libc++            |
| MSVC       | latest  | C++23         | MSVC STL          |

## Development

See the [Contributing Guidelines](CONTRIBUTING.md).

The proposed wording in [the WG21 Markdown paper](papers/movable_box.md) and [the minimal std-LaTeX paper](papers/movable_box_std.tex) is generated from [include/beman/movable_box/movable_box.hpp](include/beman/movable_box/movable_box.hpp) by [beman.specgen](https://github.com/steve-downey/specgen).
Change the wording by editing the header's `//!` docblocks, then run `make papers`, which regenerates both the `.md` fragments and the joined `.tex` output under `papers/wording/` when the header, or any header it includes, has changed, and then rebuilds both papers.
`make wording` does only the two-backend regeneration. The std-LaTeX example deliberately consists only of the paper and its `\input` lines; point TeX at the same `common.tex` and `stdtex/` support used by a standard LaTeX paper to compile it.
Wording regeneration runs `uvx --index https://test.pypi.org/simple beman-specgen`; without `uvx` it warns and uses the checked-in output, so the papers still build.
`make wording-check` fails if the checked-in fragments have drifted from the header.

The same header's `///` comments are API documentation for Doxygen and MrDocs, which specgen ignores; `make docs` builds the published references locally (see [docs/README.md](docs/README.md)).

## Integrate beman.movable_box into your project

### Build

You can build movable_box using a CMake workflow preset:

```bash
cmake --workflow --preset gcc-release
```

To list available workflow presets, you can invoke:

```bash
cmake --list-presets=workflow
```

For details on building beman.movable_box without using a CMake preset, refer to the
[Contributing Guidelines](CONTRIBUTING.md).

### Installation

#### Vcpkg

The preferred way to install movable_box is via vcpkg. To do so, after installing vcpkg
itself, you need to add support for the Beman project's [vcpkg
registry](https://github.com/bemanproject/vcpkg-registry) by configuring a
`vcpkg-configuration.json` file (which movable_box [provides](vcpkg-configuration.json)).

Then, simply run `vcpkg install beman-movable-box`.

#### Manual

To install beman.movable_box globally after building with the `gcc-release` preset, you can
run:

```bash
sudo cmake --install build/gcc-release
```

Alternatively, to install to a prefix, for example `/opt/beman`, you can run:

```bash
sudo cmake --install build/gcc-release --prefix /opt/beman
```

This will generate the following directory structure:

```txt
/opt/beman
├── include
│   └── beman
│       └── movable_box
│           ├── movable_box.hpp
│           └── ...
└── lib
    └── cmake
        └── beman.movable_box
            ├── beman.movable_box-config-version.cmake
            ├── beman.movable_box-config.cmake
            └── beman.movable_box-targets.cmake
```

### CMake Configuration

If you installed beman.movable_box to a prefix, you can specify that prefix to your CMake
project using `CMAKE_PREFIX_PATH`; for example, `-DCMAKE_PREFIX_PATH=/opt/beman`.

You need to bring in the `beman.movable_box` package to define the `beman::movable_box` CMake
target:

```cmake
find_package(beman.movable_box REQUIRED)
```

You will then need to add `beman::movable_box` to the link libraries of any libraries or
executables that include `beman.movable_box` headers.

```cmake
target_link_libraries(yourlib PUBLIC beman::movable_box)
```

### Using beman.movable_box

To use `beman.movable_box` in your C++ project,
include an appropriate `beman.movable_box` header from your source code.

```c++
#include <beman/movable_box/movable_box.hpp>
```

[![Build Status](https://github.com/pqrs-org/cpp-cf-url/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-cf-url/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-cf-url/blob/main/LICENSE.md)

# cpp-cf-url

A utility for `CFURL`.

## Requirements

cpp-cf-url depends the following classes.

- [pqrs::cf::cf_string](https://github.com/pqrs-org/cpp-cf-string).

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```

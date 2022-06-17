# *artdaq_demo* Release Notes v3_09_04 (08-Jan-2021)

## Introduction

This version of *artdaq_demo* accompanies *artdaq* v3_09_04 and contains
code that can be used to demonstrate simple *artdaq* configurations.

## Reference

-   Previous version’s [[Artdaq-demo_Release_Notes\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v3_09_04  
    (or use pullProducts ${product_dir} slf7 artdaq_demo-v3_09_04
    <qualifiers> \[debug,prof\]

## *artdaq_demo* version:“v3_09_04”

### New features:

-   Feature \#22188: Calculate code coverage of artdaq unit tests

### Bug fixes and Improvements:

-   none

### Operational changes:

-   As part of \#22188, this version of *artdaq_core* contains a script,
    `tools/calculate_test_coverage.sh`, which can be used to run the
    *artdaq* test suite and generate code coverage information.  
    This script requires a move recent version of lcov than is available
    in the SL7 repositories, please follow the documentation in the
    script.

## Dependent Package Notes

-   *artdaq* v3_09_04
-   *artdaq_core_demo* v1_07_03

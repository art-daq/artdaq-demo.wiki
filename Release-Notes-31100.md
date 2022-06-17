# *artdaq_demo* Release Notes v3_11_00 (20-Sep-2021)

## Introduction

This version of *artdaq_demo* accompanies *artdaq* v3_11_00 and contains
code that can be used to demonstrate simple *artdaq* configurations.

## Reference

-   Previous version’s [[Artdaq-demo_Release_Notes\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v3_11_00  
    (or use pullProducts ${product_dir} slf7 artdaq_demo-v3_11_00
    <qualifiers> \[debug,prof\]. Example qualifiers: s110-e20)

## *artdaq_demo* version:“v3_11_00”

### New features:

-   Feature \#22379: Make requests that have InvalidTimestamp only cause
    issues if applied to Window mode
-   Feature \#22925: configure separate stdout/err (console) log files
-   Feature \#23356: Test upgrade of old RawFragmentHeader versions
-   Feature \#23479: No-pull mode for quick-mrb-start.sh
-   Feature \#23574: Option to run_integration_tests.sh to simply print
    run_demo command line and exit
-   Feature \#24982: Routing Improvements
-   Feature \#25772: When using multiple art processes, init messages
    can be miscounted (Extra check in check_integration_tests.sh)
-   Feature \#21800: Dynamic display of event contents in WFViewer

### Bug fixes and Improvements:

-   none

### Operational changes:

-   Use `cetmodules` v2_26_00 instead of `cetbuildtools` v8

## Dependent Package Notes

-   *artdaq* v3_11_00
-   *artdaq_core_demo* v1_09_00

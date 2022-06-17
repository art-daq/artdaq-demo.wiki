# *artdaq_demo* Release Notes v3_06_00 (26-Jul-2019)

## Introduction

This version of *artdaq_demo* accompanies *artdaq* v3_06_00 and contains
code that can be used to demonstrate simple *artdaq* configurations.  
This version of *artdaq_demo* supports the following qualifier
combinations: s67-e15 s67-e17 s67-c2 s73-e17 s73-c2 s82-e17 s82-e19
s82-c2 s82-c7 s87-e17 s87-e19 s87-c2 s87-c7

## Reference

-   Previous version’s [[Release_Notes_30500\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v3_06_00  
    (or use pullProducts ${product_dir} slf7 artdaq_demo-v3_06_00
    <qualifiers> \[debug,prof\]

## *artdaq_demo* version:“v3_06_00”

### New features:

-   Feature \#22879: run_integration_tests should be able to run over
    simple_test_configs automatically
-   Feature \#22958: add buildinfo to artdaq-utilities
-   Feature \#21472: CommandableFragmentGenerator support for multiple
    Fragment IDs

### Bug fixes and Improvements:

-   Bug \#22864: when quick-mrb-start.sh fails the build, the
    DAQInterface settings files doesn’t get the
    productsdir_for_bash_scripts set

### Operational changes:

-   none

## Dependent Package Notes

-   *artdaq* v3_06_00
-   *artdaq_core_demo* v1_06_15

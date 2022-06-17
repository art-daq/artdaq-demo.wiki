# *artdaq_demo* Release Notes v3_03_00 (27-Sep-2018)

## Introduction

This version of *artdaq_demo* accompanies *artdaq* v3_03_00 and contains
code that can be used to demonstrate simple *artdaq* configurations.  
This version of *artdaq_demo* supports the following qualifier
combinations: s64-e15, s65-e15, s67-e15 on SLF7 only

## Reference

-   Previous version’s [[Release_Notes_30201\|release notes]]
-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v3_03_00  
    (or use pullProducts ${product_dir} slf7 artdaq_demo-v3_03_00
    <qualifiers> \[debug,prof\]

## *artdaq_demo* version:“v3_03_00”

### New features:

-   Feature \#20951: Unpack ContainerFragments in CheckIntegrity_module
-   Feature \#20952: Output Module that does nothing

### Bug fixes and Improvements:

-   none

### Operational changes:

-   Some changes to fhicl documents used in internal tests
-   quick-mrb-start.sh updated to ignore protoDUNE-specific DAQInterface
    versions

## Dependent Package Notes

-   *artdaq* v3_03_00
-   *artdaq_core_demo* v1_06_12

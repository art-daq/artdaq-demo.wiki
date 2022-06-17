# *artdaq_demo* Release Notes 2.09.03 (22-May-2017)

## Introduction

*artdaq_demo* is a pedagogical tool that demonstrates the capabilities
of the *artdaq* system. It is also currently used by many experiments as
the basis for their own experiment-specific *artdaq* repositories.

## Reference

-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v2_09_03 (or
    use pullProducts ${product_dir} \[slf6,slf7,u14\]
    artdaq_demo-v2_09_03 \[s46,s47,s48\]-\[e10,e14\] \[debug,prof\]

## External Package Changes

-   [artdaq_core_demo
    v1_06_02](https://cdcvs.fnal.gov/redmine/projects/artdaq-core-demo/wiki/Artdaq_core_demo_Release_Notes_10602)
-   [artdaq
    v2_02_03](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Release_Notes_20203)

## *artdaq_demo* v2_09_03

### New features:

-   Support \#16618: Document all methods and public members of
    artdaq-demo
-   Feature \#16619: Add example RoutingMasterPolicy classes
-   Feature \#16620: Add support for RoutingMasters to DemoControl
-   Feature \#16621: Add support for an arbitrary number of DataLoggers
    to DemoControl

### Bug fixes:

-   Bug \#16326: artdaq-demo installation fails
-   Bug \#16362: quick-mrb-start.sh fails when an invalid qualifier
    combination is specified

### Operational changes:

-   artdaq-core/Data/Fragments.hh has been deprecated. Use
    artdaq-core/Data/Fragment.hh instead.

### Known issues:

-   none

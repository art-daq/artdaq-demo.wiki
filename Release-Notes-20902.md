# *artdaq_demo* Release Notes 2.09.02 (10-Mar-2017)

## Introduction

*artdaq_demo* is a pedagogical tool that demonstrates the capabilities
of the *artdaq* system. It is also currently used by many experiments as
the basis for their own experiment-specific *artdaq* repositories.

## Reference

-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v2_09_02 (or
    use pullProducts ${product_dir} \[slf6,slf7,d13,d14,u14\]
    artdaq_demo-v2_09_02 \[s41,s43,s44\]-\[e10,e14\] \[debug,prof\]
    \#Not all combinations are supported)

## External Package Changes

-   [artdaq_core_demo
    v1_06_02](https://cdcvs.fnal.gov/redmine/projects/artdaq-core-demo/wiki/Artdaq_core_demo_Release_Notes_10602)
-   [artdaq
    v2_02_01](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Release_Notes_20201)

## *artdaq_demo* v2_09_02

### New features:

-   Feature \#15766: Add the ability quick-mrb-start.sh to automatically
    use of artdaq products from CVMFS, if available
-   Feature \#15768: Add the ability for the user to specify an extra
    UPS products area on the quick-mrb-start.sh command line?
-   Feature \#15838: Include fcl configurations for testing driver
    functionality

### Bug fixes:

-   Bug \#15767: quick-mrb-start.sh uses the default qualifiers from the
    latest product_deps rather than the tagged version
-   Bug \#15839: Fix ASCIISimulator example

### Operational changes:

-   Default qualifier has been changed to e10:s41. The eth qualifier is
    implied by this qualifier combination.
-   Support \#15837: Remove \#pragma gcc diagnostic ignored
-   Support \#15840: Explicitly set the compressionLevel for root output
    modules

### Known issues:

-   none

# *artdaq_demo* Release Notes 2.08.02 (26-Aug-2016)

## Introduction

This version of *artdaq_demo* is the first formally-documented release.
(Features, Bug Fixes, and Operational changes will be relative to
previous repository tag.)

*artdaq_demo* is a pedagogical tool that demonstrates the capabilities
of the *artdaq* system. It is also currently used by many experiments as
the basis for their own experiment-specific *artdaq* repositories.

## Reference

-   Downloads:
    http://scisoft.fnal.gov/scisoft/packages/artdaq_demo/v2_08_02

## External Package Changes

-   [artdaq_core_demo
    v1_05_02](https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/wiki/artdaq_core_demo_Release_Notes_10502)
-   [artdaq
    v1_13_01](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Release_Notes_11301)

## *artdaq_demo* version:“v2_08_02”

### New features:

-   CheckIntegrity plugin for the ToyHardwareInterface’s “monotonic”
    distribution
-   Time tracking in ToyHardwareInterface
-   Fragment Timestamps in ToySimualtor_generator (part of
    triggeredReceiver example changes)
-   Feature \#13697: triggeredReceiver example for artdaq-demo
-   Feature \#13698: DemoControl should support per-BoardReader fhicl
    configuration

### Bug fixes:

-   Bug \#12600: Contents of ToySimulator.fcl get clobbered in
    DemoControl.rb

### Operational changes:

-   Feature \#13698 should be of interest to those writing
    manage\*System.sh scripts or using DemoControl.rb

### Known issues:

-   none

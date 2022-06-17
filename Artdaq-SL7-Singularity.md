# Artdaq-SL7-Singularity

Thanks to Brett Viren for initiating this singularity method.

## install Singularity v3.1 or higher according to your OS

## create container

download recipe file -
[Singularity.artdaq](https://cdcvs.fnal.gov/redmine/attachments/download/54669/Singularity.artdaq)

<pre>

wget
https://cdcvs.fnal.gov/redmine/attachments/download/54669/Singularity.artdaq  
rm -f artdaq.sif;\\  
singularity —version;\\  
sudo singularity build artdaq.sif Singularity.artdaq \# creates
file/image which has access to local FS

</pre>

{{collapse(Large amount of output…)

    $ wget https://cdcvs.fnal.gov/redmine/attachments/download/54669/Singularity.artdaq
    --2019-07-25 12:36:44--  https://cdcvs.fnal.gov/redmine/attachments/download/54669/Singularity.artdaq
    Resolving cdcvs.fnal.gov (cdcvs.fnal.gov)... 131.225.108.132
    Connecting to cdcvs.fnal.gov (cdcvs.fnal.gov)|131.225.108.132|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: unspecified [text/plain]
    Saving to: ‘Singularity.artdaq.1’

    Singularity.artdaq.1              [ <=>                                            ]   2.01K  --.-KB/s    in 0s      

    2019-07-25 12:36:45 (70.9 MB/s) - ‘Singularity.artdaq.1’ saved [2063]

    --2019-07-25_12:36:45--
    $ rm -f artdaq.sif;\
    >  singularity --version;\
    >  sudo singularity build artdaq.sif Singularity.artdaq # creates file/image which has access to local FS
    singularity version 3.1.1-1.1.fc28
    WARNING: Authentication token file not found : Only pulls of public images will succeed
    INFO:    Starting build...
    INFO:    Skipping GPG Key Import
    Non-fatal <unknown> scriptlet failure in rpm package yum
    Non-fatal <unknown> scriptlet failure in rpm package yum
    INFO:    Running post scriptlet
    + yum -y install bash curl wget gcc gcc-c++
    sl                                                                                             | 3.8 kB  00:00:00     
    sl-fastbugs                                                                                    | 2.9 kB  00:00:00     
    sl-security                                                                                    | 2.9 kB  00:00:00     
    (1/7): sl/x86_64/group_gz                                                                      | 115 kB  00:00:00     
    (2/7): sl-security/x86_64/updateinfo                                                           |  54 kB  00:00:00     
    (3/7): sl-fastbugs/x86_64/updateinfo                                                           |  60 kB  00:00:00     
    (4/7): sl-fastbugs/x86_64/primary_db                                                           | 1.4 MB  00:00:00     
    (5/7): sl/x86_64/updateinfo                                                                    | 3.0 MB  00:00:00     
    (6/7): sl-security/x86_64/primary_db                                                           | 2.3 MB  00:00:00     
    (7/7): sl/x86_64/primary_db                                                                    | 5.2 MB  00:00:00     
    Package bash-4.2.46-31.el7.x86_64 already installed and latest version
    Package curl-7.29.0-51.el7.x86_64 already installed and latest version
    Resolving Dependencies
    --> Running transaction check
    ---> Package gcc.x86_64 0:4.8.5-36.el7_6.2 will be installed
    --> Processing Dependency: cpp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libgomp = 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: binutils >= 2.20.51.0.2-12 for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: glibc-devel >= 2.2.90-12 for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libgcc >= 4.8.5-36.el7_6.2 for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libgomp.so.1()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libmpc.so.3()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libmpfr.so.4()(64bit) for package: gcc-4.8.5-36.el7_6.2.x86_64
    ---> Package gcc-c++.x86_64 0:4.8.5-36.el7_6.2 will be installed
    --> Processing Dependency: libstdc++ = 4.8.5-36.el7_6.2 for package: gcc-c++-4.8.5-36.el7_6.2.x86_64
    --> Processing Dependency: libstdc++-devel = 4.8.5-36.el7_6.2 for package: gcc-c++-4.8.5-36.el7_6.2.x86_64
    ---> Package wget.x86_64 0:1.14-18.el7_6.1 will be installed
    --> Running transaction check
    ---> Package binutils.x86_64 0:2.27-34.base.el7 will be installed
    ---> Package cpp.x86_64 0:4.8.5-36.el7_6.2 will be installed
    ---> Package glibc-devel.x86_64 0:2.17-260.el7_6.6 will be installed
    --> Processing Dependency: glibc = 2.17-260.el7_6.6 for package: glibc-devel-2.17-260.el7_6.6.x86_64
    --> Processing Dependency: glibc-headers = 2.17-260.el7_6.6 for package: glibc-devel-2.17-260.el7_6.6.x86_64
    --> Processing Dependency: glibc-headers for package: glibc-devel-2.17-260.el7_6.6.x86_64
    ---> Package libgcc.x86_64 0:4.8.5-36.el7 will be updated
    ---> Package libgcc.x86_64 0:4.8.5-36.el7_6.2 will be an update
    ---> Package libgomp.x86_64 0:4.8.5-36.el7_6.2 will be installed
    ---> Package libmpc.x86_64 0:1.0.1-3.el7 will be installed
    ---> Package libstdc++.x86_64 0:4.8.5-36.el7 will be updated
    ---> Package libstdc++.x86_64 0:4.8.5-36.el7_6.2 will be an update
    ---> Package libstdc++-devel.x86_64 0:4.8.5-36.el7_6.2 will be installed
    ---> Package mpfr.x86_64 0:3.1.1-4.el7 will be installed
    --> Running transaction check
    ---> Package glibc.x86_64 0:2.17-260.el7 will be updated
    --> Processing Dependency: glibc = 2.17-260.el7 for package: glibc-common-2.17-260.el7.x86_64
    ---> Package glibc.x86_64 0:2.17-260.el7_6.6 will be an update
    ---> Package glibc-headers.x86_64 0:2.17-260.el7_6.6 will be installed
    --> Processing Dependency: kernel-headers >= 2.2.1 for package: glibc-headers-2.17-260.el7_6.6.x86_64
    --> Processing Dependency: kernel-headers for package: glibc-headers-2.17-260.el7_6.6.x86_64
    --> Running transaction check
    ---> Package glibc-common.x86_64 0:2.17-260.el7 will be updated
    ---> Package glibc-common.x86_64 0:2.17-260.el7_6.6 will be an update
    ---> Package kernel-headers.x86_64 0:3.10.0-957.21.3.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                       Arch                 Version                           Repository                 Size
    ======================================================================================================================
    Installing:
     gcc                           x86_64               4.8.5-36.el7_6.2                  sl-fastbugs                14 M
     gcc-c++                       x86_64               4.8.5-36.el7_6.2                  sl-fastbugs               6.5 M
     wget                          x86_64               1.14-18.el7_6.1                   sl-security               546 k
    Installing for dependencies:
     binutils                      x86_64               2.27-34.base.el7                  sl                        4.7 M
     cpp                           x86_64               4.8.5-36.el7_6.2                  sl-fastbugs               5.3 M
     glibc-devel                   x86_64               2.17-260.el7_6.6                  sl-fastbugs               1.1 M
     glibc-headers                 x86_64               2.17-260.el7_6.6                  sl-fastbugs               635 k
     kernel-headers                x86_64               3.10.0-957.21.3.el7               sl-security               7.9 M
     libgomp                       x86_64               4.8.5-36.el7_6.2                  sl-fastbugs               154 k
     libmpc                        x86_64               1.0.1-3.el7                       sl                         50 k
     libstdc++-devel               x86_64               4.8.5-36.el7_6.2                  sl-fastbugs               1.3 M
     mpfr                          x86_64               3.1.1-4.el7                       sl                        203 k
    Updating for dependencies:
     glibc                         x86_64               2.17-260.el7_6.6                  sl-fastbugs               3.0 M
     glibc-common                  x86_64               2.17-260.el7_6.6                  sl-fastbugs               6.6 M
     libgcc                        x86_64               4.8.5-36.el7_6.2                  sl-fastbugs                98 k
     libstdc++                     x86_64               4.8.5-36.el7_6.2                  sl-fastbugs               288 k

    Transaction Summary
    ======================================================================================================================
    Install  3 Packages (+9 Dependent packages)
    Upgrade             ( 4 Dependent packages)

    Total download size: 52 M
    Downloading packages:
    Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
    warning: /var/cache/yum/x86_64/7/sl/packages/binutils-2.27-34.base.el7.x86_64.rpm: Header V4 DSA/SHA1 Signature, key ID 192a7d7d: NOKEY
    Public key for binutils-2.27-34.base.el7.x86_64.rpm is not installed
    (1/16): binutils-2.27-34.base.el7.x86_64.rpm                                                   | 4.7 MB  00:00:00     
    Public key for glibc-2.17-260.el7_6.6.x86_64.rpm is not installed
    (2/16): glibc-2.17-260.el7_6.6.x86_64.rpm                                                      | 3.0 MB  00:00:00     
    (3/16): glibc-devel-2.17-260.el7_6.6.x86_64.rpm                                                | 1.1 MB  00:00:00     
    (4/16): cpp-4.8.5-36.el7_6.2.x86_64.rpm                                                        | 5.3 MB  00:00:00     
    (5/16): glibc-common-2.17-260.el7_6.6.x86_64.rpm                                               | 6.6 MB  00:00:00     
    (6/16): libgcc-4.8.5-36.el7_6.2.x86_64.rpm                                                     |  98 kB  00:00:00     
    (7/16): libgomp-4.8.5-36.el7_6.2.x86_64.rpm                                                    | 154 kB  00:00:00     
    (8/16): libmpc-1.0.1-3.el7.x86_64.rpm                                                          |  50 kB  00:00:00     
    (9/16): gcc-c++-4.8.5-36.el7_6.2.x86_64.rpm                                                    | 6.5 MB  00:00:00     
    (10/16): libstdc++-4.8.5-36.el7_6.2.x86_64.rpm                                                 | 288 kB  00:00:00     
    (11/16): mpfr-3.1.1-4.el7.x86_64.rpm                                                           | 203 kB  00:00:00     
    Public key for kernel-headers-3.10.0-957.21.3.el7.x86_64.rpm is not installed
    (12/16): kernel-headers-3.10.0-957.21.3.el7.x86_64.rpm                                         | 7.9 MB  00:00:00     
    (13/16): libstdc++-devel-4.8.5-36.el7_6.2.x86_64.rpm                                           | 1.3 MB  00:00:00     
    (14/16): wget-1.14-18.el7_6.1.x86_64.rpm                                                       | 546 kB  00:00:00     
    (15/16): glibc-headers-2.17-260.el7_6.6.x86_64.rpm                                             | 635 kB  00:00:00     
    (16/16): gcc-4.8.5-36.el7_6.2.x86_64.rpm                                                       |  14 MB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  85 MB/s |  52 MB  00:00:00     
    Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-sl
    Importing GPG key 0x192A7D7D:
     Userid     : "Scientific Linux (RPM signing key for Scientific Linux) <scientific-linux-devel@fnal.gov>"
     Fingerprint: 40d4 223e 3673 3c2e 1b24 e755 b0b4 183f 192a 7d7d
     Package    : sl-release-7.6-1.sl7.x86_64 (installed)
     From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-sl
    Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-sl7
    Importing GPG key 0x1AA2F65C:
     Userid     : "Scientific Linux (RPM signing key for Scientific Linux 7) <scientific-linux-devel@fnal.gov>"
     Fingerprint: ecd5 c55b bd6d 1b59 d080 4fd4 8333 0ded 1aa2 f65c
     Package    : sl-release-7.6-1.sl7.x86_64 (installed)
     From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-sl7
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Updating   : libgcc-4.8.5-36.el7_6.2.x86_64                                                                    1/20 
      Updating   : glibc-common-2.17-260.el7_6.6.x86_64                                                              2/20 
      Updating   : glibc-2.17-260.el7_6.6.x86_64                                                                     3/20 
      Installing : mpfr-3.1.1-4.el7.x86_64                                                                           4/20 
      Installing : libmpc-1.0.1-3.el7.x86_64                                                                         5/20 
      Updating   : libstdc++-4.8.5-36.el7_6.2.x86_64                                                                 6/20 
      Installing : libstdc++-devel-4.8.5-36.el7_6.2.x86_64                                                           7/20 
      Installing : cpp-4.8.5-36.el7_6.2.x86_64                                                                       8/20 
      Installing : binutils-2.27-34.base.el7.x86_64                                                                  9/20 
      Installing : libgomp-4.8.5-36.el7_6.2.x86_64                                                                  10/20 
      Installing : kernel-headers-3.10.0-957.21.3.el7.x86_64                                                        11/20 
      Installing : glibc-headers-2.17-260.el7_6.6.x86_64                                                            12/20 
      Installing : glibc-devel-2.17-260.el7_6.6.x86_64                                                              13/20 
      Installing : gcc-4.8.5-36.el7_6.2.x86_64                                                                      14/20 
      Installing : gcc-c++-4.8.5-36.el7_6.2.x86_64                                                                  15/20 
      Installing : wget-1.14-18.el7_6.1.x86_64                                                                      16/20 
      Cleanup    : libstdc++-4.8.5-36.el7.x86_64                                                                    17/20 
      Cleanup    : glibc-common-2.17-260.el7.x86_64                                                                 18/20 
      Cleanup    : glibc-2.17-260.el7.x86_64                                                                        19/20 
      Cleanup    : libgcc-4.8.5-36.el7.x86_64                                                                       20/20 
      Verifying  : wget-1.14-18.el7_6.1.x86_64                                                                       1/20 
      Verifying  : glibc-devel-2.17-260.el7_6.6.x86_64                                                               2/20 
      Verifying  : libstdc++-devel-4.8.5-36.el7_6.2.x86_64                                                           3/20 
      Verifying  : gcc-c++-4.8.5-36.el7_6.2.x86_64                                                                   4/20 
      Verifying  : glibc-2.17-260.el7_6.6.x86_64                                                                     5/20 
      Verifying  : mpfr-3.1.1-4.el7.x86_64                                                                           6/20 
      Verifying  : kernel-headers-3.10.0-957.21.3.el7.x86_64                                                         7/20 
      Verifying  : binutils-2.27-34.base.el7.x86_64                                                                  8/20 
      Verifying  : libgcc-4.8.5-36.el7_6.2.x86_64                                                                    9/20 
      Verifying  : libgomp-4.8.5-36.el7_6.2.x86_64                                                                  10/20 
      Verifying  : libmpc-1.0.1-3.el7.x86_64                                                                        11/20 
      Verifying  : cpp-4.8.5-36.el7_6.2.x86_64                                                                      12/20 
      Verifying  : gcc-4.8.5-36.el7_6.2.x86_64                                                                      13/20 
      Verifying  : glibc-headers-2.17-260.el7_6.6.x86_64                                                            14/20 
      Verifying  : glibc-common-2.17-260.el7_6.6.x86_64                                                             15/20 
      Verifying  : libstdc++-4.8.5-36.el7_6.2.x86_64                                                                16/20 
      Verifying  : glibc-common-2.17-260.el7.x86_64                                                                 17/20 
      Verifying  : glibc-2.17-260.el7.x86_64                                                                        18/20 
      Verifying  : libgcc-4.8.5-36.el7.x86_64                                                                       19/20 
      Verifying  : libstdc++-4.8.5-36.el7.x86_64                                                                    20/20 

    Installed:
      gcc.x86_64 0:4.8.5-36.el7_6.2        gcc-c++.x86_64 0:4.8.5-36.el7_6.2        wget.x86_64 0:1.14-18.el7_6.1       

    Dependency Installed:
      binutils.x86_64 0:2.27-34.base.el7                         cpp.x86_64 0:4.8.5-36.el7_6.2                           
      glibc-devel.x86_64 0:2.17-260.el7_6.6                      glibc-headers.x86_64 0:2.17-260.el7_6.6                 
      kernel-headers.x86_64 0:3.10.0-957.21.3.el7                libgomp.x86_64 0:4.8.5-36.el7_6.2                       
      libmpc.x86_64 0:1.0.1-3.el7                                libstdc++-devel.x86_64 0:4.8.5-36.el7_6.2               
      mpfr.x86_64 0:3.1.1-4.el7                                 

    Dependency Updated:
      glibc.x86_64 0:2.17-260.el7_6.6        glibc-common.x86_64 0:2.17-260.el7_6.6    libgcc.x86_64 0:4.8.5-36.el7_6.2   
      libstdc++.x86_64 0:4.8.5-36.el7_6.2   

    Complete!
    + wget http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    --2019-07-25 17:37:08--  http://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
    Resolving dl.fedoraproject.org (dl.fedoraproject.org)... 209.132.181.24, 209.132.181.23, 209.132.181.25
    Connecting to dl.fedoraproject.org (dl.fedoraproject.org)|209.132.181.24|:80... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 15080 (15K) [application/x-rpm]
    Saving to: 'epel-release-latest-7.noarch.rpm'

    100%[============================================================================>] 15,080      --.-K/s   in 0.07s   

    2019-07-25 17:37:08 (209 KB/s) - 'epel-release-latest-7.noarch.rpm' saved [15080/15080]

    + rpm -ivh epel-release-latest-7.noarch.rpm
    warning: epel-release-latest-7.noarch.rpm: Header V3 RSA/SHA256 Signature, key ID 352c64e5: NOKEY
    Preparing...                          ################################# [100%]
    Updating / installing...
       1:epel-release-7-11                ################################# [100%]
    + yum repolist
    epel/x86_64/metalink                                                                           |  18 kB  00:00:00     
    http://csc.mcs.sdsmt.edu/epel/7/x86_64/repodata/repomd.xml: [Errno 12] Timeout on http://csc.mcs.sdsmt.edu/epel/7/x86_64/repodata/repomd.xml: (28, 'Connection timed out after 30000 milliseconds')
    Trying other mirror.
    epel                                                                                           | 5.3 kB  00:00:00     
    (1/3): epel/x86_64/group_gz                                                                    |  88 kB  00:00:00     
    (2/3): epel/x86_64/updateinfo                                                                  | 996 kB  00:00:01     
    (3/3): epel/x86_64/primary_db                                                                  | 6.8 MB  00:00:01     
    repo id                                  repo name                                                              status
    epel/x86_64                              Extra Packages for Enterprise Linux 7 - x86_64                         13329
    sl/x86_64                                Scientific Linux 7.6 - x86_64                                          10051
    sl-fastbugs/x86_64                       Scientific Linux 7.6 - x86_64 - bugfix updates                          1519
    sl-security/x86_64                       Scientific Linux 7.6 - x86_64 - security updates                         835
    repolist: 25734
    + yum -y install tar hostname redhat-lsb-core lbzip2 zlib-devel which git make cmake bison pkgconfig python emacs jq vim time openssl-devel python-pip python-hashlib ipython numpy python-matplotlib readline glibc-devel bzip2 python-devel jq libuuid libuuid-devel ccache distcc valgrind graphviz
    Package readline-6.2-10.el7.x86_64 already installed and latest version
    Package glibc-devel-2.17-260.el7_6.6.x86_64 already installed and latest version
    Resolving Dependencies
    --> Running transaction check
    ---> Package bison.x86_64 0:3.0.4-2.el7 will be installed
    --> Processing Dependency: m4 >= 1.4 for package: bison-3.0.4-2.el7.x86_64
    ---> Package bzip2.x86_64 0:1.0.6-13.el7 will be installed
    ---> Package ccache.x86_64 0:3.3.4-1.el7 will be installed
    --> Processing Dependency: shadow-utils for package: ccache-3.3.4-1.el7.x86_64
    ---> Package cmake.x86_64 0:2.8.12.2-2.el7 will be installed
    --> Processing Dependency: libarchive.so.13()(64bit) for package: cmake-2.8.12.2-2.el7.x86_64
    ---> Package distcc.x86_64 0:3.2rc1-22.el7 will be installed
    --> Processing Dependency: libavahi-client.so.3()(64bit) for package: distcc-3.2rc1-22.el7.x86_64
    --> Processing Dependency: libavahi-common.so.3()(64bit) for package: distcc-3.2rc1-22.el7.x86_64
    ---> Package emacs.x86_64 1:24.3-22.el7 will be installed
    --> Processing Dependency: emacs-common = 1:24.3-22.el7 for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: dejavu-sans-mono-fonts for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: desktop-file-utils for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libasound.so.2(ALSA_0.9)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libasound.so.2(ALSA_0.9.0rc4)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libdbus-1.so.3(LIBDBUS_1_3)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgnutls.so.28(GNUTLS_1_4)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libjpeg.so.62(LIBJPEG_6.2)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libpng15.so.15(PNG15_0)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libtiff.so.5(LIBTIFF_4.0)(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libICE.so.6()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libMagickCore.so.5()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libMagickWand.so.5()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libSM.so.6()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libX11.so.6()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libXft.so.2()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libXpm.so.4()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libXrender.so.1()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libasound.so.2()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libatk-1.0.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libcairo-gobject.so.2()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libcairo.so.2()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libdbus-1.so.3()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libfontconfig.so.1()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libfreetype.so.6()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgconf-2.so.4()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgdk-3.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgdk_pixbuf-2.0.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgif.so.4()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgnutls.so.28()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libgtk-3.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libjpeg.so.62()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libm17n-core.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libm17n-flt.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libotf.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libpango-1.0.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libpangocairo-1.0.so.0()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libpng15.so.15()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: librsvg-2.so.2()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    --> Processing Dependency: libtiff.so.5()(64bit) for package: 1:emacs-24.3-22.el7.x86_64
    ---> Package git.x86_64 0:1.8.3.1-20.el7 will be installed
    --> Processing Dependency: perl-Git = 1.8.3.1-20.el7 for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl >= 5.008 for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: /usr/bin/perl for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: less for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: openssh-clients for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(Error) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(Exporter) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Basename) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Copy) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Find) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Path) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Spec) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::Temp) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(File::stat) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(Getopt::Long) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(Git) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(Term::ReadKey) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(lib) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(strict) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(vars) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: perl(warnings) for package: git-1.8.3.1-20.el7.x86_64
    --> Processing Dependency: rsync for package: git-1.8.3.1-20.el7.x86_64
    ---> Package graphviz.x86_64 0:2.30.1-21.el7 will be installed
    --> Processing Dependency: urw-fonts for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libXaw.so.7()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libXext.so.6()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libXmu.so.6()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libXt.so.6()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libgd.so.2()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libgdk-x11-2.0.so.0()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libgs.so.9()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libgtk-x11-2.0.so.0()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    --> Processing Dependency: libltdl.so.7()(64bit) for package: graphviz-2.30.1-21.el7.x86_64
    ---> Package hostname.x86_64 0:3.13-3.el7 will be installed
    ---> Package jq.x86_64 0:1.5-1.el7 will be installed
    --> Processing Dependency: libonig.so.2()(64bit) for package: jq-1.5-1.el7.x86_64
    ---> Package lbzip2.x86_64 0:2.5-1.el7 will be installed
    ---> Package libuuid.x86_64 0:2.23.2-59.el7 will be updated
    --> Processing Dependency: libuuid = 2.23.2-59.el7 for package: libmount-2.23.2-59.el7.x86_64
    --> Processing Dependency: libuuid = 2.23.2-59.el7 for package: libblkid-2.23.2-59.el7.x86_64
    ---> Package libuuid.x86_64 0:2.23.2-59.el7_6.1 will be an update
    ---> Package libuuid-devel.x86_64 0:2.23.2-59.el7_6.1 will be installed
    ---> Package make.x86_64 1:3.82-23.el7 will be installed
    ---> Package numpy.x86_64 1:1.7.1-13.el7 will be installed
    --> Processing Dependency: python-nose for package: 1:numpy-1.7.1-13.el7.x86_64
    --> Processing Dependency: libgfortran.so.3()(64bit) for package: 1:numpy-1.7.1-13.el7.x86_64
    --> Processing Dependency: liblapack.so.3()(64bit) for package: 1:numpy-1.7.1-13.el7.x86_64
    --> Processing Dependency: libquadmath.so.0()(64bit) for package: 1:numpy-1.7.1-13.el7.x86_64
    --> Processing Dependency: libtatlas.so.3()(64bit) for package: 1:numpy-1.7.1-13.el7.x86_64
    ---> Package openssl-devel.x86_64 1:1.0.2k-16.el7_6.1 will be installed
    --> Processing Dependency: openssl-libs(x86-64) = 1:1.0.2k-16.el7_6.1 for package: 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64
    --> Processing Dependency: krb5-devel(x86-64) for package: 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64
    ---> Package pkgconfig.x86_64 1:0.27.1-4.el7 will be installed
    ---> Package python.x86_64 0:2.7.5-76.el7 will be updated
    ---> Package python.x86_64 0:2.7.5-80.el7_6 will be an update
    --> Processing Dependency: python-libs(x86-64) = 2.7.5-80.el7_6 for package: python-2.7.5-80.el7_6.x86_64
    ---> Package python-devel.x86_64 0:2.7.5-80.el7_6 will be installed
    ---> Package python-ipython.noarch 0:3.2.1-1.el7 will be installed
    --> Processing Dependency: python-ipython-console = 3.2.1-1.el7 for package: python-ipython-3.2.1-1.el7.noarch
    --> Processing Dependency: python-ipython-gui = 3.2.1-1.el7 for package: python-ipython-3.2.1-1.el7.noarch
    ---> Package python-matplotlib.x86_64 0:1.2.0-15.el7 will be installed
    --> Processing Dependency: dejavu-sans-fonts for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: dvipng for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: pycairo for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: pygtk2 for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: pyparsing for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: python-dateutil for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: pytz for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: stix-fonts for package: python-matplotlib-1.2.0-15.el7.x86_64
    --> Processing Dependency: libagg.so.2()(64bit) for package: python-matplotlib-1.2.0-15.el7.x86_64
    ---> Package python2-pip.noarch 0:8.1.2-8.el7 will be installed
    --> Processing Dependency: python-setuptools for package: python2-pip-8.1.2-8.el7.noarch
    ---> Package redhat-lsb-core.x86_64 0:4.1-27.el7 will be installed
    --> Processing Dependency: redhat-lsb-submod-security(x86-64) = 4.1-27.el7 for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/dmesg for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/ed for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/gunzip for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/gzip for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/kill for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/mailx for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/more for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/mount for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/ps for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/umount for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /bin/zcat for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /sbin/pidof for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /sbin/shutdown for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/at for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/batch for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/bc for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/chfn for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/chsh for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/col for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/crontab for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/file for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/gettext for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/ipcrm for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/ipcs for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/killall for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/logger for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/lp for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/lpr for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/man for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/msgfmt for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/passwd for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/patch for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/renice for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/bin/su for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/sbin/fuser for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: /usr/sbin/sendmail for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: pam(x86-64) for package: redhat-lsb-core-4.1-27.el7.x86_64
    --> Processing Dependency: spax for package: redhat-lsb-core-4.1-27.el7.x86_64
    ---> Package tar.x86_64 2:1.26-35.el7 will be installed
    ---> Package time.x86_64 0:1.7-45.el7 will be installed
    ---> Package valgrind.x86_64 1:3.13.0-13.el7 will be installed
    ---> Package vim-enhanced.x86_64 2:7.4.160-6.el7_6 will be installed
    --> Processing Dependency: vim-common = 2:7.4.160-6.el7_6 for package: 2:vim-enhanced-7.4.160-6.el7_6.x86_64
    --> Processing Dependency: libgpm.so.2()(64bit) for package: 2:vim-enhanced-7.4.160-6.el7_6.x86_64
    --> Processing Dependency: libperl.so()(64bit) for package: 2:vim-enhanced-7.4.160-6.el7_6.x86_64
    ---> Package which.x86_64 0:2.20-7.el7 will be installed
    ---> Package zlib-devel.x86_64 0:1.2.7-18.el7 will be installed
    --> Running transaction check
    ---> Package GConf2.x86_64 0:3.2.6-8.el7 will be installed
    --> Processing Dependency: dbus for package: GConf2-3.2.6-8.el7.x86_64
    --> Processing Dependency: libdbus-glib-1.so.2()(64bit) for package: GConf2-3.2.6-8.el7.x86_64
    --> Processing Dependency: libpolkit-gobject-1.so.0()(64bit) for package: GConf2-3.2.6-8.el7.x86_64
    ---> Package ImageMagick.x86_64 0:6.7.8.9-16.el7_6 will be installed
    --> Processing Dependency: libHalf.so.6()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libIex.so.6()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libIexMath.so.6()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libIlmImf.so.7()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libIlmThread.so.6()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libImath.so.6()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libjasper.so.1()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    --> Processing Dependency: libwmflite-0.2.so.7()(64bit) for package: ImageMagick-6.7.8.9-16.el7_6.x86_64
    ---> Package agg.x86_64 0:2.5-18.el7 will be installed
    --> Processing Dependency: libSDL-1.2.so.0()(64bit) for package: agg-2.5-18.el7.x86_64
    ---> Package alsa-lib.x86_64 0:1.1.6-2.el7 will be installed
    ---> Package at.x86_64 0:3.1.13-24.el7 will be installed
    ---> Package atk.x86_64 0:2.28.1-1.el7 will be installed
    ---> Package atlas.x86_64 0:3.10.1-12.el7 will be installed
    ---> Package avahi-libs.x86_64 0:0.6.31-19.el7 will be installed
    ---> Package bc.x86_64 0:1.06.95-13.el7 will be installed
    ---> Package cairo.x86_64 0:1.15.12-3.el7 will be installed
    --> Processing Dependency: libEGL.so.1()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    --> Processing Dependency: libGL.so.1()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    --> Processing Dependency: libpixman-1.so.0()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    --> Processing Dependency: libxcb-render.so.0()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    --> Processing Dependency: libxcb-shm.so.0()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    --> Processing Dependency: libxcb.so.1()(64bit) for package: cairo-1.15.12-3.el7.x86_64
    ---> Package cairo-gobject.x86_64 0:1.15.12-3.el7 will be installed
    ---> Package cronie.x86_64 0:1.4.11-20.el7_6 will be installed
    --> Processing Dependency: dailyjobs for package: cronie-1.4.11-20.el7_6.x86_64
    ---> Package cups-client.x86_64 1:1.6.3-35.el7 will be installed
    --> Processing Dependency: cups-libs(x86-64) = 1:1.6.3-35.el7 for package: 1:cups-client-1.6.3-35.el7.x86_64
    --> Processing Dependency: libcups.so.2()(64bit) for package: 1:cups-client-1.6.3-35.el7.x86_64
    ---> Package dbus-libs.x86_64 1:1.10.24-13.el7_6 will be installed
    --> Processing Dependency: libsystemd.so.0(LIBSYSTEMD_209)(64bit) for package: 1:dbus-libs-1.10.24-13.el7_6.x86_64
    --> Processing Dependency: libsystemd.so.0()(64bit) for package: 1:dbus-libs-1.10.24-13.el7_6.x86_64
    ---> Package dejavu-sans-fonts.noarch 0:2.33-6.el7 will be installed
    --> Processing Dependency: dejavu-fonts-common = 2.33-6.el7 for package: dejavu-sans-fonts-2.33-6.el7.noarch
    ---> Package dejavu-sans-mono-fonts.noarch 0:2.33-6.el7 will be installed
    ---> Package desktop-file-utils.x86_64 0:0.23-1.el7 will be installed
    --> Processing Dependency: emacs-filesystem for package: desktop-file-utils-0.23-1.el7.x86_64
    ---> Package ed.x86_64 0:1.9-4.el7 will be installed
    ---> Package emacs-common.x86_64 1:24.3-22.el7 will be installed
    --> Processing Dependency: liblockfile.so.1()(64bit) for package: 1:emacs-common-24.3-22.el7.x86_64
    ---> Package file.x86_64 0:5.11-35.el7 will be installed
    ---> Package fontconfig.x86_64 0:2.13.0-4.3.el7 will be installed
    --> Processing Dependency: fontpackages-filesystem for package: fontconfig-2.13.0-4.3.el7.x86_64
    ---> Package freetype.x86_64 0:2.8-12.el7_6.1 will be installed
    ---> Package gd.x86_64 0:2.0.35-26.el7 will be installed
    ---> Package gdk-pixbuf2.x86_64 0:2.36.12-3.el7 will be installed
    ---> Package gettext.x86_64 0:0.19.8.1-2.el7 will be installed
    --> Processing Dependency: gettext-libs(x86-64) = 0.19.8.1-2.el7 for package: gettext-0.19.8.1-2.el7.x86_64
    --> Processing Dependency: libcroco-0.6.so.3()(64bit) for package: gettext-0.19.8.1-2.el7.x86_64
    --> Processing Dependency: libgettextlib-0.19.8.1.so()(64bit) for package: gettext-0.19.8.1-2.el7.x86_64
    --> Processing Dependency: libgettextsrc-0.19.8.1.so()(64bit) for package: gettext-0.19.8.1-2.el7.x86_64
    --> Processing Dependency: libunistring.so.0()(64bit) for package: gettext-0.19.8.1-2.el7.x86_64
    ---> Package ghostscript.x86_64 0:9.07-31.el7_6.11 will be installed
    --> Processing Dependency: lcms2 >= 2.6 for package: ghostscript-9.07-31.el7_6.11.x86_64
    --> Processing Dependency: ghostscript-fonts for package: ghostscript-9.07-31.el7_6.11.x86_64
    --> Processing Dependency: poppler-data for package: ghostscript-9.07-31.el7_6.11.x86_64
    --> Processing Dependency: liblcms2.so.2()(64bit) for package: ghostscript-9.07-31.el7_6.11.x86_64
    ---> Package giflib.x86_64 0:4.1.6-9.el7 will be installed
    ---> Package gnutls.x86_64 0:3.3.29-9.el7_6 will be installed
    --> Processing Dependency: trousers >= 0.3.11.2 for package: gnutls-3.3.29-9.el7_6.x86_64
    --> Processing Dependency: libhogweed.so.2()(64bit) for package: gnutls-3.3.29-9.el7_6.x86_64
    --> Processing Dependency: libnettle.so.4()(64bit) for package: gnutls-3.3.29-9.el7_6.x86_64
    ---> Package gpm-libs.x86_64 0:1.20.7-5.el7 will be installed
    ---> Package gtk2.x86_64 0:2.24.31-1.el7 will be installed
    --> Processing Dependency: libXrandr >= 1.2.99.4-2 for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: gtk-update-icon-cache for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: hicolor-icon-theme for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXcomposite.so.1()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXcursor.so.1()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXdamage.so.1()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXfixes.so.3()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXi.so.6()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXinerama.so.1()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    --> Processing Dependency: libXrandr.so.2()(64bit) for package: gtk2-2.24.31-1.el7.x86_64
    ---> Package gtk3.x86_64 0:3.22.30-3.el7 will be installed
    --> Processing Dependency: libepoxy(x86-64) >= 1.0 for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libwayland-client(x86-64) >= 1.9.91 for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libwayland-cursor(x86-64) >= 1.9.91 for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: adwaita-icon-theme for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: dconf(x86-64) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libxkbcommon.so.0(V_0.5.0)(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libatk-bridge-2.0.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libcolord.so.2()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libepoxy.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libjson-glib-1.0.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: librest-0.7.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libwayland-client.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libwayland-cursor.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libwayland-egl.so.1()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    --> Processing Dependency: libxkbcommon.so.0()(64bit) for package: gtk3-3.22.30-3.el7.x86_64
    ---> Package gzip.x86_64 0:1.5-10.el7 will be installed
    ---> Package krb5-devel.x86_64 0:1.15.1-37.el7_6 will be installed
    --> Processing Dependency: krb5-libs(x86-64) = 1.15.1-37.el7_6 for package: krb5-devel-1.15.1-37.el7_6.x86_64
    --> Processing Dependency: libkadm5(x86-64) = 1.15.1-37.el7_6 for package: krb5-devel-1.15.1-37.el7_6.x86_64
    --> Processing Dependency: keyutils-libs-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
    --> Processing Dependency: libcom_err-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
    --> Processing Dependency: libselinux-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
    --> Processing Dependency: libverto-devel for package: krb5-devel-1.15.1-37.el7_6.x86_64
    ---> Package lapack.x86_64 0:3.4.2-8.el7 will be installed
    --> Processing Dependency: libblas.so.3()(64bit) for package: lapack-3.4.2-8.el7.x86_64
    ---> Package less.x86_64 0:458-9.el7 will be installed
    --> Processing Dependency: groff-base for package: less-458-9.el7.x86_64
    ---> Package libICE.x86_64 0:1.0.9-9.el7 will be installed
    ---> Package libSM.x86_64 0:1.2.2-2.el7 will be installed
    ---> Package libX11.x86_64 0:1.6.5-2.el7 will be installed
    --> Processing Dependency: libX11-common >= 1.6.5-2.el7 for package: libX11-1.6.5-2.el7.x86_64
    ---> Package libXaw.x86_64 0:1.0.13-4.el7 will be installed
    ---> Package libXext.x86_64 0:1.3.3-3.el7 will be installed
    ---> Package libXft.x86_64 0:2.3.2-2.el7 will be installed
    ---> Package libXmu.x86_64 0:1.1.2-2.el7 will be installed
    ---> Package libXpm.x86_64 0:3.5.12-1.el7 will be installed
    ---> Package libXrender.x86_64 0:0.9.10-1.el7 will be installed
    ---> Package libXt.x86_64 0:1.1.5-3.el7 will be installed
    ---> Package libarchive.x86_64 0:3.1.2-10.el7_2 will be installed
    --> Processing Dependency: liblzo2.so.2()(64bit) for package: libarchive-3.1.2-10.el7_2.x86_64
    ---> Package libblkid.x86_64 0:2.23.2-59.el7 will be updated
    ---> Package libblkid.x86_64 0:2.23.2-59.el7_6.1 will be an update
    ---> Package libgfortran.x86_64 0:4.8.5-36.el7_6.2 will be installed
    ---> Package libjpeg-turbo.x86_64 0:1.2.90-6.el7 will be installed
    ---> Package libmount.x86_64 0:2.23.2-59.el7 will be updated
    ---> Package libmount.x86_64 0:2.23.2-59.el7_6.1 will be an update
    ---> Package libotf.x86_64 0:0.9.13-4.el7 will be installed
    ---> Package libpng.x86_64 2:1.5.13-7.el7_2 will be installed
    ---> Package libquadmath.x86_64 0:4.8.5-36.el7_6.2 will be installed
    ---> Package librsvg2.x86_64 0:2.40.20-1.el7 will be installed
    ---> Package libtiff.x86_64 0:4.0.3-27.el7_3 will be installed
    --> Processing Dependency: libjbig.so.2.0()(64bit) for package: libtiff-4.0.3-27.el7_3.x86_64
    ---> Package libtool-ltdl.x86_64 0:2.4.2-22.el7_3 will be installed
    ---> Package m17n-lib.x86_64 0:1.6.4-14.el7 will be installed
    --> Processing Dependency: libthai.so.0(LIBTHAI_0.1)(64bit) for package: m17n-lib-1.6.4-14.el7.x86_64
    --> Processing Dependency: m17n-db for package: m17n-lib-1.6.4-14.el7.x86_64
    --> Processing Dependency: libthai.so.0()(64bit) for package: m17n-lib-1.6.4-14.el7.x86_64
    ---> Package m4.x86_64 0:1.4.16-10.el7 will be installed
    ---> Package mailx.x86_64 0:12.5-19.el7 will be installed
    ---> Package man-db.x86_64 0:2.6.3-11.el7 will be installed
    --> Processing Dependency: libpipeline.so.1()(64bit) for package: man-db-2.6.3-11.el7.x86_64
    ---> Package oniguruma.x86_64 0:5.9.5-3.el7 will be installed
    ---> Package openssh-clients.x86_64 0:7.4p1-16.el7 will be installed
    --> Processing Dependency: openssh = 7.4p1-16.el7 for package: openssh-clients-7.4p1-16.el7.x86_64
    --> Processing Dependency: fipscheck-lib(x86-64) >= 1.3.0 for package: openssh-clients-7.4p1-16.el7.x86_64
    --> Processing Dependency: libedit.so.0()(64bit) for package: openssh-clients-7.4p1-16.el7.x86_64
    --> Processing Dependency: libfipscheck.so.1()(64bit) for package: openssh-clients-7.4p1-16.el7.x86_64
    ---> Package openssl-libs.x86_64 1:1.0.2k-16.el7 will be updated
    ---> Package openssl-libs.x86_64 1:1.0.2k-16.el7_6.1 will be an update
    ---> Package pam.x86_64 0:1.1.8-22.el7 will be installed
    --> Processing Dependency: cracklib-dicts >= 2.8 for package: pam-1.1.8-22.el7.x86_64
    --> Processing Dependency: libpwquality >= 0.9.9 for package: pam-1.1.8-22.el7.x86_64
    --> Processing Dependency: libcrack.so.2()(64bit) for package: pam-1.1.8-22.el7.x86_64
    ---> Package pango.x86_64 0:1.42.4-2.el7_6 will be installed
    --> Processing Dependency: fribidi(x86-64) >= 1.0 for package: pango-1.42.4-2.el7_6.x86_64
    --> Processing Dependency: harfbuzz(x86-64) >= 1.4.2 for package: pango-1.42.4-2.el7_6.x86_64
    --> Processing Dependency: libfribidi.so.0()(64bit) for package: pango-1.42.4-2.el7_6.x86_64
    --> Processing Dependency: libharfbuzz.so.0()(64bit) for package: pango-1.42.4-2.el7_6.x86_64
    ---> Package passwd.x86_64 0:0.79-4.el7 will be installed
    --> Processing Dependency: libuser.so.1()(64bit) for package: passwd-0.79-4.el7.x86_64
    ---> Package patch.x86_64 0:2.7.1-10.el7_5 will be installed
    ---> Package perl.x86_64 4:5.16.3-294.el7_6 will be installed
    --> Processing Dependency: perl(Scalar::Util) >= 1.10 for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Socket) >= 1.3 for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Carp) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Filter::Util::Call) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Pod::Simple::Search) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Pod::Simple::XHTML) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Scalar::Util) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Socket) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Storable) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Time::HiRes) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(Time::Local) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(constant) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(threads) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(threads::shared) for package: 4:perl-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl-macros for package: 4:perl-5.16.3-294.el7_6.x86_64
    ---> Package perl-Error.noarch 1:0.17020-2.el7 will be installed
    ---> Package perl-Exporter.noarch 0:5.68-3.el7 will be installed
    ---> Package perl-File-Path.noarch 0:2.09-2.el7 will be installed
    ---> Package perl-File-Temp.noarch 0:0.23.01-3.el7 will be installed
    ---> Package perl-Getopt-Long.noarch 0:2.40-3.el7 will be installed
    --> Processing Dependency: perl(Pod::Usage) >= 1.14 for package: perl-Getopt-Long-2.40-3.el7.noarch
    --> Processing Dependency: perl(Text::ParseWords) for package: perl-Getopt-Long-2.40-3.el7.noarch
    ---> Package perl-Git.noarch 0:1.8.3.1-20.el7 will be installed
    ---> Package perl-PathTools.x86_64 0:3.40-5.el7 will be installed
    ---> Package perl-TermReadKey.x86_64 0:2.30-20.el7 will be installed
    ---> Package perl-libs.x86_64 4:5.16.3-294.el7_6 will be installed
    ---> Package procps-ng.x86_64 0:3.3.10-23.el7 will be installed
    ---> Package psmisc.x86_64 0:22.20-15.el7 will be installed
    ---> Package pycairo.x86_64 0:1.8.10-8.el7 will be installed
    ---> Package pygtk2.x86_64 0:2.24.0-9.el7 will be installed
    --> Processing Dependency: pygobject2 for package: pygtk2-2.24.0-9.el7.x86_64
    ---> Package pyparsing.noarch 0:1.5.6-9.el7 will be installed
    ---> Package python-dateutil.noarch 0:1.5-7.el7 will be installed
    ---> Package python-ipython-console.noarch 0:3.2.1-1.el7 will be installed
    --> Processing Dependency: python-mistune >= 0.3.1 for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: pexpect for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: python-decorator for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: python-jsonschema for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: python-path for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: python-simplegeneric for package: python-ipython-console-3.2.1-1.el7.noarch
    --> Processing Dependency: python-zmq for package: python-ipython-console-3.2.1-1.el7.noarch
    ---> Package python-ipython-gui.noarch 0:3.2.1-1.el7 will be installed
    --> Processing Dependency: PyQt4 for package: python-ipython-gui-3.2.1-1.el7.noarch
    --> Processing Dependency: python-pygments for package: python-ipython-gui-3.2.1-1.el7.noarch
    ---> Package python-libs.x86_64 0:2.7.5-76.el7 will be updated
    ---> Package python-libs.x86_64 0:2.7.5-80.el7_6 will be an update
    ---> Package python-nose.noarch 0:1.3.7-1.el7 will be installed
    ---> Package python-setuptools.noarch 0:0.9.8-7.el7 will be installed
    --> Processing Dependency: python-backports-ssl_match_hostname for package: python-setuptools-0.9.8-7.el7.noarch
    ---> Package pytz.noarch 0:2016.10-2.el7 will be installed
    ---> Package redhat-lsb-submod-security.x86_64 0:4.1-27.el7 will be installed
    ---> Package rsync.x86_64 0:3.1.2-6.el7_6.1 will be installed
    ---> Package shadow-utils.x86_64 2:4.1.5.1-25.el7_6.1 will be installed
    --> Processing Dependency: libsemanage.so.1(LIBSEMANAGE_1.0)(64bit) for package: 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64
    --> Processing Dependency: libsemanage.so.1()(64bit) for package: 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64
    ---> Package spax.x86_64 0:1.5.2-13.el7 will be installed
    ---> Package ssmtp.x86_64 0:2.64-14.el7 will be installed
    ---> Package stix-fonts.noarch 0:1.1.0-5.el7 will be installed
    ---> Package systemd.x86_64 0:219-62.el7_6.7 will be installed
    --> Processing Dependency: kmod >= 18-4 for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: acl for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libcryptsetup.so.12(CRYPTSETUP_2.0)(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libdw.so.1(ELFUTILS_0.122)(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libdw.so.1(ELFUTILS_0.130)(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libdw.so.1(ELFUTILS_0.158)(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libkmod.so.2(LIBKMOD_5)(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libcryptsetup.so.12()(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libdw.so.1()(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libkmod.so.2()(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: liblz4.so.1()(64bit) for package: systemd-219-62.el7_6.7.x86_64
    --> Processing Dependency: libqrencode.so.3()(64bit) for package: systemd-219-62.el7_6.7.x86_64
    ---> Package sysvinit-tools.x86_64 0:2.88-14.dsf.el7 will be installed
    ---> Package texlive-dvipng-bin.x86_64 2:svn26509.0-43.20130427_r30134.el7 will be installed
    --> Processing Dependency: texlive-kpathsea-lib = 2:2012-43.20130427_r30134.el7 for package: 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64
    --> Processing Dependency: tex-dvipng for package: 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64
    --> Processing Dependency: texlive-base for package: 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64
    --> Processing Dependency: libkpathsea.so.6()(64bit) for package: 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64
    --> Processing Dependency: libt1.so.5()(64bit) for package: 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64
    ---> Package urw-fonts.noarch 0:2.4-16.el7 will be installed
    --> Processing Dependency: xorg-x11-font-utils for package: urw-fonts-2.4-16.el7.noarch
    ---> Package util-linux.x86_64 0:2.23.2-59.el7_6.1 will be installed
    --> Processing Dependency: libsmartcols = 2.23.2-59.el7_6.1 for package: util-linux-2.23.2-59.el7_6.1.x86_64
    --> Processing Dependency: libsmartcols.so.1(SMARTCOLS_2.25)(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
    --> Processing Dependency: libutempter.so.0(UTEMPTER_1.1)(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
    --> Processing Dependency: libsmartcols.so.1()(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
    --> Processing Dependency: libutempter.so.0()(64bit) for package: util-linux-2.23.2-59.el7_6.1.x86_64
    ---> Package vim-common.x86_64 2:7.4.160-6.el7_6 will be installed
    --> Processing Dependency: vim-filesystem for package: 2:vim-common-7.4.160-6.el7_6.x86_64
    --> Running transaction check
    ---> Package OpenEXR-libs.x86_64 0:1.7.1-7.el7 will be installed
    ---> Package PyQt4.x86_64 0:4.10.1-13.el7 will be installed
    --> Processing Dependency: qt4(x86-64) >= 4.8.5 for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: sip-api(9) >= 9.2 for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: dbus-python for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtCore.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtDBus.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtDeclarative.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtDesigner.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtGui.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtHelp.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtMultimedia.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtNetwork.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtOpenGL.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtScript.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtScriptTools.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtSql.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtSvg.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtTest.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtXml.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libQtXmlPatterns.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    --> Processing Dependency: libphonon.so.4()(64bit) for package: PyQt4-4.10.1-13.el7.x86_64
    ---> Package SDL.x86_64 0:1.2.15-14.el7 will be installed
    ---> Package acl.x86_64 0:2.2.51-14.el7 will be installed
    ---> Package adwaita-icon-theme.noarch 0:3.28.0-1.el7 will be installed
    --> Processing Dependency: adwaita-cursor-theme = 3.28.0-1.el7 for package: adwaita-icon-theme-3.28.0-1.el7.noarch
    ---> Package at-spi2-atk.x86_64 0:2.26.2-1.el7 will be installed
    --> Processing Dependency: at-spi2-core(x86-64) >= 2.25.3 for package: at-spi2-atk-2.26.2-1.el7.x86_64
    --> Processing Dependency: libatspi.so.0()(64bit) for package: at-spi2-atk-2.26.2-1.el7.x86_64
    ---> Package blas.x86_64 0:3.4.2-8.el7 will be installed
    ---> Package colord-libs.x86_64 0:1.3.4-1.el7 will be installed
    --> Processing Dependency: libgusb.so.2(LIBGUSB_0.1.0)(64bit) for package: colord-libs-1.3.4-1.el7.x86_64
    --> Processing Dependency: libgusb.so.2(LIBGUSB_0.1.1)(64bit) for package: colord-libs-1.3.4-1.el7.x86_64
    --> Processing Dependency: libgusb.so.2()(64bit) for package: colord-libs-1.3.4-1.el7.x86_64
    --> Processing Dependency: libusb-1.0.so.0()(64bit) for package: colord-libs-1.3.4-1.el7.x86_64
    ---> Package cracklib.x86_64 0:2.9.0-11.el7 will be installed
    ---> Package cracklib-dicts.x86_64 0:2.9.0-11.el7 will be installed
    ---> Package cronie-anacron.x86_64 0:1.4.11-20.el7_6 will be installed
    --> Processing Dependency: crontabs for package: cronie-anacron-1.4.11-20.el7_6.x86_64
    ---> Package cryptsetup-libs.x86_64 0:2.0.3-3.el7 will be installed
    --> Processing Dependency: libdevmapper.so.1.02(Base)(64bit) for package: cryptsetup-libs-2.0.3-3.el7.x86_64
    --> Processing Dependency: libdevmapper.so.1.02(DM_1_02_97)(64bit) for package: cryptsetup-libs-2.0.3-3.el7.x86_64
    --> Processing Dependency: libdevmapper.so.1.02()(64bit) for package: cryptsetup-libs-2.0.3-3.el7.x86_64
    --> Processing Dependency: libjson-c.so.2()(64bit) for package: cryptsetup-libs-2.0.3-3.el7.x86_64
    ---> Package cups-libs.x86_64 1:1.6.3-35.el7 will be installed
    ---> Package dbus.x86_64 1:1.10.24-13.el7_6 will be installed
    ---> Package dbus-glib.x86_64 0:0.100-7.el7 will be installed
    ---> Package dconf.x86_64 0:0.28.0-4.el7 will be installed
    ---> Package dejavu-fonts-common.noarch 0:2.33-6.el7 will be installed
    ---> Package elfutils-libs.x86_64 0:0.172-2.el7 will be installed
    --> Processing Dependency: default-yama-scope for package: elfutils-libs-0.172-2.el7.x86_64
    ---> Package emacs-filesystem.noarch 1:24.3-22.el7 will be installed
    ---> Package fipscheck-lib.x86_64 0:1.4.1-6.el7 will be installed
    --> Processing Dependency: /usr/bin/fipscheck for package: fipscheck-lib-1.4.1-6.el7.x86_64
    ---> Package fontpackages-filesystem.noarch 0:1.44-8.el7 will be installed
    ---> Package fribidi.x86_64 0:1.0.2-1.el7 will be installed
    ---> Package gettext-libs.x86_64 0:0.19.8.1-2.el7 will be installed
    ---> Package ghostscript-fonts.noarch 0:5.50-32.el7 will be installed
    ---> Package groff-base.x86_64 0:1.22.2-8.el7 will be installed
    ---> Package gtk-update-icon-cache.x86_64 0:3.22.30-3.el7 will be installed
    ---> Package harfbuzz.x86_64 0:1.7.5-2.el7 will be installed
    --> Processing Dependency: libgraphite2.so.3()(64bit) for package: harfbuzz-1.7.5-2.el7.x86_64
    ---> Package hicolor-icon-theme.noarch 0:0.12-7.el7 will be installed
    ---> Package ilmbase.x86_64 0:1.0.3-7.el7 will be installed
    ---> Package jasper-libs.x86_64 0:1.900.1-33.el7 will be installed
    ---> Package jbigkit-libs.x86_64 0:2.0-11.el7 will be installed
    ---> Package json-glib.x86_64 0:1.4.2-2.el7 will be installed
    ---> Package keyutils-libs-devel.x86_64 0:1.5.8-3.el7 will be installed
    ---> Package kmod.x86_64 0:20-23.el7 will be installed
    --> Processing Dependency: /usr/bin/xz for package: kmod-20-23.el7.x86_64
    --> Processing Dependency: dracut for package: kmod-20-23.el7.x86_64
    ---> Package kmod-libs.x86_64 0:20-23.el7 will be installed
    ---> Package krb5-libs.x86_64 0:1.15.1-34.el7 will be updated
    ---> Package krb5-libs.x86_64 0:1.15.1-37.el7_6 will be an update
    ---> Package lcms2.x86_64 0:2.6-3.el7 will be installed
    ---> Package libX11-common.noarch 0:1.6.5-2.el7 will be installed
    ---> Package libXcomposite.x86_64 0:0.4.4-4.1.el7 will be installed
    ---> Package libXcursor.x86_64 0:1.1.15-1.el7 will be installed
    ---> Package libXdamage.x86_64 0:1.1.4-4.1.el7 will be installed
    ---> Package libXfixes.x86_64 0:5.0.3-1.el7 will be installed
    ---> Package libXi.x86_64 0:1.7.9-1.el7 will be installed
    ---> Package libXinerama.x86_64 0:1.1.3-2.1.el7 will be installed
    ---> Package libXrandr.x86_64 0:1.5.1-2.el7 will be installed
    ---> Package libcom_err-devel.x86_64 0:1.42.9-13.el7 will be installed
    ---> Package libcroco.x86_64 0:0.6.12-4.el7 will be installed
    ---> Package libedit.x86_64 0:3.0-12.20121213cvs.el7 will be installed
    ---> Package libepoxy.x86_64 0:1.5.2-1.el7 will be installed
    ---> Package libglvnd-egl.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    --> Processing Dependency: libglvnd(x86-64) = 1:1.0.1-0.8.git5baa1e5.el7 for package: 1:libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: mesa-libEGL(x86-64) >= 13.0.4-1 for package: 1:libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libGLdispatch.so.0()(64bit) for package: 1:libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64
    ---> Package libglvnd-glx.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    --> Processing Dependency: mesa-libGL(x86-64) >= 13.0.4-1 for package: 1:libglvnd-glx-1.0.1-0.8.git5baa1e5.el7.x86_64
    ---> Package libkadm5.x86_64 0:1.15.1-37.el7_6 will be installed
    ---> Package liblockfile.x86_64 0:1.08-17.el7 will be installed
    ---> Package libpipeline.x86_64 0:1.2.3-3.el7 will be installed
    ---> Package libpwquality.x86_64 0:1.2.3-5.el7 will be installed
    ---> Package libselinux-devel.x86_64 0:2.5-14.1.el7 will be installed
    --> Processing Dependency: libsepol-devel(x86-64) >= 2.5-10 for package: libselinux-devel-2.5-14.1.el7.x86_64
    --> Processing Dependency: pkgconfig(libpcre) for package: libselinux-devel-2.5-14.1.el7.x86_64
    --> Processing Dependency: pkgconfig(libsepol) for package: libselinux-devel-2.5-14.1.el7.x86_64
    ---> Package libsemanage.x86_64 0:2.5-14.el7 will be installed
    --> Processing Dependency: libustr-1.0.so.1(USTR_1.0)(64bit) for package: libsemanage-2.5-14.el7.x86_64
    --> Processing Dependency: libustr-1.0.so.1(USTR_1.0.1)(64bit) for package: libsemanage-2.5-14.el7.x86_64
    --> Processing Dependency: libustr-1.0.so.1()(64bit) for package: libsemanage-2.5-14.el7.x86_64
    ---> Package libsmartcols.x86_64 0:2.23.2-59.el7_6.1 will be installed
    ---> Package libthai.x86_64 0:0.1.14-9.el7 will be installed
    ---> Package libunistring.x86_64 0:0.9.3-9.el7 will be installed
    ---> Package libuser.x86_64 0:0.60-9.el7 will be installed
    ---> Package libutempter.x86_64 0:1.1.6-4.el7 will be installed
    ---> Package libverto-devel.x86_64 0:0.2.5-4.el7 will be installed
    ---> Package libwayland-client.x86_64 0:1.15.0-1.el7 will be installed
    ---> Package libwayland-cursor.x86_64 0:1.15.0-1.el7 will be installed
    ---> Package libwayland-egl.x86_64 0:1.15.0-1.el7 will be installed
    ---> Package libwmf-lite.x86_64 0:0.2.8.4-41.el7_1 will be installed
    ---> Package libxcb.x86_64 0:1.13-1.el7 will be installed
    --> Processing Dependency: libXau.so.6()(64bit) for package: libxcb-1.13-1.el7.x86_64
    ---> Package libxkbcommon.x86_64 0:0.7.1-1.el7 will be installed
    --> Processing Dependency: xkeyboard-config for package: libxkbcommon-0.7.1-1.el7.x86_64
    ---> Package lz4.x86_64 0:1.7.5-2.el7 will be installed
    ---> Package lzo.x86_64 0:2.06-8.el7 will be installed
    ---> Package m17n-db.noarch 0:1.6.4-4.el7 will be installed
    ---> Package nettle.x86_64 0:2.7.1-8.el7 will be installed
    ---> Package openssh.x86_64 0:7.4p1-16.el7 will be installed
    ---> Package perl-Carp.noarch 0:1.26-244.el7 will be installed
    ---> Package perl-Filter.x86_64 0:1.49-3.el7 will be installed
    ---> Package perl-Pod-Simple.noarch 1:3.28-4.el7 will be installed
    --> Processing Dependency: perl(Pod::Escapes) >= 1.04 for package: 1:perl-Pod-Simple-3.28-4.el7.noarch
    --> Processing Dependency: perl(Encode) for package: 1:perl-Pod-Simple-3.28-4.el7.noarch
    ---> Package perl-Pod-Usage.noarch 0:1.63-3.el7 will be installed
    --> Processing Dependency: perl(Pod::Text) >= 3.15 for package: perl-Pod-Usage-1.63-3.el7.noarch
    --> Processing Dependency: perl-Pod-Perldoc for package: perl-Pod-Usage-1.63-3.el7.noarch
    ---> Package perl-Scalar-List-Utils.x86_64 0:1.27-248.el7 will be installed
    ---> Package perl-Socket.x86_64 0:2.010-4.el7 will be installed
    ---> Package perl-Storable.x86_64 0:2.45-3.el7 will be installed
    ---> Package perl-Text-ParseWords.noarch 0:3.29-4.el7 will be installed
    ---> Package perl-Time-HiRes.x86_64 4:1.9725-3.el7 will be installed
    ---> Package perl-Time-Local.noarch 0:1.2300-2.el7 will be installed
    ---> Package perl-constant.noarch 0:1.27-2.el7 will be installed
    ---> Package perl-macros.x86_64 4:5.16.3-294.el7_6 will be installed
    ---> Package perl-threads.x86_64 0:1.87-4.el7 will be installed
    ---> Package perl-threads-shared.x86_64 0:1.43-6.el7 will be installed
    ---> Package pexpect.noarch 0:2.3-11.el7 will be installed
    ---> Package pixman.x86_64 0:0.34.0-1.el7 will be installed
    ---> Package polkit.x86_64 0:0.112-18.el7_6.1 will be installed
    --> Processing Dependency: libmozjs-17.0.so(mozjs_17.0)(64bit) for package: polkit-0.112-18.el7_6.1.x86_64
    --> Processing Dependency: polkit-pkla-compat for package: polkit-0.112-18.el7_6.1.x86_64
    --> Processing Dependency: libmozjs-17.0.so()(64bit) for package: polkit-0.112-18.el7_6.1.x86_64
    ---> Package poppler-data.noarch 0:0.4.6-3.el7 will be installed
    ---> Package pygobject2.x86_64 0:2.28.6-11.el7 will be installed
    ---> Package python-backports-ssl_match_hostname.noarch 0:3.5.0.1-1.el7 will be installed
    --> Processing Dependency: python-backports for package: python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch
    --> Processing Dependency: python-ipaddress for package: python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch
    ---> Package python-decorator.noarch 0:3.4.0-3.el7 will be installed
    ---> Package python-mistune.x86_64 0:0.8.3-1.el7 will be installed
    ---> Package python-path.noarch 0:5.2-1.el7 will be installed
    ---> Package python-pygments.noarch 0:1.4-10.el7 will be installed
    --> Processing Dependency: python-imaging for package: python-pygments-1.4-10.el7.noarch
    ---> Package python-simplegeneric.noarch 0:0.8-7.el7 will be installed
    ---> Package python2-jsonschema.noarch 0:2.5.1-4.el7 will be installed
    --> Processing Dependency: python-repoze-lru for package: python2-jsonschema-2.5.1-4.el7.noarch
    ---> Package python2-zmq.x86_64 0:14.7.0-8.el7 will be installed
    --> Processing Dependency: libzmq.so.5()(64bit) for package: python2-zmq-14.7.0-8.el7.x86_64
    ---> Package qrencode-libs.x86_64 0:3.4.1-3.el7 will be installed
    ---> Package rest.x86_64 0:0.8.1-2.el7 will be installed
    --> Processing Dependency: libsoup-2.4.so.1()(64bit) for package: rest-0.8.1-2.el7.x86_64
    --> Processing Dependency: libsoup-gnome-2.4.so.1()(64bit) for package: rest-0.8.1-2.el7.x86_64
    ---> Package systemd-libs.x86_64 0:219-62.el7_6.7 will be installed
    ---> Package t1lib.x86_64 0:5.1.2-14.el7 will be installed
    ---> Package texlive-base.noarch 2:2012-43.20130427_r30134.el7 will be installed
    ---> Package texlive-dvipng.noarch 2:svn26689.1.14-43.el7 will be installed
    --> Processing Dependency: texlive-kpathsea-bin for package: 2:texlive-dvipng-svn26689.1.14-43.el7.noarch
    --> Processing Dependency: tex-kpathsea for package: 2:texlive-dvipng-svn26689.1.14-43.el7.noarch
    ---> Package texlive-kpathsea-lib.x86_64 2:2012-43.20130427_r30134.el7 will be installed
    ---> Package trousers.x86_64 0:0.3.14-2.el7 will be installed
    ---> Package vim-filesystem.x86_64 2:7.4.160-6.el7_6 will be installed
    ---> Package xorg-x11-font-utils.x86_64 1:7.5-21.el7 will be installed
    --> Processing Dependency: libfontenc.so.1()(64bit) for package: 1:xorg-x11-font-utils-7.5-21.el7.x86_64
    --> Running transaction check
    ---> Package adwaita-cursor-theme.noarch 0:3.28.0-1.el7 will be installed
    ---> Package at-spi2-core.x86_64 0:2.28.0-1.el7 will be installed
    --> Processing Dependency: libXtst.so.6()(64bit) for package: at-spi2-core-2.28.0-1.el7.x86_64
    ---> Package crontabs.noarch 0:1.11-6.20121102git.el7 will be installed
    ---> Package dbus-python.x86_64 0:1.1.1-9.el7 will be installed
    ---> Package device-mapper-libs.x86_64 7:1.02.149-10.el7_6.8 will be installed
    --> Processing Dependency: device-mapper = 7:1.02.149-10.el7_6.8 for package: 7:device-mapper-libs-1.02.149-10.el7_6.8.x86_64
    ---> Package dracut.x86_64 0:033-554.el7 will be installed
    --> Processing Dependency: hardlink for package: dracut-033-554.el7.x86_64
    --> Processing Dependency: kpartx for package: dracut-033-554.el7.x86_64
    ---> Package elfutils-default-yama-scope.noarch 0:0.172-2.el7 will be installed
    ---> Package fipscheck.x86_64 0:1.4.1-6.el7 will be installed
    ---> Package graphite2.x86_64 0:1.3.10-1.el7_3 will be installed
    ---> Package json-c.x86_64 0:0.11-4.el7_0 will be installed
    ---> Package libXau.x86_64 0:1.0.8-2.1.el7 will be installed
    ---> Package libfontenc.x86_64 0:1.1.3-3.el7 will be installed
    ---> Package libglvnd.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    ---> Package libgusb.x86_64 0:0.2.9-1.el7 will be installed
    ---> Package libsepol-devel.x86_64 0:2.5-10.el7 will be installed
    ---> Package libsoup.x86_64 0:2.62.2-2.el7 will be installed
    --> Processing Dependency: glib-networking(x86-64) >= 2.38.0 for package: libsoup-2.62.2-2.el7.x86_64
    ---> Package libusbx.x86_64 0:1.0.21-1.el7 will be installed
    ---> Package mesa-libEGL.x86_64 0:18.0.5-4.el7_6 will be installed
    --> Processing Dependency: mesa-libgbm = 18.0.5-4.el7_6 for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libdrm.so.2()(64bit) for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libgbm.so.1()(64bit) for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libglapi.so.0()(64bit) for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libwayland-server.so.0()(64bit) for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libxshmfence.so.1()(64bit) for package: mesa-libEGL-18.0.5-4.el7_6.x86_64
    ---> Package mesa-libGL.x86_64 0:18.0.5-4.el7_6 will be installed
    --> Processing Dependency: libXxf86vm.so.1()(64bit) for package: mesa-libGL-18.0.5-4.el7_6.x86_64
    ---> Package mozjs17.x86_64 0:17.0.0-20.el7 will be installed
    ---> Package pcre-devel.x86_64 0:8.32-17.el7 will be installed
    ---> Package perl-Encode.x86_64 0:2.51-7.el7 will be installed
    ---> Package perl-Pod-Escapes.noarch 1:1.04-294.el7_6 will be installed
    ---> Package perl-Pod-Perldoc.noarch 0:3.20-4.el7 will be installed
    --> Processing Dependency: perl(HTTP::Tiny) for package: perl-Pod-Perldoc-3.20-4.el7.noarch
    --> Processing Dependency: perl(parent) for package: perl-Pod-Perldoc-3.20-4.el7.noarch
    ---> Package perl-podlators.noarch 0:2.5.1-3.el7 will be installed
    ---> Package phonon.x86_64 0:4.6.0-10.el7 will be installed
    --> Processing Dependency: phonon-backend(x86-64) >= 4.4 for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: pulseaudio-libs(x86-64) >= 3.0 for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: kde-filesystem for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: libpulse-mainloop-glib.so.0(PULSE_0)(64bit) for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: libpulse.so.0(PULSE_0)(64bit) for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: libpulse-mainloop-glib.so.0()(64bit) for package: phonon-4.6.0-10.el7.x86_64
    --> Processing Dependency: libpulse.so.0()(64bit) for package: phonon-4.6.0-10.el7.x86_64
    ---> Package polkit-pkla-compat.x86_64 0:0.1-4.el7 will be installed
    ---> Package python-backports.x86_64 0:1.0-8.el7 will be installed
    ---> Package python-ipaddress.noarch 0:1.0.16-2.el7 will be installed
    ---> Package python-pillow.x86_64 0:2.0.0-19.gitd1c6db8.el7 will be installed
    --> Processing Dependency: libwebp.so.4()(64bit) for package: python-pillow-2.0.0-19.gitd1c6db8.el7.x86_64
    ---> Package python-repoze-lru.noarch 0:0.4-3.el7 will be installed
    ---> Package qt.x86_64 1:4.8.7-3.el7_6 will be installed
    --> Processing Dependency: qt-settings for package: 1:qt-4.8.7-3.el7_6.x86_64
    ---> Package qt-x11.x86_64 1:4.8.7-3.el7_6 will be installed
    --> Processing Dependency: libmng.so.1()(64bit) for package: 1:qt-x11-4.8.7-3.el7_6.x86_64
    ---> Package sip.x86_64 0:4.14.6-4.el7 will be installed
    ---> Package texlive-kpathsea.noarch 2:svn28792.0-43.el7 will be installed
    ---> Package texlive-kpathsea-bin.x86_64 2:svn27347.0-43.20130427_r30134.el7 will be installed
    ---> Package ustr.x86_64 0:1.0.4-16.el7 will be installed
    ---> Package xkeyboard-config.noarch 0:2.24-1.el7 will be installed
    ---> Package xz.x86_64 0:5.2.2-1.el7 will be installed
    ---> Package zeromq.x86_64 0:4.1.4-6.el7 will be installed
    --> Processing Dependency: libpgm-5.2.so.0()(64bit) for package: zeromq-4.1.4-6.el7.x86_64
    --> Processing Dependency: libsodium.so.23()(64bit) for package: zeromq-4.1.4-6.el7.x86_64
    --> Running transaction check
    ---> Package device-mapper.x86_64 7:1.02.149-10.el7_6.8 will be installed
    ---> Package glib-networking.x86_64 0:2.56.1-1.el7 will be installed
    --> Processing Dependency: gsettings-desktop-schemas for package: glib-networking-2.56.1-1.el7.x86_64
    --> Processing Dependency: libproxy.so.1()(64bit) for package: glib-networking-2.56.1-1.el7.x86_64
    ---> Package hardlink.x86_64 1:1.0-19.el7 will be installed
    ---> Package kde-filesystem.x86_64 0:4-47.el7 will be installed
    ---> Package kpartx.x86_64 0:0.4.9-123.el7 will be installed
    ---> Package libXtst.x86_64 0:1.2.3-1.el7 will be installed
    ---> Package libXxf86vm.x86_64 0:1.1.4-1.el7 will be installed
    ---> Package libdrm.x86_64 0:2.4.91-3.el7 will be installed
    --> Processing Dependency: libpciaccess.so.0()(64bit) for package: libdrm-2.4.91-3.el7.x86_64
    ---> Package libmng.x86_64 0:1.0.10-14.el7 will be installed
    ---> Package libsodium.x86_64 0:1.0.18-1.el7 will be installed
    ---> Package libwayland-server.x86_64 0:1.15.0-1.el7 will be installed
    ---> Package libwebp.x86_64 0:0.3.0-7.el7 will be installed
    ---> Package libxshmfence.x86_64 0:1.2-1.el7 will be installed
    ---> Package mesa-libgbm.x86_64 0:18.0.5-4.el7_6 will be installed
    ---> Package mesa-libglapi.x86_64 0:18.0.5-4.el7_6 will be installed
    ---> Package openpgm.x86_64 0:5.2.122-2.el7 will be installed
    ---> Package perl-HTTP-Tiny.noarch 0:0.033-3.el7 will be installed
    ---> Package perl-parent.noarch 1:0.225-244.el7 will be installed
    ---> Package phonon-backend-gstreamer.x86_64 2:4.6.3-3.el7 will be installed
    --> Processing Dependency: gstreamer-plugins-good for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstapp-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstaudio-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstbase-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstinterfaces-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstpbutils-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstreamer-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    --> Processing Dependency: libgstvideo-0.10.so.0()(64bit) for package: 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64
    ---> Package pulseaudio-libs.x86_64 0:10.0-5.el7 will be installed
    --> Processing Dependency: libsndfile.so.1(libsndfile.so.1.0)(64bit) for package: pulseaudio-libs-10.0-5.el7.x86_64
    --> Processing Dependency: libasyncns.so.0()(64bit) for package: pulseaudio-libs-10.0-5.el7.x86_64
    --> Processing Dependency: libsndfile.so.1()(64bit) for package: pulseaudio-libs-10.0-5.el7.x86_64
    --> Processing Dependency: libwrap.so.0()(64bit) for package: pulseaudio-libs-10.0-5.el7.x86_64
    ---> Package pulseaudio-libs-glib2.x86_64 0:10.0-5.el7 will be installed
    ---> Package qt-settings.noarch 0:19-23.8.el7 will be installed
    --> Processing Dependency: pciutils for package: qt-settings-19-23.8.el7.noarch
    --> Running transaction check
    ---> Package gsettings-desktop-schemas.x86_64 0:3.28.0-2.el7 will be installed
    ---> Package gstreamer.x86_64 0:0.10.36-7.el7 will be installed
    --> Processing Dependency: gstreamer-tools >= 0.10.36 for package: gstreamer-0.10.36-7.el7.x86_64
    ---> Package gstreamer-plugins-base.x86_64 0:0.10.36-10.el7 will be installed
    --> Processing Dependency: iso-codes for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libtheoradec.so.1(libtheoradec_1.0)(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libtheoraenc.so.1(libtheoraenc_1.0)(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libXv.so.1()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libcdda_interface.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libcdda_paranoia.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libogg.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: liborc-0.4.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: liborc-test-0.4.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libtheoradec.so.1()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libtheoraenc.so.1()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libvisual-0.4.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libvorbis.so.0()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    --> Processing Dependency: libvorbisenc.so.2()(64bit) for package: gstreamer-plugins-base-0.10.36-10.el7.x86_64
    ---> Package gstreamer-plugins-good.x86_64 0:0.10.31-13.el7 will be installed
    --> Processing Dependency: libFLAC.so.8()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libavc1394.so.0()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libdv.so.4()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libiec61883.so.0()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libraw1394.so.11()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: librom1394.so.0()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libshout.so.3()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libspeex.so.1()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libtag.so.1()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libv4l2.so.0()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    --> Processing Dependency: libwavpack.so.1()(64bit) for package: gstreamer-plugins-good-0.10.31-13.el7.x86_64
    ---> Package libasyncns.x86_64 0:0.8-7.el7 will be installed
    ---> Package libpciaccess.x86_64 0:0.14-1.el7 will be installed
    --> Processing Dependency: hwdata for package: libpciaccess-0.14-1.el7.x86_64
    ---> Package libproxy.x86_64 0:0.4.11-11.el7 will be installed
    --> Processing Dependency: libmodman.so.1()(64bit) for package: libproxy-0.4.11-11.el7.x86_64
    ---> Package libsndfile.x86_64 0:1.0.25-10.el7 will be installed
    --> Processing Dependency: libgsm.so.1()(64bit) for package: libsndfile-1.0.25-10.el7.x86_64
    ---> Package pciutils.x86_64 0:3.5.1-3.el7 will be installed
    --> Processing Dependency: pciutils-libs = 3.5.1-3.el7 for package: pciutils-3.5.1-3.el7.x86_64
    --> Processing Dependency: libpci.so.3(LIBPCI_3.0)(64bit) for package: pciutils-3.5.1-3.el7.x86_64
    --> Processing Dependency: libpci.so.3(LIBPCI_3.1)(64bit) for package: pciutils-3.5.1-3.el7.x86_64
    --> Processing Dependency: libpci.so.3(LIBPCI_3.3)(64bit) for package: pciutils-3.5.1-3.el7.x86_64
    --> Processing Dependency: libpci.so.3(LIBPCI_3.5)(64bit) for package: pciutils-3.5.1-3.el7.x86_64
    --> Processing Dependency: libpci.so.3()(64bit) for package: pciutils-3.5.1-3.el7.x86_64
    ---> Package tcp_wrappers-libs.x86_64 0:7.6-77.el7 will be installed
    --> Running transaction check
    ---> Package cdparanoia-libs.x86_64 0:10.2-17.el7 will be installed
    ---> Package flac-libs.x86_64 0:1.3.0-5.el7_1 will be installed
    ---> Package gsm.x86_64 0:1.0.13-11.el7 will be installed
    ---> Package gstreamer-tools.x86_64 0:0.10.36-7.el7 will be installed
    ---> Package hwdata.x86_64 0:0.252-9.1.el7 will be installed
    ---> Package iso-codes.noarch 0:3.46-2.el7 will be installed
    --> Processing Dependency: xml-common for package: iso-codes-3.46-2.el7.noarch
    ---> Package libXv.x86_64 0:1.0.11-1.el7 will be installed
    ---> Package libavc1394.x86_64 0:0.5.3-14.el7 will be installed
    ---> Package libdv.x86_64 0:1.0.0-17.el7 will be installed
    ---> Package libiec61883.x86_64 0:1.2.0-10.el7 will be installed
    ---> Package libmodman.x86_64 0:2.0.1-8.el7 will be installed
    ---> Package libogg.x86_64 2:1.3.0-7.el7 will be installed
    ---> Package libraw1394.x86_64 0:2.1.0-2.el7 will be installed
    ---> Package libshout.x86_64 0:2.2.2-11.el7 will be installed
    ---> Package libtheora.x86_64 1:1.1.1-8.el7 will be installed
    ---> Package libv4l.x86_64 0:0.9.5-4.el7 will be installed
    ---> Package libvisual.x86_64 0:0.4.0-16.el7 will be installed
    ---> Package libvorbis.x86_64 1:1.3.3-8.el7.1 will be installed
    ---> Package orc.x86_64 0:0.4.26-1.el7 will be installed
    ---> Package pciutils-libs.x86_64 0:3.5.1-3.el7 will be installed
    ---> Package speex.x86_64 0:1.2-0.19.rc1.el7 will be installed
    ---> Package taglib.x86_64 0:1.8-7.20130218git.el7 will be installed
    ---> Package wavpack.x86_64 0:4.60.1-9.el7 will be installed
    --> Running transaction check
    ---> Package xml-common.noarch 0:0.6.3-39.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                                  Arch        Version                                  Repository        Size
    ======================================================================================================================
    Installing:
     bison                                    x86_64      3.0.4-2.el7                              sl               631 k
     bzip2                                    x86_64      1.0.6-13.el7                             sl                51 k
     ccache                                   x86_64      3.3.4-1.el7                              epel             211 k
     cmake                                    x86_64      2.8.12.2-2.el7                           sl               7.0 M
     distcc                                   x86_64      3.2rc1-22.el7                            epel             514 k
     emacs                                    x86_64      1:24.3-22.el7                            sl               2.7 M
     git                                      x86_64      1.8.3.1-20.el7                           sl-security      3.7 M
     graphviz                                 x86_64      2.30.1-21.el7                            sl               1.2 M
     hostname                                 x86_64      3.13-3.el7                               sl                16 k
     jq                                       x86_64      1.5-1.el7                                epel             153 k
     lbzip2                                   x86_64      2.5-1.el7                                epel              90 k
     libuuid-devel                            x86_64      2.23.2-59.el7_6.1                        sl-fastbugs       90 k
     make                                     x86_64      1:3.82-23.el7                            sl               420 k
     numpy                                    x86_64      1:1.7.1-13.el7                           sl               2.3 M
     openssl-devel                            x86_64      1:1.0.2k-16.el7_6.1                      sl-security      1.4 M
     pkgconfig                                x86_64      1:0.27.1-4.el7                           sl                53 k
     python-devel                             x86_64      2.7.5-80.el7_6                           sl-security      380 k
     python-ipython                           noarch      3.2.1-1.el7                              epel              13 k
     python-matplotlib                        x86_64      1.2.0-15.el7                             sl                26 M
     python2-pip                              noarch      8.1.2-8.el7                              epel             1.7 M
     redhat-lsb-core                          x86_64      4.1-27.el7                               sl                36 k
     tar                                      x86_64      2:1.26-35.el7                            sl               785 k
     time                                     x86_64      1.7-45.el7                               sl                29 k
     valgrind                                 x86_64      1:3.13.0-13.el7                          sl               3.9 M
     vim-enhanced                             x86_64      2:7.4.160-6.el7_6                        sl-security      1.0 M
     which                                    x86_64      2.20-7.el7                               sl                40 k
     zlib-devel                               x86_64      1.2.7-18.el7                             sl                46 k
    Updating:
     libuuid                                  x86_64      2.23.2-59.el7_6.1                        sl-fastbugs       81 k
     python                                   x86_64      2.7.5-80.el7_6                           sl-security       92 k
    Installing for dependencies:
     GConf2                                   x86_64      3.2.6-8.el7                              sl               1.0 M
     ImageMagick                              x86_64      6.7.8.9-16.el7_6                         sl-fastbugs      2.0 M
     OpenEXR-libs                             x86_64      1.7.1-7.el7                              sl               216 k
     PyQt4                                    x86_64      4.10.1-13.el7                            sl               2.9 M
     SDL                                      x86_64      1.2.15-14.el7                            sl               203 k
     acl                                      x86_64      2.2.51-14.el7                            sl                78 k
     adwaita-cursor-theme                     noarch      3.28.0-1.el7                             sl               502 k
     adwaita-icon-theme                       noarch      3.28.0-1.el7                             sl                11 M
     agg                                      x86_64      2.5-18.el7                               sl               144 k
     alsa-lib                                 x86_64      1.1.6-2.el7                              sl               399 k
     at                                       x86_64      3.1.13-24.el7                            sl                49 k
     at-spi2-atk                              x86_64      2.26.2-1.el7                             sl                76 k
     at-spi2-core                             x86_64      2.28.0-1.el7                             sl               150 k
     atk                                      x86_64      2.28.1-1.el7                             sl               234 k
     atlas                                    x86_64      3.10.1-12.el7                            sl               4.3 M
     avahi-libs                               x86_64      0.6.31-19.el7                            sl                59 k
     bc                                       x86_64      1.06.95-13.el7                           sl               114 k
     blas                                     x86_64      3.4.2-8.el7                              sl               398 k
     cairo                                    x86_64      1.15.12-3.el7                            sl               691 k
     cairo-gobject                            x86_64      1.15.12-3.el7                            sl                24 k
     cdparanoia-libs                          x86_64      10.2-17.el7                              sl                55 k
     colord-libs                              x86_64      1.3.4-1.el7                              sl               185 k
     cracklib                                 x86_64      2.9.0-11.el7                             sl                79 k
     cracklib-dicts                           x86_64      2.9.0-11.el7                             sl               3.6 M
     cronie                                   x86_64      1.4.11-20.el7_6                          sl-fastbugs       88 k
     cronie-anacron                           x86_64      1.4.11-20.el7_6                          sl-fastbugs       34 k
     crontabs                                 noarch      1.11-6.20121102git.el7                   sl                12 k
     cryptsetup-libs                          x86_64      2.0.3-3.el7                              sl               314 k
     cups-client                              x86_64      1:1.6.3-35.el7                           sl               148 k
     cups-libs                                x86_64      1:1.6.3-35.el7                           sl               343 k
     dbus                                     x86_64      1:1.10.24-13.el7_6                       sl-fastbugs      234 k
     dbus-glib                                x86_64      0.100-7.el7                              sl               101 k
     dbus-libs                                x86_64      1:1.10.24-13.el7_6                       sl-fastbugs      161 k
     dbus-python                              x86_64      1.1.1-9.el7                              sl               205 k
     dconf                                    x86_64      0.28.0-4.el7                             sl               101 k
     dejavu-fonts-common                      noarch      2.33-6.el7                               sl                63 k
     dejavu-sans-fonts                        noarch      2.33-6.el7                               sl               1.4 M
     dejavu-sans-mono-fonts                   noarch      2.33-6.el7                               sl               432 k
     desktop-file-utils                       x86_64      0.23-1.el7                               sl                66 k
     device-mapper                            x86_64      7:1.02.149-10.el7_6.8                    sl-fastbugs      287 k
     device-mapper-libs                       x86_64      7:1.02.149-10.el7_6.8                    sl-fastbugs      312 k
     dracut                                   x86_64      033-554.el7                              sl               311 k
     ed                                       x86_64      1.9-4.el7                                sl                71 k
     elfutils-default-yama-scope              noarch      0.172-2.el7                              sl                31 k
     elfutils-libs                            x86_64      0.172-2.el7                              sl               271 k
     emacs-common                             x86_64      1:24.3-22.el7                            sl                17 M
     emacs-filesystem                         noarch      1:24.3-22.el7                            sl                57 k
     file                                     x86_64      5.11-35.el7                              sl                55 k
     fipscheck                                x86_64      1.4.1-6.el7                              sl                20 k
     fipscheck-lib                            x86_64      1.4.1-6.el7                              sl               9.8 k
     flac-libs                                x86_64      1.3.0-5.el7_1                            sl               168 k
     fontconfig                               x86_64      2.13.0-4.3.el7                           sl               242 k
     fontpackages-filesystem                  noarch      1.44-8.el7                               sl               9.0 k
     freetype                                 x86_64      2.8-12.el7_6.1                           sl-fastbugs      359 k
     fribidi                                  x86_64      1.0.2-1.el7                              sl                72 k
     gd                                       x86_64      2.0.35-26.el7                            sl               145 k
     gdk-pixbuf2                              x86_64      2.36.12-3.el7                            sl               512 k
     gettext                                  x86_64      0.19.8.1-2.el7                           sl               1.0 M
     gettext-libs                             x86_64      0.19.8.1-2.el7                           sl               501 k
     ghostscript                              x86_64      9.07-31.el7_6.11                         sl-security      4.3 M
     ghostscript-fonts                        noarch      5.50-32.el7                              sl               323 k
     giflib                                   x86_64      4.1.6-9.el7                              sl                39 k
     glib-networking                          x86_64      2.56.1-1.el7                             sl               135 k
     gnutls                                   x86_64      3.3.29-9.el7_6                           sl-fastbugs      633 k
     gpm-libs                                 x86_64      1.20.7-5.el7                             sl                31 k
     graphite2                                x86_64      1.3.10-1.el7_3                           sl               114 k
     groff-base                               x86_64      1.22.2-8.el7                             sl               941 k
     gsettings-desktop-schemas                x86_64      3.28.0-2.el7                             sl               533 k
     gsm                                      x86_64      1.0.13-11.el7                            sl                29 k
     gstreamer                                x86_64      0.10.36-7.el7                            sl               957 k
     gstreamer-plugins-base                   x86_64      0.10.36-10.el7                           sl               1.2 M
     gstreamer-plugins-good                   x86_64      0.10.31-13.el7                           sl               1.5 M
     gstreamer-tools                          x86_64      0.10.36-7.el7                            sl                26 k
     gtk-update-icon-cache                    x86_64      3.22.30-3.el7                            sl                26 k
     gtk2                                     x86_64      2.24.31-1.el7                            sl               3.4 M
     gtk3                                     x86_64      3.22.30-3.el7                            sl               3.8 M
     gzip                                     x86_64      1.5-10.el7                               sl               125 k
     hardlink                                 x86_64      1:1.0-19.el7                             sl                13 k
     harfbuzz                                 x86_64      1.7.5-2.el7                              sl               251 k
     hicolor-icon-theme                       noarch      0.12-7.el7                               sl                42 k
     hwdata                                   x86_64      0.252-9.1.el7                            sl               1.8 M
     ilmbase                                  x86_64      1.0.3-7.el7                              sl                99 k
     iso-codes                                noarch      3.46-2.el7                               sl               2.7 M
     jasper-libs                              x86_64      1.900.1-33.el7                           sl               143 k
     jbigkit-libs                             x86_64      2.0-11.el7                               sl                46 k
     json-c                                   x86_64      0.11-4.el7_0                             sl                30 k
     json-glib                                x86_64      1.4.2-2.el7                              sl               125 k
     kde-filesystem                           x86_64      4-47.el7                                 sl                47 k
     keyutils-libs-devel                      x86_64      1.5.8-3.el7                              sl                36 k
     kmod                                     x86_64      20-23.el7                                sl               116 k
     kmod-libs                                x86_64      20-23.el7                                sl                48 k
     kpartx                                   x86_64      0.4.9-123.el7                            sl                76 k
     krb5-devel                               x86_64      1.15.1-37.el7_6                          sl-fastbugs      258 k
     lapack                                   x86_64      3.4.2-8.el7                              sl               5.4 M
     lcms2                                    x86_64      2.6-3.el7                                sl               150 k
     less                                     x86_64      458-9.el7                                sl               119 k
     libICE                                   x86_64      1.0.9-9.el7                              sl                65 k
     libSM                                    x86_64      1.2.2-2.el7                              sl                38 k
     libX11                                   x86_64      1.6.5-2.el7                              sl               568 k
     libX11-common                            noarch      1.6.5-2.el7                              sl               150 k
     libXau                                   x86_64      1.0.8-2.1.el7                            sl                28 k
     libXaw                                   x86_64      1.0.13-4.el7                             sl               191 k
     libXcomposite                            x86_64      0.4.4-4.1.el7                            sl                21 k
     libXcursor                               x86_64      1.1.15-1.el7                             sl                29 k
     libXdamage                               x86_64      1.1.4-4.1.el7                            sl                20 k
     libXext                                  x86_64      1.3.3-3.el7                              sl                38 k
     libXfixes                                x86_64      5.0.3-1.el7                              sl                17 k
     libXft                                   x86_64      2.3.2-2.el7                              sl                57 k
     libXi                                    x86_64      1.7.9-1.el7                              sl                39 k
     libXinerama                              x86_64      1.1.3-2.1.el7                            sl                13 k
     libXmu                                   x86_64      1.1.2-2.el7                              sl                70 k
     libXpm                                   x86_64      3.5.12-1.el7                             sl                55 k
     libXrandr                                x86_64      1.5.1-2.el7                              sl                26 k
     libXrender                               x86_64      0.9.10-1.el7                             sl                25 k
     libXt                                    x86_64      1.1.5-3.el7                              sl               172 k
     libXtst                                  x86_64      1.2.3-1.el7                              sl                19 k
     libXv                                    x86_64      1.0.11-1.el7                             sl                18 k
     libXxf86vm                               x86_64      1.1.4-1.el7                              sl                17 k
     libarchive                               x86_64      3.1.2-10.el7_2                           sl               318 k
     libasyncns                               x86_64      0.8-7.el7                                sl                25 k
     libavc1394                               x86_64      0.5.3-14.el7                             sl                50 k
     libcom_err-devel                         x86_64      1.42.9-13.el7                            sl                30 k
     libcroco                                 x86_64      0.6.12-4.el7                             sl                99 k
     libdrm                                   x86_64      2.4.91-3.el7                             sl               145 k
     libdv                                    x86_64      1.0.0-17.el7                             sl                77 k
     libedit                                  x86_64      3.0-12.20121213cvs.el7                   sl                92 k
     libepoxy                                 x86_64      1.5.2-1.el7                              sl               199 k
     libfontenc                               x86_64      1.1.3-3.el7                              sl                30 k
     libgfortran                              x86_64      4.8.5-36.el7_6.2                         sl-fastbugs      284 k
     libglvnd                                 x86_64      1:1.0.1-0.8.git5baa1e5.el7               sl                86 k
     libglvnd-egl                             x86_64      1:1.0.1-0.8.git5baa1e5.el7               sl                42 k
     libglvnd-glx                             x86_64      1:1.0.1-0.8.git5baa1e5.el7               sl               118 k
     libgusb                                  x86_64      0.2.9-1.el7                              sl                39 k
     libiec61883                              x86_64      1.2.0-10.el7                             sl                36 k
     libjpeg-turbo                            x86_64      1.2.90-6.el7                             sl               127 k
     libkadm5                                 x86_64      1.15.1-37.el7_6                          sl-fastbugs      175 k
     liblockfile                              x86_64      1.08-17.el7                              sl                20 k
     libmng                                   x86_64      1.0.10-14.el7                            sl               170 k
     libmodman                                x86_64      2.0.1-8.el7                              sl                27 k
     libogg                                   x86_64      2:1.3.0-7.el7                            sl                23 k
     libotf                                   x86_64      0.9.13-4.el7                             sl                91 k
     libpciaccess                             x86_64      0.14-1.el7                               sl                25 k
     libpipeline                              x86_64      1.2.3-3.el7                              sl                52 k
     libpng                                   x86_64      2:1.5.13-7.el7_2                         sl               212 k
     libproxy                                 x86_64      0.4.11-11.el7                            sl                61 k
     libpwquality                             x86_64      1.2.3-5.el7                              sl                79 k
     libquadmath                              x86_64      4.8.5-36.el7_6.2                         sl-fastbugs      185 k
     libraw1394                               x86_64      2.1.0-2.el7                              sl                63 k
     librsvg2                                 x86_64      2.40.20-1.el7                            sl               126 k
     libselinux-devel                         x86_64      2.5-14.1.el7                             sl               183 k
     libsemanage                              x86_64      2.5-14.el7                               sl               145 k
     libsepol-devel                           x86_64      2.5-10.el7                               sl                74 k
     libshout                                 x86_64      2.2.2-11.el7                             sl                42 k
     libsmartcols                             x86_64      2.23.2-59.el7_6.1                        sl-fastbugs      137 k
     libsndfile                               x86_64      1.0.25-10.el7                            sl               148 k
     libsodium                                x86_64      1.0.18-1.el7                             epel             147 k
     libsoup                                  x86_64      2.62.2-2.el7                             sl               384 k
     libthai                                  x86_64      0.1.14-9.el7                             sl               186 k
     libtheora                                x86_64      1:1.1.1-8.el7                            sl               135 k
     libtiff                                  x86_64      4.0.3-27.el7_3                           sl               169 k
     libtool-ltdl                             x86_64      2.4.2-22.el7_3                           sl                48 k
     libunistring                             x86_64      0.9.3-9.el7                              sl               292 k
     libusbx                                  x86_64      1.0.21-1.el7                             sl                58 k
     libuser                                  x86_64      0.60-9.el7                               sl               366 k
     libutempter                              x86_64      1.1.6-4.el7                              sl                24 k
     libv4l                                   x86_64      0.9.5-4.el7                              sl               194 k
     libverto-devel                           x86_64      0.2.5-4.el7                              sl                11 k
     libvisual                                x86_64      0.4.0-16.el7                             sl               137 k
     libvorbis                                x86_64      1:1.3.3-8.el7.1                          sl               187 k
     libwayland-client                        x86_64      1.15.0-1.el7                             sl                31 k
     libwayland-cursor                        x86_64      1.15.0-1.el7                             sl                19 k
     libwayland-egl                           x86_64      1.15.0-1.el7                             sl                12 k
     libwayland-server                        x86_64      1.15.0-1.el7                             sl                37 k
     libwebp                                  x86_64      0.3.0-7.el7                              sl               169 k
     libwmf-lite                              x86_64      0.2.8.4-41.el7_1                         sl                65 k
     libxcb                                   x86_64      1.13-1.el7                               sl               197 k
     libxkbcommon                             x86_64      0.7.1-1.el7                              sl               107 k
     libxshmfence                             x86_64      1.2-1.el7                                sl               6.2 k
     lz4                                      x86_64      1.7.5-2.el7                              sl                94 k
     lzo                                      x86_64      2.06-8.el7                               sl                58 k
     m17n-db                                  noarch      1.6.4-4.el7                              sl               214 k
     m17n-lib                                 x86_64      1.6.4-14.el7                             sl               184 k
     m4                                       x86_64      1.4.16-10.el7                            sl               254 k
     mailx                                    x86_64      12.5-19.el7                              sl               235 k
     man-db                                   x86_64      2.6.3-11.el7                             sl               792 k
     mesa-libEGL                              x86_64      18.0.5-4.el7_6                           sl-fastbugs       96 k
     mesa-libGL                               x86_64      18.0.5-4.el7_6                           sl-fastbugs      153 k
     mesa-libgbm                              x86_64      18.0.5-4.el7_6                           sl-fastbugs       36 k
     mesa-libglapi                            x86_64      18.0.5-4.el7_6                           sl-fastbugs       42 k
     mozjs17                                  x86_64      17.0.0-20.el7                            sl               1.3 M
     nettle                                   x86_64      2.7.1-8.el7                              sl               326 k
     oniguruma                                x86_64      5.9.5-3.el7                              epel             129 k
     openpgm                                  x86_64      5.2.122-2.el7                            epel             171 k
     openssh                                  x86_64      7.4p1-16.el7                             sl               451 k
     openssh-clients                          x86_64      7.4p1-16.el7                             sl               599 k
     orc                                      x86_64      0.4.26-1.el7                             sl               165 k
     pam                                      x86_64      1.1.8-22.el7                             sl               674 k
     pango                                    x86_64      1.42.4-2.el7_6                           sl-fastbugs      263 k
     passwd                                   x86_64      0.79-4.el7                               sl               104 k
     patch                                    x86_64      2.7.1-10.el7_5                           sl               105 k
     pciutils                                 x86_64      3.5.1-3.el7                              sl                89 k
     pciutils-libs                            x86_64      3.5.1-3.el7                              sl                44 k
     pcre-devel                               x86_64      8.32-17.el7                              sl               479 k
     perl                                     x86_64      4:5.16.3-294.el7_6                       sl-security      7.3 M
     perl-Carp                                noarch      1.26-244.el7                             sl                18 k
     perl-Encode                              x86_64      2.51-7.el7                               sl               1.5 M
     perl-Error                               noarch      1:0.17020-2.el7                          sl                31 k
     perl-Exporter                            noarch      5.68-3.el7                               sl                28 k
     perl-File-Path                           noarch      2.09-2.el7                               sl                26 k
     perl-File-Temp                           noarch      0.23.01-3.el7                            sl                55 k
     perl-Filter                              x86_64      1.49-3.el7                               sl                76 k
     perl-Getopt-Long                         noarch      2.40-3.el7                               sl                53 k
     perl-Git                                 noarch      1.8.3.1-20.el7                           sl-security       54 k
     perl-HTTP-Tiny                           noarch      0.033-3.el7                              sl                38 k
     perl-PathTools                           x86_64      3.40-5.el7                               sl                82 k
     perl-Pod-Escapes                         noarch      1:1.04-294.el7_6                         sl-security       50 k
     perl-Pod-Perldoc                         noarch      3.20-4.el7                               sl                86 k
     perl-Pod-Simple                          noarch      1:3.28-4.el7                             sl               215 k
     perl-Pod-Usage                           noarch      1.63-3.el7                               sl                26 k
     perl-Scalar-List-Utils                   x86_64      1.27-248.el7                             sl                35 k
     perl-Socket                              x86_64      2.010-4.el7                              sl                48 k
     perl-Storable                            x86_64      2.45-3.el7                               sl                76 k
     perl-TermReadKey                         x86_64      2.30-20.el7                              sl                30 k
     perl-Text-ParseWords                     noarch      3.29-4.el7                               sl                13 k
     perl-Time-HiRes                          x86_64      4:1.9725-3.el7                           sl                44 k
     perl-Time-Local                          noarch      1.2300-2.el7                             sl                23 k
     perl-constant                            noarch      1.27-2.el7                               sl                18 k
     perl-libs                                x86_64      4:5.16.3-294.el7_6                       sl-security      649 k
     perl-macros                              x86_64      4:5.16.3-294.el7_6                       sl-security       43 k
     perl-parent                              noarch      1:0.225-244.el7                          sl                11 k
     perl-podlators                           noarch      2.5.1-3.el7                              sl               111 k
     perl-threads                             x86_64      1.87-4.el7                               sl                48 k
     perl-threads-shared                      x86_64      1.43-6.el7                               sl                38 k
     pexpect                                  noarch      2.3-11.el7                               sl               141 k
     phonon                                   x86_64      4.6.0-10.el7                             sl               204 k
     phonon-backend-gstreamer                 x86_64      2:4.6.3-3.el7                            sl               139 k
     pixman                                   x86_64      0.34.0-1.el7                             sl               247 k
     polkit                                   x86_64      0.112-18.el7_6.1                         sl-security      159 k
     polkit-pkla-compat                       x86_64      0.1-4.el7                                sl                38 k
     poppler-data                             noarch      0.4.6-3.el7                              sl               2.1 M
     procps-ng                                x86_64      3.3.10-23.el7                            sl               279 k
     psmisc                                   x86_64      22.20-15.el7                             sl               140 k
     pulseaudio-libs                          x86_64      10.0-5.el7                               sl               594 k
     pulseaudio-libs-glib2                    x86_64      10.0-5.el7                               sl                26 k
     pycairo                                  x86_64      1.8.10-8.el7                             sl               156 k
     pygobject2                               x86_64      2.28.6-11.el7                            sl               225 k
     pygtk2                                   x86_64      2.24.0-9.el7                             sl               914 k
     pyparsing                                noarch      1.5.6-9.el7                              sl                93 k
     python-backports                         x86_64      1.0-8.el7                                sl               4.9 k
     python-backports-ssl_match_hostname      noarch      3.5.0.1-1.el7                            sl                11 k
     python-dateutil                          noarch      1.5-7.el7                                sl                84 k
     python-decorator                         noarch      3.4.0-3.el7                              sl                26 k
     python-ipaddress                         noarch      1.0.16-2.el7                             sl                33 k
     python-ipython-console                   noarch      3.2.1-1.el7                              epel             1.6 M
     python-ipython-gui                       noarch      3.2.1-1.el7                              epel             177 k
     python-mistune                           x86_64      0.8.3-1.el7                              epel             137 k
     python-nose                              noarch      1.3.7-1.el7                              sl               275 k
     python-path                              noarch      5.2-1.el7                                epel              47 k
     python-pillow                            x86_64      2.0.0-19.gitd1c6db8.el7                  sl               437 k
     python-pygments                          noarch      1.4-10.el7                               sl               598 k
     python-repoze-lru                        noarch      0.4-3.el7                                epel              13 k
     python-setuptools                        noarch      0.9.8-7.el7                              sl               396 k
     python-simplegeneric                     noarch      0.8-7.el7                                epel              12 k
     python2-jsonschema                       noarch      2.5.1-4.el7                              epel              75 k
     python2-zmq                              x86_64      14.7.0-8.el7                             epel             505 k
     pytz                                     noarch      2016.10-2.el7                            sl                45 k
     qrencode-libs                            x86_64      3.4.1-3.el7                              sl                49 k
     qt                                       x86_64      1:4.8.7-3.el7_6                          sl-fastbugs      4.1 M
     qt-settings                              noarch      19-23.8.el7                              sl                16 k
     qt-x11                                   x86_64      1:4.8.7-3.el7_6                          sl-fastbugs       11 M
     redhat-lsb-submod-security               x86_64      4.1-27.el7                               sl                14 k
     rest                                     x86_64      0.8.1-2.el7                              sl                60 k
     rsync                                    x86_64      3.1.2-6.el7_6.1                          sl-fastbugs      385 k
     shadow-utils                             x86_64      2:4.1.5.1-25.el7_6.1                     sl-fastbugs      1.1 M
     sip                                      x86_64      4.14.6-4.el7                             sl               121 k
     spax                                     x86_64      1.5.2-13.el7                             sl               259 k
     speex                                    x86_64      1.2-0.19.rc1.el7                         sl                97 k
     ssmtp                                    x86_64      2.64-14.el7                              epel              50 k
     stix-fonts                               noarch      1.1.0-5.el7                              sl               1.3 M
     systemd                                  x86_64      219-62.el7_6.7                           sl-fastbugs      4.2 M
     systemd-libs                             x86_64      219-62.el7_6.7                           sl-fastbugs      389 k
     sysvinit-tools                           x86_64      2.88-14.dsf.el7                          sl                62 k
     t1lib                                    x86_64      5.1.2-14.el7                             sl               165 k
     taglib                                   x86_64      1.8-7.20130218git.el7                    sl               309 k
     tcp_wrappers-libs                        x86_64      7.6-77.el7                               sl                65 k
     texlive-base                             noarch      2:2012-43.20130427_r30134.el7            sl               306 k
     texlive-dvipng                           noarch      2:svn26689.1.14-43.el7                   sl                43 k
     texlive-dvipng-bin                       x86_64      2:svn26509.0-43.20130427_r30134.el7      sl                61 k
     texlive-kpathsea                         noarch      2:svn28792.0-43.el7                      sl               137 k
     texlive-kpathsea-bin                     x86_64      2:svn27347.0-43.20130427_r30134.el7      sl                39 k
     texlive-kpathsea-lib                     x86_64      2:2012-43.20130427_r30134.el7            sl                76 k
     trousers                                 x86_64      0.3.14-2.el7                             sl               288 k
     urw-fonts                                noarch      2.4-16.el7                               sl               3.0 M
     ustr                                     x86_64      1.0.4-16.el7                             sl                91 k
     util-linux                               x86_64      2.23.2-59.el7_6.1                        sl-fastbugs      1.8 M
     vim-common                               x86_64      2:7.4.160-6.el7_6                        sl-security      5.3 M
     vim-filesystem                           x86_64      2:7.4.160-6.el7_6                        sl-security      9.5 k
     wavpack                                  x86_64      4.60.1-9.el7                             sl               130 k
     xkeyboard-config                         noarch      2.24-1.el7                               sl               711 k
     xml-common                               noarch      0.6.3-39.el7                             sl                25 k
     xorg-x11-font-utils                      x86_64      1:7.5-21.el7                             sl               100 k
     xz                                       x86_64      5.2.2-1.el7                              sl               228 k
     zeromq                                   x86_64      4.1.4-6.el7                              epel             556 k
    Updating for dependencies:
     krb5-libs                                x86_64      1.15.1-37.el7_6                          sl-fastbugs      752 k
     libblkid                                 x86_64      2.23.2-59.el7_6.1                        sl-fastbugs      175 k
     libmount                                 x86_64      2.23.2-59.el7_6.1                        sl-fastbugs      177 k
     openssl-libs                             x86_64      1:1.0.2k-16.el7_6.1                      sl-security      1.1 M
     python-libs                              x86_64      2.7.5-80.el7_6                           sl-security      4.7 M

    Transaction Summary
    ======================================================================================================================
    Install  27 Packages (+303 Dependent packages)
    Upgrade   2 Packages (+  5 Dependent packages)

    Total download size: 218 M
    Downloading packages:
    Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
    (1/337): OpenEXR-libs-1.7.1-7.el7.x86_64.rpm                                                   | 216 kB  00:00:00     
    (2/337): GConf2-3.2.6-8.el7.x86_64.rpm                                                         | 1.0 MB  00:00:00     
    (3/337): acl-2.2.51-14.el7.x86_64.rpm                                                          |  78 kB  00:00:00     
    (4/337): SDL-1.2.15-14.el7.x86_64.rpm                                                          | 203 kB  00:00:00     
    (5/337): agg-2.5-18.el7.x86_64.rpm                                                             | 144 kB  00:00:00     
    (6/337): adwaita-cursor-theme-3.28.0-1.el7.noarch.rpm                                          | 502 kB  00:00:00     
    (7/337): at-3.1.13-24.el7.x86_64.rpm                                                           |  49 kB  00:00:00     
    (8/337): alsa-lib-1.1.6-2.el7.x86_64.rpm                                                       | 399 kB  00:00:00     
    (9/337): at-spi2-atk-2.26.2-1.el7.x86_64.rpm                                                   |  76 kB  00:00:00     
    (10/337): at-spi2-core-2.28.0-1.el7.x86_64.rpm                                                 | 150 kB  00:00:00     
    (11/337): atk-2.28.1-1.el7.x86_64.rpm                                                          | 234 kB  00:00:00     
    (12/337): avahi-libs-0.6.31-19.el7.x86_64.rpm                                                  |  59 kB  00:00:00     
    (13/337): ImageMagick-6.7.8.9-16.el7_6.x86_64.rpm                                              | 2.0 MB  00:00:00     
    (14/337): bc-1.06.95-13.el7.x86_64.rpm                                                         | 114 kB  00:00:00     
    (15/337): blas-3.4.2-8.el7.x86_64.rpm                                                          | 398 kB  00:00:00     
    (16/337): bzip2-1.0.6-13.el7.x86_64.rpm                                                        |  51 kB  00:00:00     
    (17/337): bison-3.0.4-2.el7.x86_64.rpm                                                         | 631 kB  00:00:00     
    (18/337): cairo-gobject-1.15.12-3.el7.x86_64.rpm                                               |  24 kB  00:00:00     
    (19/337): cairo-1.15.12-3.el7.x86_64.rpm                                                       | 691 kB  00:00:00     
    (20/337): PyQt4-4.10.1-13.el7.x86_64.rpm                                                       | 2.9 MB  00:00:00     
    (21/337): cdparanoia-libs-10.2-17.el7.x86_64.rpm                                               |  55 kB  00:00:00     
    (22/337): colord-libs-1.3.4-1.el7.x86_64.rpm                                                   | 185 kB  00:00:00     
    (23/337): cracklib-2.9.0-11.el7.x86_64.rpm                                                     |  79 kB  00:00:00     
    (24/337): atlas-3.10.1-12.el7.x86_64.rpm                                                       | 4.3 MB  00:00:00     
    (25/337): cronie-1.4.11-20.el7_6.x86_64.rpm                                                    |  88 kB  00:00:00     
    (26/337): cronie-anacron-1.4.11-20.el7_6.x86_64.rpm                                            |  34 kB  00:00:00     
    (27/337): crontabs-1.11-6.20121102git.el7.noarch.rpm                                           |  12 kB  00:00:00     
    (28/337): cracklib-dicts-2.9.0-11.el7.x86_64.rpm                                               | 3.6 MB  00:00:00     
    (29/337): cryptsetup-libs-2.0.3-3.el7.x86_64.rpm                                               | 314 kB  00:00:00     
    (30/337): adwaita-icon-theme-3.28.0-1.el7.noarch.rpm                                           |  11 MB  00:00:00     
    (31/337): cups-client-1.6.3-35.el7.x86_64.rpm                                                  | 148 kB  00:00:00     
    (32/337): dbus-glib-0.100-7.el7.x86_64.rpm                                                     | 101 kB  00:00:00     
    (33/337): cups-libs-1.6.3-35.el7.x86_64.rpm                                                    | 343 kB  00:00:00     
    (34/337): cmake-2.8.12.2-2.el7.x86_64.rpm                                                      | 7.0 MB  00:00:00     
    (35/337): dbus-1.10.24-13.el7_6.x86_64.rpm                                                     | 234 kB  00:00:00     
    (36/337): dbus-python-1.1.1-9.el7.x86_64.rpm                                                   | 205 kB  00:00:00     
    warning: /var/cache/yum/x86_64/7/epel/packages/ccache-3.3.4-1.el7.x86_64.rpm: Header V3 RSA/SHA256 Signature, key ID 352c64e5: NOKEY
    Public key for ccache-3.3.4-1.el7.x86_64.rpm is not installed
    (37/337): ccache-3.3.4-1.el7.x86_64.rpm                                                        | 211 kB  00:00:00     
    (38/337): dconf-0.28.0-4.el7.x86_64.rpm                                                        | 101 kB  00:00:00     
    (39/337): dbus-libs-1.10.24-13.el7_6.x86_64.rpm                                                | 161 kB  00:00:00     
    (40/337): dejavu-sans-mono-fonts-2.33-6.el7.noarch.rpm                                         | 432 kB  00:00:00     
    (41/337): desktop-file-utils-0.23-1.el7.x86_64.rpm                                             |  66 kB  00:00:00     
    (42/337): dejavu-sans-fonts-2.33-6.el7.noarch.rpm                                              | 1.4 MB  00:00:00     
    (43/337): device-mapper-libs-1.02.149-10.el7_6.8.x86_64.rpm                                    | 312 kB  00:00:00     
    (44/337): dracut-033-554.el7.x86_64.rpm                                                        | 311 kB  00:00:00     
    (45/337): ed-1.9-4.el7.x86_64.rpm                                                              |  71 kB  00:00:00     
    (46/337): elfutils-default-yama-scope-0.172-2.el7.noarch.rpm                                   |  31 kB  00:00:00     
    (47/337): elfutils-libs-0.172-2.el7.x86_64.rpm                                                 | 271 kB  00:00:00     
    (48/337): dejavu-fonts-common-2.33-6.el7.noarch.rpm                                            |  63 kB  00:00:00     
    (49/337): device-mapper-1.02.149-10.el7_6.8.x86_64.rpm                                         | 287 kB  00:00:00     
    (50/337): emacs-filesystem-24.3-22.el7.noarch.rpm                                              |  57 kB  00:00:00     
    (51/337): emacs-24.3-22.el7.x86_64.rpm                                                         | 2.7 MB  00:00:00     
    (52/337): file-5.11-35.el7.x86_64.rpm                                                          |  55 kB  00:00:00     
    (53/337): fipscheck-lib-1.4.1-6.el7.x86_64.rpm                                                 | 9.8 kB  00:00:00     
    (54/337): fontconfig-2.13.0-4.3.el7.x86_64.rpm                                                 | 242 kB  00:00:00     
    (55/337): flac-libs-1.3.0-5.el7_1.x86_64.rpm                                                   | 168 kB  00:00:00     
    (56/337): fipscheck-1.4.1-6.el7.x86_64.rpm                                                     |  20 kB  00:00:00     
    (57/337): fontpackages-filesystem-1.44-8.el7.noarch.rpm                                        | 9.0 kB  00:00:00     
    (58/337): fribidi-1.0.2-1.el7.x86_64.rpm                                                       |  72 kB  00:00:00     
    (59/337): gdk-pixbuf2-2.36.12-3.el7.x86_64.rpm                                                 | 512 kB  00:00:00     
    (60/337): gd-2.0.35-26.el7.x86_64.rpm                                                          | 145 kB  00:00:00     
    (61/337): gettext-0.19.8.1-2.el7.x86_64.rpm                                                    | 1.0 MB  00:00:00     
    (62/337): freetype-2.8-12.el7_6.1.x86_64.rpm                                                   | 359 kB  00:00:00     
    (63/337): gettext-libs-0.19.8.1-2.el7.x86_64.rpm                                               | 501 kB  00:00:00     
    (64/337): ghostscript-fonts-5.50-32.el7.noarch.rpm                                             | 323 kB  00:00:00     
    (65/337): giflib-4.1.6-9.el7.x86_64.rpm                                                        |  39 kB  00:00:00     
    (66/337): glib-networking-2.56.1-1.el7.x86_64.rpm                                              | 135 kB  00:00:00     
    (67/337): gnutls-3.3.29-9.el7_6.x86_64.rpm                                                     | 633 kB  00:00:00     
    (68/337): gpm-libs-1.20.7-5.el7.x86_64.rpm                                                     |  31 kB  00:00:00     
    (69/337): ghostscript-9.07-31.el7_6.11.x86_64.rpm                                              | 4.3 MB  00:00:00     
    (70/337): graphite2-1.3.10-1.el7_3.x86_64.rpm                                                  | 114 kB  00:00:00     
    (71/337): groff-base-1.22.2-8.el7.x86_64.rpm                                                   | 941 kB  00:00:00     
    (72/337): graphviz-2.30.1-21.el7.x86_64.rpm                                                    | 1.2 MB  00:00:00     
    (73/337): git-1.8.3.1-20.el7.x86_64.rpm                                                        | 3.7 MB  00:00:00     
    (74/337): gsettings-desktop-schemas-3.28.0-2.el7.x86_64.rpm                                    | 533 kB  00:00:00     
    (75/337): gsm-1.0.13-11.el7.x86_64.rpm                                                         |  29 kB  00:00:00     
    (76/337): emacs-common-24.3-22.el7.x86_64.rpm                                                  |  17 MB  00:00:00     
    (77/337): gstreamer-0.10.36-7.el7.x86_64.rpm                                                   | 957 kB  00:00:00     
    (78/337): gstreamer-plugins-base-0.10.36-10.el7.x86_64.rpm                                     | 1.2 MB  00:00:00     
    (79/337): gtk-update-icon-cache-3.22.30-3.el7.x86_64.rpm                                       |  26 kB  00:00:00     
    (80/337): gstreamer-plugins-good-0.10.31-13.el7.x86_64.rpm                                     | 1.5 MB  00:00:00     
    (81/337): gzip-1.5-10.el7.x86_64.rpm                                                           | 125 kB  00:00:00     
    (82/337): gstreamer-tools-0.10.36-7.el7.x86_64.rpm                                             |  26 kB  00:00:00     
    (83/337): hardlink-1.0-19.el7.x86_64.rpm                                                       |  13 kB  00:00:00     
    (84/337): hicolor-icon-theme-0.12-7.el7.noarch.rpm                                             |  42 kB  00:00:00     
    (85/337): hostname-3.13-3.el7.x86_64.rpm                                                       |  16 kB  00:00:00     
    (86/337): harfbuzz-1.7.5-2.el7.x86_64.rpm                                                      | 251 kB  00:00:00     
    (87/337): gtk2-2.24.31-1.el7.x86_64.rpm                                                        | 3.4 MB  00:00:00     
    (88/337): gtk3-3.22.30-3.el7.x86_64.rpm                                                        | 3.8 MB  00:00:00     
    (89/337): distcc-3.2rc1-22.el7.x86_64.rpm                                                      | 514 kB  00:00:00     
    (90/337): jasper-libs-1.900.1-33.el7.x86_64.rpm                                                | 143 kB  00:00:00     
    (91/337): hwdata-0.252-9.1.el7.x86_64.rpm                                                      | 1.8 MB  00:00:00     
    (92/337): ilmbase-1.0.3-7.el7.x86_64.rpm                                                       |  99 kB  00:00:00     
    (93/337): json-c-0.11-4.el7_0.x86_64.rpm                                                       |  30 kB  00:00:00     
    (94/337): iso-codes-3.46-2.el7.noarch.rpm                                                      | 2.7 MB  00:00:00     
    (95/337): kde-filesystem-4-47.el7.x86_64.rpm                                                   |  47 kB  00:00:00     
    (96/337): json-glib-1.4.2-2.el7.x86_64.rpm                                                     | 125 kB  00:00:00     
    (97/337): jbigkit-libs-2.0-11.el7.x86_64.rpm                                                   |  46 kB  00:00:00     
    (98/337): keyutils-libs-devel-1.5.8-3.el7.x86_64.rpm                                           |  36 kB  00:00:00     
    (99/337): kmod-20-23.el7.x86_64.rpm                                                            | 116 kB  00:00:00     
    (100/337): kmod-libs-20-23.el7.x86_64.rpm                                                      |  48 kB  00:00:00     
    (101/337): krb5-libs-1.15.1-37.el7_6.x86_64.rpm                                                | 752 kB  00:00:00     
    (102/337): kpartx-0.4.9-123.el7.x86_64.rpm                                                     |  76 kB  00:00:00     
    (103/337): jq-1.5-1.el7.x86_64.rpm                                                             | 153 kB  00:00:00     
    (104/337): lcms2-2.6-3.el7.x86_64.rpm                                                          | 150 kB  00:00:00     
    (105/337): libICE-1.0.9-9.el7.x86_64.rpm                                                       |  65 kB  00:00:00     
    (106/337): lapack-3.4.2-8.el7.x86_64.rpm                                                       | 5.4 MB  00:00:00     
    (107/337): libSM-1.2.2-2.el7.x86_64.rpm                                                        |  38 kB  00:00:00     
    (108/337): krb5-devel-1.15.1-37.el7_6.x86_64.rpm                                               | 258 kB  00:00:00     
    (109/337): lbzip2-2.5-1.el7.x86_64.rpm                                                         |  90 kB  00:00:00     
    (110/337): libX11-1.6.5-2.el7.x86_64.rpm                                                       | 568 kB  00:00:00     
    (111/337): libX11-common-1.6.5-2.el7.noarch.rpm                                                | 150 kB  00:00:00     
    (112/337): libXau-1.0.8-2.1.el7.x86_64.rpm                                                     |  28 kB  00:00:00     
    (113/337): libXcomposite-0.4.4-4.1.el7.x86_64.rpm                                              |  21 kB  00:00:00     
    (114/337): libXcursor-1.1.15-1.el7.x86_64.rpm                                                  |  29 kB  00:00:00     
    (115/337): libXext-1.3.3-3.el7.x86_64.rpm                                                      |  38 kB  00:00:00     
    (116/337): libXfixes-5.0.3-1.el7.x86_64.rpm                                                    |  17 kB  00:00:00     
    (117/337): libXft-2.3.2-2.el7.x86_64.rpm                                                       |  57 kB  00:00:00     
    (118/337): libXdamage-1.1.4-4.1.el7.x86_64.rpm                                                 |  20 kB  00:00:00     
    (119/337): libXi-1.7.9-1.el7.x86_64.rpm                                                        |  39 kB  00:00:00     
    (120/337): libXinerama-1.1.3-2.1.el7.x86_64.rpm                                                |  13 kB  00:00:00     
    (121/337): less-458-9.el7.x86_64.rpm                                                           | 119 kB  00:00:00     
    (122/337): libXmu-1.1.2-2.el7.x86_64.rpm                                                       |  70 kB  00:00:00     
    (123/337): libXrandr-1.5.1-2.el7.x86_64.rpm                                                    |  26 kB  00:00:00     
    (124/337): libXtst-1.2.3-1.el7.x86_64.rpm                                                      |  19 kB  00:00:00     
    (125/337): libXaw-1.0.13-4.el7.x86_64.rpm                                                      | 191 kB  00:00:00     
    (126/337): libXv-1.0.11-1.el7.x86_64.rpm                                                       |  18 kB  00:00:00     
    (127/337): libXt-1.1.5-3.el7.x86_64.rpm                                                        | 172 kB  00:00:00     
    (128/337): libXrender-0.9.10-1.el7.x86_64.rpm                                                  |  25 kB  00:00:00     
    (129/337): libXpm-3.5.12-1.el7.x86_64.rpm                                                      |  55 kB  00:00:00     
    (130/337): libXxf86vm-1.1.4-1.el7.x86_64.rpm                                                   |  17 kB  00:00:00     
    (131/337): libasyncns-0.8-7.el7.x86_64.rpm                                                     |  25 kB  00:00:00     
    (132/337): libarchive-3.1.2-10.el7_2.x86_64.rpm                                                | 318 kB  00:00:00     
    (133/337): libcroco-0.6.12-4.el7.x86_64.rpm                                                    |  99 kB  00:00:00     
    (134/337): libdv-1.0.0-17.el7.x86_64.rpm                                                       |  77 kB  00:00:00     
    (135/337): libdrm-2.4.91-3.el7.x86_64.rpm                                                      | 145 kB  00:00:00     
    (136/337): libcom_err-devel-1.42.9-13.el7.x86_64.rpm                                           |  30 kB  00:00:00     
    (137/337): libedit-3.0-12.20121213cvs.el7.x86_64.rpm                                           |  92 kB  00:00:00     
    (138/337): libepoxy-1.5.2-1.el7.x86_64.rpm                                                     | 199 kB  00:00:00     
    (139/337): libavc1394-0.5.3-14.el7.x86_64.rpm                                                  |  50 kB  00:00:00     
    (140/337): libfontenc-1.1.3-3.el7.x86_64.rpm                                                   |  30 kB  00:00:00     
    (141/337): libblkid-2.23.2-59.el7_6.1.x86_64.rpm                                               | 175 kB  00:00:00     
    (142/337): libglvnd-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                        |  86 kB  00:00:00     
    (143/337): libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                    |  42 kB  00:00:00     
    (144/337): libgusb-0.2.9-1.el7.x86_64.rpm                                                      |  39 kB  00:00:00     
    (145/337): libiec61883-1.2.0-10.el7.x86_64.rpm                                                 |  36 kB  00:00:00     
    (146/337): libjpeg-turbo-1.2.90-6.el7.x86_64.rpm                                               | 127 kB  00:00:00     
    (147/337): liblockfile-1.08-17.el7.x86_64.rpm                                                  |  20 kB  00:00:00     
    (148/337): libmng-1.0.10-14.el7.x86_64.rpm                                                     | 170 kB  00:00:00     
    (149/337): libmodman-2.0.1-8.el7.x86_64.rpm                                                    |  27 kB  00:00:00     
    (150/337): libogg-1.3.0-7.el7.x86_64.rpm                                                       |  23 kB  00:00:00     
    (151/337): libotf-0.9.13-4.el7.x86_64.rpm                                                      |  91 kB  00:00:00     
    (152/337): libpciaccess-0.14-1.el7.x86_64.rpm                                                  |  25 kB  00:00:00     
    (153/337): libkadm5-1.15.1-37.el7_6.x86_64.rpm                                                 | 175 kB  00:00:00     
    (154/337): libgfortran-4.8.5-36.el7_6.2.x86_64.rpm                                             | 284 kB  00:00:00     
    (155/337): libpipeline-1.2.3-3.el7.x86_64.rpm                                                  |  52 kB  00:00:00     
    (156/337): libmount-2.23.2-59.el7_6.1.x86_64.rpm                                               | 177 kB  00:00:00     
    (157/337): libglvnd-glx-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                    | 118 kB  00:00:00     
    (158/337): libproxy-0.4.11-11.el7.x86_64.rpm                                                   |  61 kB  00:00:00     
    (159/337): libpwquality-1.2.3-5.el7.x86_64.rpm                                                 |  79 kB  00:00:00     
    (160/337): libraw1394-2.1.0-2.el7.x86_64.rpm                                                   |  63 kB  00:00:00     
    (161/337): libselinux-devel-2.5-14.1.el7.x86_64.rpm                                            | 183 kB  00:00:00     
    (162/337): librsvg2-2.40.20-1.el7.x86_64.rpm                                                   | 126 kB  00:00:00     
    (163/337): libsepol-devel-2.5-10.el7.x86_64.rpm                                                |  74 kB  00:00:00     
    (164/337): libsemanage-2.5-14.el7.x86_64.rpm                                                   | 145 kB  00:00:00     
    (165/337): libshout-2.2.2-11.el7.x86_64.rpm                                                    |  42 kB  00:00:00     
    (166/337): libpng-1.5.13-7.el7_2.x86_64.rpm                                                    | 212 kB  00:00:00     
    (167/337): libquadmath-4.8.5-36.el7_6.2.x86_64.rpm                                             | 185 kB  00:00:00     
    (168/337): libsoup-2.62.2-2.el7.x86_64.rpm                                                     | 384 kB  00:00:00     
    (169/337): libsndfile-1.0.25-10.el7.x86_64.rpm                                                 | 148 kB  00:00:00     
    (170/337): libtheora-1.1.1-8.el7.x86_64.rpm                                                    | 135 kB  00:00:00     
    (171/337): libsmartcols-2.23.2-59.el7_6.1.x86_64.rpm                                           | 137 kB  00:00:00     
    (172/337): libtiff-4.0.3-27.el7_3.x86_64.rpm                                                   | 169 kB  00:00:00     
    (173/337): libtool-ltdl-2.4.2-22.el7_3.x86_64.rpm                                              |  48 kB  00:00:00     
    (174/337): libunistring-0.9.3-9.el7.x86_64.rpm                                                 | 292 kB  00:00:00     
    (175/337): libusbx-1.0.21-1.el7.x86_64.rpm                                                     |  58 kB  00:00:00     
    (176/337): libuser-0.60-9.el7.x86_64.rpm                                                       | 366 kB  00:00:00     
    (177/337): libuuid-2.23.2-59.el7_6.1.x86_64.rpm                                                |  81 kB  00:00:00     
    (178/337): libutempter-1.1.6-4.el7.x86_64.rpm                                                  |  24 kB  00:00:00     
    (179/337): libsodium-1.0.18-1.el7.x86_64.rpm                                                   | 147 kB  00:00:00     
    (180/337): libvisual-0.4.0-16.el7.x86_64.rpm                                                   | 137 kB  00:00:00     
    (181/337): libuuid-devel-2.23.2-59.el7_6.1.x86_64.rpm                                          |  90 kB  00:00:00     
    (182/337): libv4l-0.9.5-4.el7.x86_64.rpm                                                       | 194 kB  00:00:00     
    (183/337): libthai-0.1.14-9.el7.x86_64.rpm                                                     | 186 kB  00:00:00     
    (184/337): libvorbis-1.3.3-8.el7.1.x86_64.rpm                                                  | 187 kB  00:00:00     
    (185/337): libwayland-cursor-1.15.0-1.el7.x86_64.rpm                                           |  19 kB  00:00:00     
    (186/337): libwayland-egl-1.15.0-1.el7.x86_64.rpm                                              |  12 kB  00:00:00     
    (187/337): libwayland-server-1.15.0-1.el7.x86_64.rpm                                           |  37 kB  00:00:00     
    (188/337): libverto-devel-0.2.5-4.el7.x86_64.rpm                                               |  11 kB  00:00:00     
    (189/337): libwebp-0.3.0-7.el7.x86_64.rpm                                                      | 169 kB  00:00:00     
    (190/337): libwmf-lite-0.2.8.4-41.el7_1.x86_64.rpm                                             |  65 kB  00:00:00     
    (191/337): libxcb-1.13-1.el7.x86_64.rpm                                                        | 197 kB  00:00:00     
    (192/337): libwayland-client-1.15.0-1.el7.x86_64.rpm                                           |  31 kB  00:00:00     
    (193/337): libxshmfence-1.2-1.el7.x86_64.rpm                                                   | 6.2 kB  00:00:00     
    (194/337): lz4-1.7.5-2.el7.x86_64.rpm                                                          |  94 kB  00:00:00     
    (195/337): lzo-2.06-8.el7.x86_64.rpm                                                           |  58 kB  00:00:00     
    (196/337): libxkbcommon-0.7.1-1.el7.x86_64.rpm                                                 | 107 kB  00:00:00     
    (197/337): m17n-lib-1.6.4-14.el7.x86_64.rpm                                                    | 184 kB  00:00:00     
    (198/337): m17n-db-1.6.4-4.el7.noarch.rpm                                                      | 214 kB  00:00:00     
    (199/337): mesa-libEGL-18.0.5-4.el7_6.x86_64.rpm                                               |  96 kB  00:00:00     
    (200/337): make-3.82-23.el7.x86_64.rpm                                                         | 420 kB  00:00:00     
    (201/337): mailx-12.5-19.el7.x86_64.rpm                                                        | 235 kB  00:00:00     
    (202/337): mesa-libGL-18.0.5-4.el7_6.x86_64.rpm                                                | 153 kB  00:00:00     
    (203/337): man-db-2.6.3-11.el7.x86_64.rpm                                                      | 792 kB  00:00:00     
    (204/337): mesa-libgbm-18.0.5-4.el7_6.x86_64.rpm                                               |  36 kB  00:00:00     
    (205/337): m4-1.4.16-10.el7.x86_64.rpm                                                         | 254 kB  00:00:00     
    (206/337): mozjs17-17.0.0-20.el7.x86_64.rpm                                                    | 1.3 MB  00:00:00     
    (207/337): nettle-2.7.1-8.el7.x86_64.rpm                                                       | 326 kB  00:00:00     
    (208/337): mesa-libglapi-18.0.5-4.el7_6.x86_64.rpm                                             |  42 kB  00:00:00     
    (209/337): oniguruma-5.9.5-3.el7.x86_64.rpm                                                    | 129 kB  00:00:00     
    (210/337): openssh-7.4p1-16.el7.x86_64.rpm                                                     | 451 kB  00:00:00     
    (211/337): numpy-1.7.1-13.el7.x86_64.rpm                                                       | 2.3 MB  00:00:00     
    (212/337): openssh-clients-7.4p1-16.el7.x86_64.rpm                                             | 599 kB  00:00:00     
    (213/337): orc-0.4.26-1.el7.x86_64.rpm                                                         | 165 kB  00:00:00     
    (214/337): pango-1.42.4-2.el7_6.x86_64.rpm                                                     | 263 kB  00:00:00     
    (215/337): openpgm-5.2.122-2.el7.x86_64.rpm                                                    | 171 kB  00:00:00     
    (216/337): pam-1.1.8-22.el7.x86_64.rpm                                                         | 674 kB  00:00:00     
    (217/337): openssl-libs-1.0.2k-16.el7_6.1.x86_64.rpm                                           | 1.1 MB  00:00:00     
    (218/337): passwd-0.79-4.el7.x86_64.rpm                                                        | 104 kB  00:00:00     
    (219/337): openssl-devel-1.0.2k-16.el7_6.1.x86_64.rpm                                          | 1.4 MB  00:00:00     
    (220/337): pciutils-3.5.1-3.el7.x86_64.rpm                                                     |  89 kB  00:00:00     
    (221/337): perl-Carp-1.26-244.el7.noarch.rpm                                                   |  18 kB  00:00:00     
    (222/337): pcre-devel-8.32-17.el7.x86_64.rpm                                                   | 479 kB  00:00:00     
    (223/337): pciutils-libs-3.5.1-3.el7.x86_64.rpm                                                |  44 kB  00:00:00     
    (224/337): perl-Error-0.17020-2.el7.noarch.rpm                                                 |  31 kB  00:00:00     
    (225/337): perl-Encode-2.51-7.el7.x86_64.rpm                                                   | 1.5 MB  00:00:00     
    (226/337): perl-Exporter-5.68-3.el7.noarch.rpm                                                 |  28 kB  00:00:00     
    (227/337): perl-File-Temp-0.23.01-3.el7.noarch.rpm                                             |  55 kB  00:00:00     
    (228/337): perl-File-Path-2.09-2.el7.noarch.rpm                                                |  26 kB  00:00:00     
    (229/337): patch-2.7.1-10.el7_5.x86_64.rpm                                                     | 105 kB  00:00:00     
    (230/337): perl-Getopt-Long-2.40-3.el7.noarch.rpm                                              |  53 kB  00:00:00     
    (231/337): perl-Filter-1.49-3.el7.x86_64.rpm                                                   |  76 kB  00:00:00     
    (232/337): perl-PathTools-3.40-5.el7.x86_64.rpm                                                |  82 kB  00:00:00     
    (233/337): perl-HTTP-Tiny-0.033-3.el7.noarch.rpm                                               |  38 kB  00:00:00     
    (234/337): perl-Pod-Simple-3.28-4.el7.noarch.rpm                                               | 215 kB  00:00:00     
    (235/337): perl-Pod-Usage-1.63-3.el7.noarch.rpm                                                |  26 kB  00:00:00     
    (236/337): perl-Scalar-List-Utils-1.27-248.el7.x86_64.rpm                                      |  35 kB  00:00:00     
    (237/337): perl-Socket-2.010-4.el7.x86_64.rpm                                                  |  48 kB  00:00:00     
    (238/337): perl-Pod-Perldoc-3.20-4.el7.noarch.rpm                                              |  86 kB  00:00:00     
    (239/337): perl-Storable-2.45-3.el7.x86_64.rpm                                                 |  76 kB  00:00:00     
    (240/337): perl-TermReadKey-2.30-20.el7.x86_64.rpm                                             |  30 kB  00:00:00     
    (241/337): perl-Git-1.8.3.1-20.el7.noarch.rpm                                                  |  54 kB  00:00:00     
    (242/337): perl-Text-ParseWords-3.29-4.el7.noarch.rpm                                          |  13 kB  00:00:00     
    (243/337): perl-5.16.3-294.el7_6.x86_64.rpm                                                    | 7.3 MB  00:00:00     
    (244/337): perl-Time-HiRes-1.9725-3.el7.x86_64.rpm                                             |  44 kB  00:00:00     
    (245/337): perl-Time-Local-1.2300-2.el7.noarch.rpm                                             |  23 kB  00:00:00     
    (246/337): perl-Pod-Escapes-1.04-294.el7_6.noarch.rpm                                          |  50 kB  00:00:00     
    (247/337): perl-macros-5.16.3-294.el7_6.x86_64.rpm                                             |  43 kB  00:00:00     
    (248/337): perl-libs-5.16.3-294.el7_6.x86_64.rpm                                               | 649 kB  00:00:00     
    (249/337): perl-podlators-2.5.1-3.el7.noarch.rpm                                               | 111 kB  00:00:00     
    (250/337): perl-threads-1.87-4.el7.x86_64.rpm                                                  |  48 kB  00:00:00     
    (251/337): perl-constant-1.27-2.el7.noarch.rpm                                                 |  18 kB  00:00:00     
    (252/337): perl-threads-shared-1.43-6.el7.x86_64.rpm                                           |  38 kB  00:00:00     
    (253/337): pexpect-2.3-11.el7.noarch.rpm                                                       | 141 kB  00:00:00     
    (254/337): pixman-0.34.0-1.el7.x86_64.rpm                                                      | 247 kB  00:00:00     
    (255/337): phonon-backend-gstreamer-4.6.3-3.el7.x86_64.rpm                                     | 139 kB  00:00:00     
    (256/337): pkgconfig-0.27.1-4.el7.x86_64.rpm                                                   |  53 kB  00:00:00     
    (257/337): phonon-4.6.0-10.el7.x86_64.rpm                                                      | 204 kB  00:00:00     
    (258/337): polkit-pkla-compat-0.1-4.el7.x86_64.rpm                                             |  38 kB  00:00:00     
    (259/337): polkit-0.112-18.el7_6.1.x86_64.rpm                                                  | 159 kB  00:00:00     
    (260/337): perl-parent-0.225-244.el7.noarch.rpm                                                |  11 kB  00:00:00     
    (261/337): procps-ng-3.3.10-23.el7.x86_64.rpm                                                  | 279 kB  00:00:00     
    (262/337): psmisc-22.20-15.el7.x86_64.rpm                                                      | 140 kB  00:00:00     
    (263/337): pycairo-1.8.10-8.el7.x86_64.rpm                                                     | 156 kB  00:00:00     
    (264/337): pygobject2-2.28.6-11.el7.x86_64.rpm                                                 | 225 kB  00:00:00     
    (265/337): pyparsing-1.5.6-9.el7.noarch.rpm                                                    |  93 kB  00:00:00     
    (266/337): pulseaudio-libs-10.0-5.el7.x86_64.rpm                                               | 594 kB  00:00:00     
    (267/337): pulseaudio-libs-glib2-10.0-5.el7.x86_64.rpm                                         |  26 kB  00:00:00     
    (268/337): python-backports-1.0-8.el7.x86_64.rpm                                               | 4.9 kB  00:00:00     
    (269/337): python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch.rpm                        |  11 kB  00:00:00     
    (270/337): python-decorator-3.4.0-3.el7.noarch.rpm                                             |  26 kB  00:00:00     
    (271/337): python-2.7.5-80.el7_6.x86_64.rpm                                                    |  92 kB  00:00:00     
    (272/337): python-dateutil-1.5-7.el7.noarch.rpm                                                |  84 kB  00:00:00     
    (273/337): pygtk2-2.24.0-9.el7.x86_64.rpm                                                      | 914 kB  00:00:00     
    (274/337): python-ipaddress-1.0.16-2.el7.noarch.rpm                                            |  33 kB  00:00:00     
    (275/337): poppler-data-0.4.6-3.el7.noarch.rpm                                                 | 2.1 MB  00:00:00     
    (276/337): python-ipython-3.2.1-1.el7.noarch.rpm                                               |  13 kB  00:00:00     
    (277/337): python-devel-2.7.5-80.el7_6.x86_64.rpm                                              | 380 kB  00:00:00     
    (278/337): python-ipython-console-3.2.1-1.el7.noarch.rpm                                       | 1.6 MB  00:00:00     
    (279/337): python-ipython-gui-3.2.1-1.el7.noarch.rpm                                           | 177 kB  00:00:00     
    (280/337): python-mistune-0.8.3-1.el7.x86_64.rpm                                               | 137 kB  00:00:00     
    (281/337): python-path-5.2-1.el7.noarch.rpm                                                    |  47 kB  00:00:00     
    (282/337): python-libs-2.7.5-80.el7_6.x86_64.rpm                                               | 4.7 MB  00:00:00     
    (283/337): python-nose-1.3.7-1.el7.noarch.rpm                                                  | 275 kB  00:00:00     
    (284/337): python-repoze-lru-0.4-3.el7.noarch.rpm                                              |  13 kB  00:00:00     
    (285/337): python-simplegeneric-0.8-7.el7.noarch.rpm                                           |  12 kB  00:00:00     
    (286/337): python2-jsonschema-2.5.1-4.el7.noarch.rpm                                           |  75 kB  00:00:00     
    (287/337): python-matplotlib-1.2.0-15.el7.x86_64.rpm                                           |  26 MB  00:00:00     
    (288/337): python2-pip-8.1.2-8.el7.noarch.rpm                                                  | 1.7 MB  00:00:00     
    (289/337): pytz-2016.10-2.el7.noarch.rpm                                                       |  45 kB  00:00:00     
    (290/337): python-setuptools-0.9.8-7.el7.noarch.rpm                                            | 396 kB  00:00:00     
    (291/337): python-pillow-2.0.0-19.gitd1c6db8.el7.x86_64.rpm                                    | 437 kB  00:00:01     
    (292/337): qrencode-libs-3.4.1-3.el7.x86_64.rpm                                                |  49 kB  00:00:00     
    (293/337): python-pygments-1.4-10.el7.noarch.rpm                                               | 598 kB  00:00:01     
    (294/337): qt-settings-19-23.8.el7.noarch.rpm                                                  |  16 kB  00:00:00     
    (295/337): redhat-lsb-submod-security-4.1-27.el7.x86_64.rpm                                    |  14 kB  00:00:00     
    (296/337): rest-0.8.1-2.el7.x86_64.rpm                                                         |  60 kB  00:00:00     
    (297/337): redhat-lsb-core-4.1-27.el7.x86_64.rpm                                               |  36 kB  00:00:00     
    (298/337): shadow-utils-4.1.5.1-25.el7_6.1.x86_64.rpm                                          | 1.1 MB  00:00:00     
    (299/337): rsync-3.1.2-6.el7_6.1.x86_64.rpm                                                    | 385 kB  00:00:00     
    (300/337): sip-4.14.6-4.el7.x86_64.rpm                                                         | 121 kB  00:00:00     
    (301/337): qt-4.8.7-3.el7_6.x86_64.rpm                                                         | 4.1 MB  00:00:00     
    (302/337): spax-1.5.2-13.el7.x86_64.rpm                                                        | 259 kB  00:00:00     
    (303/337): qt-x11-4.8.7-3.el7_6.x86_64.rpm                                                     |  11 MB  00:00:00     
    (304/337): speex-1.2-0.19.rc1.el7.x86_64.rpm                                                   |  97 kB  00:00:00     
    (305/337): python2-zmq-14.7.0-8.el7.x86_64.rpm                                                 | 505 kB  00:00:00     
    (306/337): systemd-libs-219-62.el7_6.7.x86_64.rpm                                              | 389 kB  00:00:00     
    (307/337): t1lib-5.1.2-14.el7.x86_64.rpm                                                       | 165 kB  00:00:00     
    (308/337): stix-fonts-1.1.0-5.el7.noarch.rpm                                                   | 1.3 MB  00:00:00     
    (309/337): taglib-1.8-7.20130218git.el7.x86_64.rpm                                             | 309 kB  00:00:00     
    (310/337): ssmtp-2.64-14.el7.x86_64.rpm                                                        |  50 kB  00:00:00     
    (311/337): tar-1.26-35.el7.x86_64.rpm                                                          | 785 kB  00:00:00     
    (312/337): texlive-base-2012-43.20130427_r30134.el7.noarch.rpm                                 | 306 kB  00:00:00     
    (313/337): tcp_wrappers-libs-7.6-77.el7.x86_64.rpm                                             |  65 kB  00:00:00     
    (314/337): texlive-dvipng-svn26689.1.14-43.el7.noarch.rpm                                      |  43 kB  00:00:00     
    (315/337): sysvinit-tools-2.88-14.dsf.el7.x86_64.rpm                                           |  62 kB  00:00:00     
    (316/337): texlive-kpathsea-bin-svn27347.0-43.20130427_r30134.el7.x86_64.rpm                   |  39 kB  00:00:00     
    (317/337): texlive-kpathsea-lib-2012-43.20130427_r30134.el7.x86_64.rpm                         |  76 kB  00:00:00     
    (318/337): texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64.rpm                     |  61 kB  00:00:00     
    (319/337): texlive-kpathsea-svn28792.0-43.el7.noarch.rpm                                       | 137 kB  00:00:00     
    (320/337): trousers-0.3.14-2.el7.x86_64.rpm                                                    | 288 kB  00:00:00     
    (321/337): time-1.7-45.el7.x86_64.rpm                                                          |  29 kB  00:00:00     
    (322/337): ustr-1.0.4-16.el7.x86_64.rpm                                                        |  91 kB  00:00:00     
    (323/337): systemd-219-62.el7_6.7.x86_64.rpm                                                   | 4.2 MB  00:00:00     
    (324/337): util-linux-2.23.2-59.el7_6.1.x86_64.rpm                                             | 1.8 MB  00:00:00     
    (325/337): vim-enhanced-7.4.160-6.el7_6.x86_64.rpm                                             | 1.0 MB  00:00:00     
    (326/337): wavpack-4.60.1-9.el7.x86_64.rpm                                                     | 130 kB  00:00:00     
    (327/337): which-2.20-7.el7.x86_64.rpm                                                         |  40 kB  00:00:00     
    (328/337): vim-filesystem-7.4.160-6.el7_6.x86_64.rpm                                           | 9.5 kB  00:00:00     
    (329/337): urw-fonts-2.4-16.el7.noarch.rpm                                                     | 3.0 MB  00:00:00     
    (330/337): xkeyboard-config-2.24-1.el7.noarch.rpm                                              | 711 kB  00:00:00     
    (331/337): xorg-x11-font-utils-7.5-21.el7.x86_64.rpm                                           | 100 kB  00:00:00     
    (332/337): xml-common-0.6.3-39.el7.noarch.rpm                                                  |  25 kB  00:00:00     
    (333/337): xz-5.2.2-1.el7.x86_64.rpm                                                           | 228 kB  00:00:00     
    (334/337): zlib-devel-1.2.7-18.el7.x86_64.rpm                                                  |  46 kB  00:00:00     
    (335/337): valgrind-3.13.0-13.el7.x86_64.rpm                                                   | 3.9 MB  00:00:00     
    (336/337): vim-common-7.4.160-6.el7_6.x86_64.rpm                                               | 5.3 MB  00:00:00     
    (337/337): zeromq-4.1.4-6.el7.x86_64.rpm                                                       | 556 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  42 MB/s | 218 MB  00:00:05     
    Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7
    Importing GPG key 0x352C64E5:
     Userid     : "Fedora EPEL (7) <epel@fedoraproject.org>"
     Fingerprint: 91e9 7d7c 4a5e 96f1 7f3e 888f 6a2f aea2 352c 64e5
     Package    : epel-release-7-11.noarch (installed)
     From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
    Warning: RPMDB altered outside of yum.
      Installing : 2:libpng-1.5.13-7.el7_2.x86_64                                                                   1/344 
      Installing : freetype-2.8-12.el7_6.1.x86_64                                                                   2/344 
      Installing : libjpeg-turbo-1.2.90-6.el7.x86_64                                                                3/344 
      Installing : 1:pkgconfig-0.27.1-4.el7.x86_64                                                                  4/344 
      Updating   : 1:openssl-libs-1.0.2k-16.el7_6.1.x86_64                                                          5/344 
      Updating   : krb5-libs-1.15.1-37.el7_6.x86_64                                                                 6/344 
      Installing : libICE-1.0.9-9.el7.x86_64                                                                        7/344 
      Updating   : python-libs-2.7.5-80.el7_6.x86_64                                                                8/344 
      Updating   : python-2.7.5-80.el7_6.x86_64                                                                     9/344 
      Installing : 2:libogg-1.3.0-7.el7.x86_64                                                                     10/344 
      Updating   : libuuid-2.23.2-59.el7_6.1.x86_64                                                                11/344 
      Installing : libSM-1.2.2-2.el7.x86_64                                                                        12/344 
      Installing : atk-2.28.1-1.el7.x86_64                                                                         13/344 
      Installing : gzip-1.5-10.el7.x86_64                                                                          14/344 
      Updating   : libblkid-2.23.2-59.el7_6.1.x86_64                                                               15/344 
      Installing : 1:libvorbis-1.3.3-8.el7.1.x86_64                                                                16/344 
      Installing : cracklib-2.9.0-11.el7.x86_64                                                                    17/344 
      Installing : 1:libtheora-1.1.1-8.el7.x86_64                                                                  18/344 
      Installing : mesa-libglapi-18.0.5-4.el7_6.x86_64                                                             19/344 
      Installing : alsa-lib-1.1.6-2.el7.x86_64                                                                     20/344 
      Installing : libcroco-0.6.12-4.el7.x86_64                                                                    21/344 
      Installing : fontpackages-filesystem-1.44-8.el7.noarch                                                       22/344 
      Installing : libwayland-client-1.15.0-1.el7.x86_64                                                           23/344 
      Installing : groff-base-1.22.2-8.el7.x86_64                                                                  24/344 
      Installing : libraw1394-2.1.0-2.el7.x86_64                                                                   25/344 
      Installing : less-458-9.el7.x86_64                                                                           26/344 
      Installing : dejavu-fonts-common-2.33-6.el7.noarch                                                           27/344 
      Installing : dejavu-sans-fonts-2.33-6.el7.noarch                                                             28/344 
      Installing : fontconfig-2.13.0-4.3.el7.x86_64                                                                29/344 
      Installing : cracklib-dicts-2.9.0-11.el7.x86_64                                                              30/344 
      Installing : pam-1.1.8-22.el7.x86_64                                                                         31/344 
      Installing : libpwquality-1.2.3-5.el7.x86_64                                                                 32/344 
      Installing : libuser-0.60-9.el7.x86_64                                                                       33/344 
      Updating   : libmount-2.23.2-59.el7_6.1.x86_64                                                               34/344 
      Installing : flac-libs-1.3.0-5.el7_1.x86_64                                                                  35/344 
      Installing : jasper-libs-1.900.1-33.el7.x86_64                                                               36/344 
      Installing : xz-5.2.2-1.el7.x86_64                                                                           37/344 
      Installing : libthai-0.1.14-9.el7.x86_64                                                                     38/344 
      Installing : kmod-libs-20-23.el7.x86_64                                                                      39/344 
      Installing : 2:tar-1.26-35.el7.x86_64                                                                        40/344 
      Installing : hicolor-icon-theme-0.12-7.el7.noarch                                                            41/344 
      Installing : libunistring-0.9.3-9.el7.x86_64                                                                 42/344 
      Installing : lz4-1.7.5-2.el7.x86_64                                                                          43/344 
      Installing : speex-1.2-0.19.rc1.el7.x86_64                                                                   44/344 
      Installing : which-2.20-7.el7.x86_64                                                                         45/344 
      Installing : ilmbase-1.0.3-7.el7.x86_64                                                                      46/344 
      Installing : 1:emacs-filesystem-24.3-22.el7.noarch                                                           47/344 
      Installing : libxshmfence-1.2-1.el7.x86_64                                                                   48/344 
      Installing : 2:texlive-kpathsea-lib-2012-43.20130427_r30134.el7.x86_64                                       49/344 
      Installing : 2:texlive-kpathsea-bin-svn27347.0-43.20130427_r30134.el7.x86_64                                 50/344 
      Installing : 2:texlive-kpathsea-svn28792.0-43.el7.noarch                                                     51/344 
      Installing : m4-1.4.16-10.el7.x86_64                                                                         52/344 
      Installing : 2:texlive-base-2012-43.20130427_r30134.el7.noarch                                               53/344 
      Installing : libtool-ltdl-2.4.2-22.el7_3.x86_64                                                              54/344 
      Installing : libwayland-server-1.15.0-1.el7.x86_64                                                           55/344 
      Installing : lcms2-2.6-3.el7.x86_64                                                                          56/344 
      Installing : 1:libglvnd-1.0.1-0.8.git5baa1e5.el7.x86_64                                                      57/344 
      Installing : libquadmath-4.8.5-36.el7_6.2.x86_64                                                             58/344 
      Installing : libgfortran-4.8.5-36.el7_6.2.x86_64                                                             59/344 
      Installing : psmisc-22.20-15.el7.x86_64                                                                      60/344 
      Installing : pixman-0.34.0-1.el7.x86_64                                                                      61/344 
      Installing : orc-0.4.26-1.el7.x86_64                                                                         62/344 
      Installing : atlas-3.10.1-12.el7.x86_64                                                                      63/344 
      Installing : blas-3.4.2-8.el7.x86_64                                                                         64/344 
      Installing : lapack-3.4.2-8.el7.x86_64                                                                       65/344 
      Installing : desktop-file-utils-0.23-1.el7.x86_64                                                            66/344 
      Installing : OpenEXR-libs-1.7.1-7.el7.x86_64                                                                 67/344 
      Installing : gstreamer-tools-0.10.36-7.el7.x86_64                                                            68/344 
      Installing : gstreamer-0.10.36-7.el7.x86_64                                                                  69/344 
      Installing : libshout-2.2.2-11.el7.x86_64                                                                    70/344 
      Installing : gettext-libs-0.19.8.1-2.el7.x86_64                                                              71/344 
      Installing : gettext-0.19.8.1-2.el7.x86_64                                                                   72/344 
      Installing : passwd-0.79-4.el7.x86_64                                                                        73/344 
      Installing : dejavu-sans-mono-fonts-2.33-6.el7.noarch                                                        74/344 
      Installing : libavc1394-0.5.3-14.el7.x86_64                                                                  75/344 
      Installing : libiec61883-1.2.0-10.el7.x86_64                                                                 76/344 
      Installing : 1:perl-parent-0.225-244.el7.noarch                                                              77/344 
      Installing : perl-HTTP-Tiny-0.033-3.el7.noarch                                                               78/344 
      Installing : perl-podlators-2.5.1-3.el7.noarch                                                               79/344 
      Installing : perl-Pod-Perldoc-3.20-4.el7.noarch                                                              80/344 
      Installing : 1:perl-Pod-Escapes-1.04-294.el7_6.noarch                                                        81/344 
      Installing : perl-Text-ParseWords-3.29-4.el7.noarch                                                          82/344 
      Installing : perl-Encode-2.51-7.el7.x86_64                                                                   83/344 
      Installing : perl-Pod-Usage-1.63-3.el7.noarch                                                                84/344 
      Installing : 4:perl-libs-5.16.3-294.el7_6.x86_64                                                             85/344 
      Installing : perl-threads-1.87-4.el7.x86_64                                                                  86/344 
      Installing : perl-Storable-2.45-3.el7.x86_64                                                                 87/344 
      Installing : perl-Filter-1.49-3.el7.x86_64                                                                   88/344 
      Installing : perl-Exporter-5.68-3.el7.noarch                                                                 89/344 
      Installing : 4:perl-Time-HiRes-1.9725-3.el7.x86_64                                                           90/344 
      Installing : perl-Time-Local-1.2300-2.el7.noarch                                                             91/344 
      Installing : perl-constant-1.27-2.el7.noarch                                                                 92/344 
      Installing : perl-threads-shared-1.43-6.el7.x86_64                                                           93/344 
      Installing : perl-Scalar-List-Utils-1.27-248.el7.x86_64                                                      94/344 
      Installing : perl-Socket-2.010-4.el7.x86_64                                                                  95/344 
      Installing : perl-Carp-1.26-244.el7.noarch                                                                   96/344 
      Installing : perl-File-Temp-0.23.01-3.el7.noarch                                                             97/344 
      Installing : perl-File-Path-2.09-2.el7.noarch                                                                98/344 
      Installing : perl-PathTools-3.40-5.el7.x86_64                                                                99/344 
      Installing : 4:perl-macros-5.16.3-294.el7_6.x86_64                                                          100/344 
      Installing : 1:perl-Pod-Simple-3.28-4.el7.noarch                                                            101/344 
      Installing : perl-Getopt-Long-2.40-3.el7.noarch                                                             102/344 
      Installing : 4:perl-5.16.3-294.el7_6.x86_64                                                                 103/344 
      Installing : 1:perl-Error-0.17020-2.el7.noarch                                                              104/344 
      Installing : perl-TermReadKey-2.30-20.el7.x86_64                                                            105/344 
      Installing : libwayland-cursor-1.15.0-1.el7.x86_64                                                          106/344 
      Installing : stix-fonts-1.1.0-5.el7.noarch                                                                  107/344 
      Installing : pygobject2-2.28.6-11.el7.x86_64                                                                108/344 
      Installing : pyparsing-1.5.6-9.el7.noarch                                                                   109/344 
      Installing : python-path-5.2-1.el7.noarch                                                                   110/344 
      Installing : python-mistune-0.8.3-1.el7.x86_64                                                              111/344 
      Installing : python-repoze-lru-0.4-3.el7.noarch                                                             112/344 
      Installing : python2-jsonschema-2.5.1-4.el7.noarch                                                          113/344 
      Installing : python-decorator-3.4.0-3.el7.noarch                                                            114/344 
      Installing : python-ipaddress-1.0.16-2.el7.noarch                                                           115/344 
      Installing : pytz-2016.10-2.el7.noarch                                                                      116/344 
      Installing : python-simplegeneric-0.8-7.el7.noarch                                                          117/344 
      Installing : sip-4.14.6-4.el7.x86_64                                                                        118/344 
      Installing : python-backports-1.0-8.el7.x86_64                                                              119/344 
      Installing : python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch                                       120/344 
      Installing : python-setuptools-0.9.8-7.el7.noarch                                                           121/344 
      Installing : python-nose-1.3.7-1.el7.noarch                                                                 122/344 
      Installing : 1:numpy-1.7.1-13.el7.x86_64                                                                    123/344 
      Installing : python-dateutil-1.5-7.el7.noarch                                                               124/344 
      Installing : pexpect-2.3-11.el7.noarch                                                                      125/344 
      Installing : libkadm5-1.15.1-37.el7_6.x86_64                                                                126/344 
      Installing : mailx-12.5-19.el7.x86_64                                                                       127/344 
      Installing : fipscheck-lib-1.4.1-6.el7.x86_64                                                               128/344 
      Installing : fipscheck-1.4.1-6.el7.x86_64                                                                   129/344 
      Installing : ssmtp-2.64-14.el7.x86_64                                                                       130/344 
      Installing : zlib-devel-1.2.7-18.el7.x86_64                                                                 131/344 
      Installing : libverto-devel-0.2.5-4.el7.x86_64                                                              132/344 
      Installing : libsepol-devel-2.5-10.el7.x86_64                                                               133/344 
      Installing : pcre-devel-8.32-17.el7.x86_64                                                                  134/344 
      Installing : libselinux-devel-2.5-14.1.el7.x86_64                                                           135/344 
      Installing : libcom_err-devel-1.42.9-13.el7.x86_64                                                          136/344 
      Installing : libmng-1.0.10-14.el7.x86_64                                                                    137/344 
      Installing : libv4l-0.9.5-4.el7.x86_64                                                                      138/344 
      Installing : libfontenc-1.1.3-3.el7.x86_64                                                                  139/344 
      Installing : 1:xorg-x11-font-utils-7.5-21.el7.x86_64                                                        140/344 
      Installing : urw-fonts-2.4-16.el7.noarch                                                                    141/344 
      Installing : ghostscript-fonts-5.50-32.el7.noarch                                                           142/344 
      Installing : spax-1.5.2-13.el7.x86_64                                                                       143/344 
      Installing : jbigkit-libs-2.0-11.el7.x86_64                                                                 144/344 
      Installing : libtiff-4.0.3-27.el7_3.x86_64                                                                  145/344 
      Installing : redhat-lsb-submod-security-4.1-27.el7.x86_64                                                   146/344 
      Installing : libepoxy-1.5.2-1.el7.x86_64                                                                    147/344 
      Installing : openpgm-5.2.122-2.el7.x86_64                                                                   148/344 
      Installing : libasyncns-0.8-7.el7.x86_64                                                                    149/344 
      Installing : patch-2.7.1-10.el7_5.x86_64                                                                    150/344 
      Installing : poppler-data-0.4.6-3.el7.noarch                                                                151/344 
      Installing : libvisual-0.4.0-16.el7.x86_64                                                                  152/344 
      Installing : cdparanoia-libs-10.2-17.el7.x86_64                                                             153/344 
      Installing : qrencode-libs-3.4.1-3.el7.x86_64                                                               154/344 
      Installing : ed-1.9-4.el7.x86_64                                                                            155/344 
      Installing : graphite2-1.3.10-1.el7_3.x86_64                                                                156/344 
      Installing : harfbuzz-1.7.5-2.el7.x86_64                                                                    157/344 
      Installing : ustr-1.0.4-16.el7.x86_64                                                                       158/344 
      Installing : libsemanage-2.5-14.el7.x86_64                                                                  159/344 
      Installing : 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64                                                       160/344 
      Installing : libutempter-1.1.6-4.el7.x86_64                                                                 161/344 
      Installing : libedit-3.0-12.20121213cvs.el7.x86_64                                                          162/344 
      Installing : json-glib-1.4.2-2.el7.x86_64                                                                   163/344 
      Installing : gpm-libs-1.20.7-5.el7.x86_64                                                                   164/344 
      Installing : libwmf-lite-0.2.8.4-41.el7_1.x86_64                                                            165/344 
      Installing : wavpack-4.60.1-9.el7.x86_64                                                                    166/344 
      Installing : gsettings-desktop-schemas-3.28.0-2.el7.x86_64                                                  167/344 
      Installing : json-c-0.11-4.el7_0.x86_64                                                                     168/344 
      Installing : 1:hardlink-1.0-19.el7.x86_64                                                                   169/344 
      Installing : hostname-3.13-3.el7.x86_64                                                                     170/344 
      Installing : libsmartcols-2.23.2-59.el7_6.1.x86_64                                                          171/344 
      Installing : libpipeline-1.2.3-3.el7.x86_64                                                                 172/344 
      Installing : man-db-2.6.3-11.el7.x86_64                                                                     173/344 
      Installing : lzo-2.06-8.el7.x86_64                                                                          174/344 
      Installing : libarchive-3.1.2-10.el7_2.x86_64                                                               175/344 
      Installing : tcp_wrappers-libs-7.6-77.el7.x86_64                                                            176/344 
      Installing : adwaita-cursor-theme-3.28.0-1.el7.noarch                                                       177/344 
      Installing : adwaita-icon-theme-3.28.0-1.el7.noarch                                                         178/344 
      Installing : liblockfile-1.08-17.el7.x86_64                                                                 179/344 
      Installing : 1:emacs-common-24.3-22.el7.x86_64                                                              180/344 
      Installing : taglib-1.8-7.20130218git.el7.x86_64                                                            181/344 
      Installing : nettle-2.7.1-8.el7.x86_64                                                                      182/344 
      Installing : pciutils-libs-3.5.1-3.el7.x86_64                                                               183/344 
      Installing : 2:vim-filesystem-7.4.160-6.el7_6.x86_64                                                        184/344 
      Installing : 2:vim-common-7.4.160-6.el7_6.x86_64                                                            185/344 
      Installing : time-1.7-45.el7.x86_64                                                                         186/344 
      Installing : bc-1.06.95-13.el7.x86_64                                                                       187/344 
      Installing : libmodman-2.0.1-8.el7.x86_64                                                                   188/344 
      Installing : libproxy-0.4.11-11.el7.x86_64                                                                  189/344 
      Installing : keyutils-libs-devel-1.5.8-3.el7.x86_64                                                         190/344 
      Installing : krb5-devel-1.15.1-37.el7_6.x86_64                                                              191/344 
      Installing : libXau-1.0.8-2.1.el7.x86_64                                                                    192/344 
      Installing : libxcb-1.13-1.el7.x86_64                                                                       193/344 
      Installing : file-5.11-35.el7.x86_64                                                                        194/344 
      Installing : acl-2.2.51-14.el7.x86_64                                                                       195/344 
      Installing : util-linux-2.23.2-59.el7_6.1.x86_64                                                            196/344 
      Installing : procps-ng-3.3.10-23.el7.x86_64                                                                 197/344 
      Installing : kpartx-0.4.9-123.el7.x86_64                                                                    198/344 
      Installing : 7:device-mapper-1.02.149-10.el7_6.8.x86_64                                                     199/344 
      Installing : dracut-033-554.el7.x86_64                                                                      200/344 
      Installing : kmod-20-23.el7.x86_64                                                                          201/344 
      Installing : 7:device-mapper-libs-1.02.149-10.el7_6.8.x86_64                                                202/344 
      Installing : cryptsetup-libs-2.0.3-3.el7.x86_64                                                             203/344 
      Installing : elfutils-libs-0.172-2.el7.x86_64                                                               204/344 
      Installing : systemd-libs-219-62.el7_6.7.x86_64                                                             205/344 
      Installing : 1:dbus-libs-1.10.24-13.el7_6.x86_64                                                            206/344 
      Installing : systemd-219-62.el7_6.7.x86_64                                                                  207/344 
    Running in chroot, ignoring request.
      Installing : 1:dbus-1.10.24-13.el7_6.x86_64                                                                 208/344 
      Installing : elfutils-default-yama-scope-0.172-2.el7.noarch                                                 209/344 
      Installing : crontabs-1.11-6.20121102git.el7.noarch                                                         210/344 
      Installing : cronie-anacron-1.4.11-20.el7_6.x86_64                                                          211/344 
      Installing : cronie-1.4.11-20.el7_6.x86_64                                                                  212/344 
      Installing : avahi-libs-0.6.31-19.el7.x86_64                                                                213/344 
      Installing : 1:cups-libs-1.6.3-35.el7.x86_64                                                                214/344 
      Installing : hwdata-0.252-9.1.el7.x86_64                                                                    215/344 
      Installing : dbus-glib-0.100-7.el7.x86_64                                                                   216/344 
      Installing : libusbx-1.0.21-1.el7.x86_64                                                                    217/344 
      Installing : libgusb-0.2.9-1.el7.x86_64                                                                     218/344 
      Installing : colord-libs-1.3.4-1.el7.x86_64                                                                 219/344 
      Installing : dbus-python-1.1.1-9.el7.x86_64                                                                 220/344 
      Installing : pciutils-3.5.1-3.el7.x86_64                                                                    221/344 
      Installing : qt-settings-19-23.8.el7.noarch                                                                 222/344 
      Installing : 1:qt-4.8.7-3.el7_6.x86_64                                                                      223/344 
      Installing : libpciaccess-0.14-1.el7.x86_64                                                                 224/344 
      Installing : libdrm-2.4.91-3.el7.x86_64                                                                     225/344 
      Installing : mesa-libgbm-18.0.5-4.el7_6.x86_64                                                              226/344 
      Installing : 1:cups-client-1.6.3-35.el7.x86_64                                                              227/344 
      Installing : dconf-0.28.0-4.el7.x86_64                                                                      228/344 
      Installing : rsync-3.1.2-6.el7_6.1.x86_64                                                                   229/344 
      Installing : at-3.1.13-24.el7.x86_64                                                                        230/344 
      Installing : trousers-0.3.14-2.el7.x86_64                                                                   231/344 
      Installing : gnutls-3.3.29-9.el7_6.x86_64                                                                   232/344 
      Installing : glib-networking-2.56.1-1.el7.x86_64                                                            233/344 
      Installing : libsoup-2.62.2-2.el7.x86_64                                                                    234/344 
      Installing : rest-0.8.1-2.el7.x86_64                                                                        235/344 
      Installing : openssh-7.4p1-16.el7.x86_64                                                                    236/344 
      Installing : openssh-clients-7.4p1-16.el7.x86_64                                                            237/344 
      Installing : perl-Git-1.8.3.1-20.el7.noarch                                                                 238/344 
      Installing : git-1.8.3.1-20.el7.x86_64                                                                      239/344 
      Installing : sysvinit-tools-2.88-14.dsf.el7.x86_64                                                          240/344 
      Installing : libdv-1.0.0-17.el7.x86_64                                                                      241/344 
      Installing : xml-common-0.6.3-39.el7.noarch                                                                 242/344 
      Installing : iso-codes-3.46-2.el7.noarch                                                                    243/344 
      Installing : libwebp-0.3.0-7.el7.x86_64                                                                     244/344 
      Installing : python-pillow-2.0.0-19.gitd1c6db8.el7.x86_64                                                   245/344 
      Installing : python-pygments-1.4-10.el7.noarch                                                              246/344 
      Installing : fribidi-1.0.2-1.el7.x86_64                                                                     247/344 
      Installing : libwayland-egl-1.15.0-1.el7.x86_64                                                             248/344 
      Installing : m17n-db-1.6.4-4.el7.noarch                                                                     249/344 
      Installing : m17n-lib-1.6.4-14.el7.x86_64                                                                   250/344 
      Installing : libsodium-1.0.18-1.el7.x86_64                                                                  251/344 
      Installing : zeromq-4.1.4-6.el7.x86_64                                                                      252/344 
      Installing : python2-zmq-14.7.0-8.el7.x86_64                                                                253/344 
      Installing : python-ipython-console-3.2.1-1.el7.noarch                                                      254/344 
      Installing : mozjs17-17.0.0-20.el7.x86_64                                                                   255/344 
      Installing : polkit-0.112-18.el7_6.1.x86_64                                                                 256/344 
      Installing : polkit-pkla-compat-0.1-4.el7.x86_64                                                            257/344 
      Installing : GConf2-3.2.6-8.el7.x86_64                                                                      258/344 
      Installing : libX11-common-1.6.5-2.el7.noarch                                                               259/344 
      Installing : libX11-1.6.5-2.el7.x86_64                                                                      260/344 
      Installing : libXext-1.3.3-3.el7.x86_64                                                                     261/344 
      Installing : libXrender-0.9.10-1.el7.x86_64                                                                 262/344 
      Installing : gdk-pixbuf2-2.36.12-3.el7.x86_64                                                               263/344 
      Installing : libXfixes-5.0.3-1.el7.x86_64                                                                   264/344 
      Installing : libXt-1.1.5-3.el7.x86_64                                                                       265/344 
      Installing : libXdamage-1.1.4-4.1.el7.x86_64                                                                266/344 
      Installing : libXi-1.7.9-1.el7.x86_64                                                                       267/344 
      Installing : libXpm-3.5.12-1.el7.x86_64                                                                     268/344 
      Installing : libXmu-1.1.2-2.el7.x86_64                                                                      269/344 
      Installing : libXcursor-1.1.15-1.el7.x86_64                                                                 270/344 
      Installing : libXrandr-1.5.1-2.el7.x86_64                                                                   271/344 
      Installing : libXinerama-1.1.3-2.1.el7.x86_64                                                               272/344 
      Installing : libXaw-1.0.13-4.el7.x86_64                                                                     273/344 
      Installing : gd-2.0.35-26.el7.x86_64                                                                        274/344 
      Installing : libXtst-1.2.3-1.el7.x86_64                                                                     275/344 
      Installing : ghostscript-9.07-31.el7_6.11.x86_64                                                            276/344 
      Installing : gtk-update-icon-cache-3.22.30-3.el7.x86_64                                                     277/344 
      Installing : libXft-2.3.2-2.el7.x86_64                                                                      278/344 
      Installing : libXcomposite-0.4.4-4.1.el7.x86_64                                                             279/344 
      Installing : at-spi2-core-2.28.0-1.el7.x86_64                                                               280/344 
      Installing : at-spi2-atk-2.26.2-1.el7.x86_64                                                                281/344 
      Installing : libotf-0.9.13-4.el7.x86_64                                                                     282/344 
      Installing : libXxf86vm-1.1.4-1.el7.x86_64                                                                  283/344 
      Installing : 1:libglvnd-glx-1.0.1-0.8.git5baa1e5.el7.x86_64                                                 284/344 
      Installing : mesa-libGL-18.0.5-4.el7_6.x86_64                                                               285/344 
      Installing : 1:qt-x11-4.8.7-3.el7_6.x86_64                                                                  286/344 
      Installing : libXv-1.0.11-1.el7.x86_64                                                                      287/344 
      Installing : t1lib-5.1.2-14.el7.x86_64                                                                      288/344 
      Installing : 2:texlive-dvipng-svn26689.1.14-43.el7.noarch                                                   289/344 
      Installing : 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64                                  290/344 
      Installing : 1:libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64                                                 291/344 
      Installing : mesa-libEGL-18.0.5-4.el7_6.x86_64                                                              292/344 
      Installing : cairo-1.15.12-3.el7.x86_64                                                                     293/344 
      Installing : pango-1.42.4-2.el7_6.x86_64                                                                    294/344 
      Installing : gtk2-2.24.31-1.el7.x86_64                                                                      295/344 
      Installing : librsvg2-2.40.20-1.el7.x86_64                                                                  296/344 
      Installing : gstreamer-plugins-base-0.10.36-10.el7.x86_64                                                   297/344 
      Installing : cairo-gobject-1.15.12-3.el7.x86_64                                                             298/344 
      Installing : pycairo-1.8.10-8.el7.x86_64                                                                    299/344 
      Installing : pygtk2-2.24.0-9.el7.x86_64                                                                     300/344 
      Installing : ImageMagick-6.7.8.9-16.el7_6.x86_64                                                            301/344 
      Installing : giflib-4.1.6-9.el7.x86_64                                                                      302/344 
      Installing : gsm-1.0.13-11.el7.x86_64                                                                       303/344 
      Installing : libsndfile-1.0.25-10.el7.x86_64                                                                304/344 
      Installing : pulseaudio-libs-10.0-5.el7.x86_64                                                              305/344 
      Installing : pulseaudio-libs-glib2-10.0-5.el7.x86_64                                                        306/344 
      Installing : gstreamer-plugins-good-0.10.31-13.el7.x86_64                                                   307/344 
      Installing : kde-filesystem-4-47.el7.x86_64                                                                 308/344 
      Installing : phonon-4.6.0-10.el7.x86_64                                                                     309/344 
      Installing : 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64                                                  310/344 
      Installing : PyQt4-4.10.1-13.el7.x86_64                                                                     311/344 
      Installing : oniguruma-5.9.5-3.el7.x86_64                                                                   312/344 
      Installing : 1:make-3.82-23.el7.x86_64                                                                      313/344 
      Installing : SDL-1.2.15-14.el7.x86_64                                                                       314/344 
      Installing : agg-2.5-18.el7.x86_64                                                                          315/344 
      Installing : python-matplotlib-1.2.0-15.el7.x86_64                                                          316/344 
      Installing : python-ipython-gui-3.2.1-1.el7.noarch                                                          317/344 
      Installing : xkeyboard-config-2.24-1.el7.noarch                                                             318/344 
      Installing : libxkbcommon-0.7.1-1.el7.x86_64                                                                319/344 
      Installing : gtk3-3.22.30-3.el7.x86_64                                                                      320/344 
      Installing : 1:emacs-24.3-22.el7.x86_64                                                                     321/344 
      Installing : python-ipython-3.2.1-1.el7.noarch                                                              322/344 
      Installing : redhat-lsb-core-4.1-27.el7.x86_64                                                              323/344 
      Installing : jq-1.5-1.el7.x86_64                                                                            324/344 
      Installing : graphviz-2.30.1-21.el7.x86_64                                                                  325/344 
      Installing : distcc-3.2rc1-22.el7.x86_64                                                                    326/344 
      Installing : 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64                                                       327/344 
      Installing : 2:vim-enhanced-7.4.160-6.el7_6.x86_64                                                          328/344 
      Installing : cmake-2.8.12.2-2.el7.x86_64                                                                    329/344 
      Installing : ccache-3.3.4-1.el7.x86_64                                                                      330/344 
      Installing : python2-pip-8.1.2-8.el7.noarch                                                                 331/344 
      Installing : 1:valgrind-3.13.0-13.el7.x86_64                                                                332/344 
      Installing : bison-3.0.4-2.el7.x86_64                                                                       333/344 
      Installing : libuuid-devel-2.23.2-59.el7_6.1.x86_64                                                         334/344 
      Installing : python-devel-2.7.5-80.el7_6.x86_64                                                             335/344 
      Installing : bzip2-1.0.6-13.el7.x86_64                                                                      336/344 
      Installing : lbzip2-2.5-1.el7.x86_64                                                                        337/344 
      Cleanup    : libmount-2.23.2-59.el7.x86_64                                                                  338/344 
      Cleanup    : libblkid-2.23.2-59.el7.x86_64                                                                  339/344 
      Cleanup    : python-2.7.5-76.el7.x86_64                                                                     340/344 
      Cleanup    : python-libs-2.7.5-76.el7.x86_64                                                                341/344 
      Cleanup    : 1:openssl-libs-1.0.2k-16.el7.x86_64                                                            342/344 
      Cleanup    : krb5-libs-1.15.1-34.el7.x86_64                                                                 343/344 
      Cleanup    : libuuid-2.23.2-59.el7.x86_64                                                                   344/344 
      Verifying  : libXext-1.3.3-3.el7.x86_64                                                                       1/344 
      Verifying  : perl-HTTP-Tiny-0.033-3.el7.noarch                                                                2/344 
      Verifying  : 1:xorg-x11-font-utils-7.5-21.el7.x86_64                                                          3/344 
      Verifying  : libXrender-0.9.10-1.el7.x86_64                                                                   4/344 
      Verifying  : mesa-libgbm-18.0.5-4.el7_6.x86_64                                                                5/344 
      Verifying  : agg-2.5-18.el7.x86_64                                                                            6/344 
      Verifying  : polkit-0.112-18.el7_6.1.x86_64                                                                   7/344 
      Verifying  : qt-settings-19-23.8.el7.noarch                                                                   8/344 
      Verifying  : xkeyboard-config-2.24-1.el7.noarch                                                               9/344 
      Verifying  : gettext-0.19.8.1-2.el7.x86_64                                                                   10/344 
      Verifying  : SDL-1.2.15-14.el7.x86_64                                                                        11/344 
      Verifying  : orc-0.4.26-1.el7.x86_64                                                                         12/344 
      Verifying  : fipscheck-1.4.1-6.el7.x86_64                                                                    13/344 
      Verifying  : libsemanage-2.5-14.el7.x86_64                                                                   14/344 
      Verifying  : dejavu-sans-fonts-2.33-6.el7.noarch                                                             15/344 
      Verifying  : 1:make-3.82-23.el7.x86_64                                                                       16/344 
      Verifying  : oniguruma-5.9.5-3.el7.x86_64                                                                    17/344 
      Verifying  : pango-1.42.4-2.el7_6.x86_64                                                                     18/344 
      Verifying  : 1:emacs-24.3-22.el7.x86_64                                                                      19/344 
      Verifying  : kde-filesystem-4-47.el7.x86_64                                                                  20/344 
      Verifying  : stix-fonts-1.1.0-5.el7.noarch                                                                   21/344 
      Verifying  : python-ipython-3.2.1-1.el7.noarch                                                               22/344 
      Verifying  : python2-jsonschema-2.5.1-4.el7.noarch                                                           23/344 
      Verifying  : python2-pip-8.1.2-8.el7.noarch                                                                  24/344 
      Verifying  : gsm-1.0.13-11.el7.x86_64                                                                        25/344 
      Verifying  : gd-2.0.35-26.el7.x86_64                                                                         26/344 
      Verifying  : pixman-0.34.0-1.el7.x86_64                                                                      27/344 
      Verifying  : python2-zmq-14.7.0-8.el7.x86_64                                                                 28/344 
      Verifying  : 1:libglvnd-egl-1.0.1-0.8.git5baa1e5.el7.x86_64                                                  29/344 
      Verifying  : jasper-libs-1.900.1-33.el7.x86_64                                                               30/344 
      Verifying  : perl-threads-1.87-4.el7.x86_64                                                                  31/344 
      Verifying  : libX11-common-1.6.5-2.el7.noarch                                                                32/344 
      Verifying  : mozjs17-17.0.0-20.el7.x86_64                                                                    33/344 
      Verifying  : libraw1394-2.1.0-2.el7.x86_64                                                                   34/344 
      Verifying  : libdrm-2.4.91-3.el7.x86_64                                                                      35/344 
      Verifying  : 1:libvorbis-1.3.3-8.el7.1.x86_64                                                                36/344 
      Verifying  : gdk-pixbuf2-2.36.12-3.el7.x86_64                                                                37/344 
      Verifying  : gzip-1.5-10.el7.x86_64                                                                          38/344 
      Verifying  : perl-threads-shared-1.43-6.el7.x86_64                                                           39/344 
      Verifying  : 1:perl-Pod-Escapes-1.04-294.el7_6.noarch                                                        40/344 
      Verifying  : distcc-3.2rc1-22.el7.x86_64                                                                     41/344 
      Verifying  : pygobject2-2.28.6-11.el7.x86_64                                                                 42/344 
      Verifying  : glib-networking-2.56.1-1.el7.x86_64                                                             43/344 
      Verifying  : urw-fonts-2.4-16.el7.noarch                                                                     44/344 
      Verifying  : kmod-20-23.el7.x86_64                                                                           45/344 
      Verifying  : freetype-2.8-12.el7_6.1.x86_64                                                                  46/344 
      Verifying  : libavc1394-0.5.3-14.el7.x86_64                                                                  47/344 
      Verifying  : kpartx-0.4.9-123.el7.x86_64                                                                     48/344 
      Verifying  : libXinerama-1.1.3-2.1.el7.x86_64                                                                49/344 
      Verifying  : libsodium-1.0.18-1.el7.x86_64                                                                   50/344 
      Verifying  : gstreamer-plugins-base-0.10.36-10.el7.x86_64                                                    51/344 
      Verifying  : m17n-db-1.6.4-4.el7.noarch                                                                      52/344 
      Verifying  : rsync-3.1.2-6.el7_6.1.x86_64                                                                    53/344 
      Verifying  : pyparsing-1.5.6-9.el7.noarch                                                                    54/344 
      Verifying  : gtk2-2.24.31-1.el7.x86_64                                                                       55/344 
      Verifying  : libwayland-egl-1.15.0-1.el7.x86_64                                                              56/344 
      Verifying  : OpenEXR-libs-1.7.1-7.el7.x86_64                                                                 57/344 
      Verifying  : python-path-5.2-1.el7.noarch                                                                    58/344 
      Verifying  : fribidi-1.0.2-1.el7.x86_64                                                                      59/344 
      Verifying  : libshout-2.2.2-11.el7.x86_64                                                                    60/344 
      Verifying  : libwebp-0.3.0-7.el7.x86_64                                                                      61/344 
      Verifying  : libusbx-1.0.21-1.el7.x86_64                                                                     62/344 
      Verifying  : flac-libs-1.3.0-5.el7_1.x86_64                                                                  63/344 
      Verifying  : cronie-1.4.11-20.el7_6.x86_64                                                                   64/344 
      Verifying  : libwayland-cursor-1.15.0-1.el7.x86_64                                                           65/344 
      Verifying  : GConf2-3.2.6-8.el7.x86_64                                                                       66/344 
      Verifying  : python-mistune-0.8.3-1.el7.x86_64                                                               67/344 
      Verifying  : 2:texlive-dvipng-bin-svn26509.0-43.20130427_r30134.el7.x86_64                                   68/344 
      Verifying  : xml-common-0.6.3-39.el7.noarch                                                                  69/344 
      Verifying  : perl-podlators-2.5.1-3.el7.noarch                                                               70/344 
      Verifying  : libiec61883-1.2.0-10.el7.x86_64                                                                 71/344 
      Verifying  : cairo-gobject-1.15.12-3.el7.x86_64                                                              72/344 
      Verifying  : gstreamer-tools-0.10.36-7.el7.x86_64                                                            73/344 
      Verifying  : libXi-1.7.9-1.el7.x86_64                                                                        74/344 
      Verifying  : libdv-1.0.0-17.el7.x86_64                                                                       75/344 
      Verifying  : 2:libpng-1.5.13-7.el7_2.x86_64                                                                  76/344 
      Verifying  : sysvinit-tools-2.88-14.dsf.el7.x86_64                                                           77/344 
      Verifying  : python-devel-2.7.5-80.el7_6.x86_64                                                              78/344 
      Verifying  : acl-2.2.51-14.el7.x86_64                                                                        79/344 
      Verifying  : gstreamer-0.10.36-7.el7.x86_64                                                                  80/344 
      Verifying  : systemd-libs-219-62.el7_6.7.x86_64                                                              81/344 
      Verifying  : zlib-devel-1.2.7-18.el7.x86_64                                                                  82/344 
      Verifying  : groff-base-1.22.2-8.el7.x86_64                                                                  83/344 
      Verifying  : perl-File-Temp-0.23.01-3.el7.noarch                                                             84/344 
      Verifying  : perl-Git-1.8.3.1-20.el7.noarch                                                                  85/344 
      Verifying  : libXpm-3.5.12-1.el7.x86_64                                                                      86/344 
      Verifying  : file-5.11-35.el7.x86_64                                                                         87/344 
      Verifying  : crontabs-1.11-6.20121102git.el7.noarch                                                          88/344 
      Verifying  : perl-Storable-2.45-3.el7.x86_64                                                                 89/344 
      Verifying  : python-repoze-lru-0.4-3.el7.noarch                                                              90/344 
      Verifying  : librsvg2-2.40.20-1.el7.x86_64                                                                   91/344 
      Verifying  : cronie-anacron-1.4.11-20.el7_6.x86_64                                                           92/344 
      Verifying  : python-decorator-3.4.0-3.el7.noarch                                                             93/344 
      Verifying  : pulseaudio-libs-glib2-10.0-5.el7.x86_64                                                         94/344 
      Verifying  : libXau-1.0.8-2.1.el7.x86_64                                                                     95/344 
      Verifying  : python-ipaddress-1.0.16-2.el7.noarch                                                            96/344 
      Verifying  : pciutils-3.5.1-3.el7.x86_64                                                                     97/344 
      Verifying  : libutempter-1.1.6-4.el7.x86_64                                                                  98/344 
      Verifying  : at-spi2-atk-2.26.2-1.el7.x86_64                                                                 99/344 
      Verifying  : libICE-1.0.9-9.el7.x86_64                                                                      100/344 
      Verifying  : keyutils-libs-devel-1.5.8-3.el7.x86_64                                                         101/344 
      Verifying  : libgfortran-4.8.5-36.el7_6.2.x86_64                                                            102/344 
      Verifying  : atlas-3.10.1-12.el7.x86_64                                                                     103/344 
      Verifying  : krb5-libs-1.15.1-37.el7_6.x86_64                                                               104/344 
      Verifying  : pytz-2016.10-2.el7.noarch                                                                      105/344 
      Verifying  : systemd-219-62.el7_6.7.x86_64                                                                  106/344 
      Verifying  : psmisc-22.20-15.el7.x86_64                                                                     107/344 
      Verifying  : gnutls-3.3.29-9.el7_6.x86_64                                                                   108/344 
      Verifying  : 1:libtheora-1.1.1-8.el7.x86_64                                                                 109/344 
      Verifying  : libmodman-2.0.1-8.el7.x86_64                                                                   110/344 
      Verifying  : t1lib-5.1.2-14.el7.x86_64                                                                      111/344 
      Verifying  : ccache-3.3.4-1.el7.x86_64                                                                      112/344 
      Verifying  : elfutils-libs-0.172-2.el7.x86_64                                                               113/344 
      Verifying  : dejavu-sans-mono-fonts-2.33-6.el7.noarch                                                       114/344 
      Verifying  : cracklib-2.9.0-11.el7.x86_64                                                                   115/344 
      Verifying  : perl-Getopt-Long-2.40-3.el7.noarch                                                             116/344 
      Verifying  : libtiff-4.0.3-27.el7_3.x86_64                                                                  117/344 
      Verifying  : fontconfig-2.13.0-4.3.el7.x86_64                                                               118/344 
      Verifying  : libXaw-1.0.13-4.el7.x86_64                                                                     119/344 
      Verifying  : 1:numpy-1.7.1-13.el7.x86_64                                                                    120/344 
      Verifying  : jq-1.5-1.el7.x86_64                                                                            121/344 
      Verifying  : python-simplegeneric-0.8-7.el7.noarch                                                          122/344 
      Verifying  : dracut-033-554.el7.x86_64                                                                      123/344 
      Verifying  : bc-1.06.95-13.el7.x86_64                                                                       124/344 
      Verifying  : 1:qt-4.8.7-3.el7_6.x86_64                                                                      125/344 
      Verifying  : 2:texlive-dvipng-svn26689.1.14-43.el7.noarch                                                   126/344 
      Verifying  : 4:perl-5.16.3-294.el7_6.x86_64                                                                 127/344 
      Verifying  : phonon-4.6.0-10.el7.x86_64                                                                     128/344 
      Verifying  : harfbuzz-1.7.5-2.el7.x86_64                                                                    129/344 
      Verifying  : rest-0.8.1-2.el7.x86_64                                                                        130/344 
      Verifying  : 1:qt-x11-4.8.7-3.el7_6.x86_64                                                                  131/344 
      Verifying  : libXrandr-1.5.1-2.el7.x86_64                                                                   132/344 
      Verifying  : 1:emacs-common-24.3-22.el7.x86_64                                                              133/344 
      Verifying  : python-ipython-console-3.2.1-1.el7.noarch                                                      134/344 
      Verifying  : atk-2.28.1-1.el7.x86_64                                                                        135/344 
      Verifying  : 1:openssl-libs-1.0.2k-16.el7_6.1.x86_64                                                        136/344 
      Verifying  : libuuid-2.23.2-59.el7_6.1.x86_64                                                               137/344 
      Verifying  : pam-1.1.8-22.el7.x86_64                                                                        138/344 
      Verifying  : time-1.7-45.el7.x86_64                                                                         139/344 
      Verifying  : cmake-2.8.12.2-2.el7.x86_64                                                                    140/344 
      Verifying  : libquadmath-4.8.5-36.el7_6.2.x86_64                                                            141/344 
      Verifying  : openssh-clients-7.4p1-16.el7.x86_64                                                            142/344 
      Verifying  : perl-Filter-1.49-3.el7.x86_64                                                                  143/344 
      Verifying  : perl-Exporter-5.68-3.el7.noarch                                                                144/344 
      Verifying  : gtk3-3.22.30-3.el7.x86_64                                                                      145/344 
      Verifying  : 2:vim-filesystem-7.4.160-6.el7_6.x86_64                                                        146/344 
      Verifying  : util-linux-2.23.2-59.el7_6.1.x86_64                                                            147/344 
      Verifying  : pciutils-libs-3.5.1-3.el7.x86_64                                                               148/344 
      Verifying  : libmount-2.23.2-59.el7_6.1.x86_64                                                              149/344 
      Verifying  : python-nose-1.3.7-1.el7.noarch                                                                 150/344 
      Verifying  : python-pygments-1.4-10.el7.noarch                                                              151/344 
      Verifying  : dejavu-fonts-common-2.33-6.el7.noarch                                                          152/344 
      Verifying  : sip-4.14.6-4.el7.x86_64                                                                        153/344 
      Verifying  : perl-Time-Local-1.2300-2.el7.noarch                                                            154/344 
      Verifying  : 1:libglvnd-1.0.1-0.8.git5baa1e5.el7.x86_64                                                     155/344 
      Verifying  : libmng-1.0.10-14.el7.x86_64                                                                    156/344 
      Verifying  : libgusb-0.2.9-1.el7.x86_64                                                                     157/344 
      Verifying  : 1:cups-client-1.6.3-35.el7.x86_64                                                              158/344 
      Verifying  : lcms2-2.6-3.el7.x86_64                                                                         159/344 
      Verifying  : python-libs-2.7.5-80.el7_6.x86_64                                                              160/344 
      Verifying  : libpwquality-1.2.3-5.el7.x86_64                                                                161/344 
      Verifying  : 1:dbus-1.10.24-13.el7_6.x86_64                                                                 162/344 
      Verifying  : fipscheck-lib-1.4.1-6.el7.x86_64                                                               163/344 
      Verifying  : python-ipython-gui-3.2.1-1.el7.noarch                                                          164/344 
      Verifying  : PyQt4-4.10.1-13.el7.x86_64                                                                     165/344 
      Verifying  : libwayland-server-1.15.0-1.el7.x86_64                                                          166/344 
      Verifying  : 2:shadow-utils-4.1.5.1-25.el7_6.1.x86_64                                                       167/344 
      Verifying  : nettle-2.7.1-8.el7.x86_64                                                                      168/344 
      Verifying  : taglib-1.8-7.20130218git.el7.x86_64                                                            169/344 
      Verifying  : 1:openssl-devel-1.0.2k-16.el7_6.1.x86_64                                                       170/344 
      Verifying  : lapack-3.4.2-8.el7.x86_64                                                                      171/344 
      Verifying  : libtool-ltdl-2.4.2-22.el7_3.x86_64                                                             172/344 
      Verifying  : python-backports-1.0-8.el7.x86_64                                                              173/344 
      Verifying  : python-matplotlib-1.2.0-15.el7.x86_64                                                          174/344 
      Verifying  : openssh-7.4p1-16.el7.x86_64                                                                    175/344 
      Verifying  : perl-File-Path-2.09-2.el7.noarch                                                               176/344 
      Verifying  : perl-Text-ParseWords-3.29-4.el7.noarch                                                         177/344 
      Verifying  : iso-codes-3.46-2.el7.noarch                                                                    178/344 
      Verifying  : libwayland-client-1.15.0-1.el7.x86_64                                                          179/344 
      Verifying  : lbzip2-2.5-1.el7.x86_64                                                                        180/344 
      Verifying  : 4:perl-Time-HiRes-1.9725-3.el7.x86_64                                                          181/344 
      Verifying  : m17n-lib-1.6.4-14.el7.x86_64                                                                   182/344 
      Verifying  : python-setuptools-0.9.8-7.el7.noarch                                                           183/344 
      Verifying  : krb5-devel-1.15.1-37.el7_6.x86_64                                                              184/344 
      Verifying  : liblockfile-1.08-17.el7.x86_64                                                                 185/344 
      Verifying  : 4:perl-libs-5.16.3-294.el7_6.x86_64                                                            186/344 
      Verifying  : libotf-0.9.13-4.el7.x86_64                                                                     187/344 
      Verifying  : adwaita-cursor-theme-3.28.0-1.el7.noarch                                                       188/344 
      Verifying  : libarchive-3.1.2-10.el7_2.x86_64                                                               189/344 
      Verifying  : ghostscript-fonts-5.50-32.el7.noarch                                                           190/344 
      Verifying  : libXmu-1.1.2-2.el7.x86_64                                                                      191/344 
      Verifying  : 2:texlive-base-2012-43.20130427_r30134.el7.noarch                                              192/344 
      Verifying  : 2:vim-common-7.4.160-6.el7_6.x86_64                                                            193/344 
      Verifying  : perl-Encode-2.51-7.el7.x86_64                                                                  194/344 
      Verifying  : libverto-devel-0.2.5-4.el7.x86_64                                                              195/344 
      Verifying  : libuser-0.60-9.el7.x86_64                                                                      196/344 
      Verifying  : libkadm5-1.15.1-37.el7_6.x86_64                                                                197/344 
      Verifying  : libxkbcommon-0.7.1-1.el7.x86_64                                                                198/344 
      Verifying  : libXfixes-5.0.3-1.el7.x86_64                                                                   199/344 
      Verifying  : libsndfile-1.0.25-10.el7.x86_64                                                                200/344 
      Verifying  : python-backports-ssl_match_hostname-3.5.0.1-1.el7.noarch                                       201/344 
      Verifying  : tcp_wrappers-libs-7.6-77.el7.x86_64                                                            202/344 
      Verifying  : libXcursor-1.1.15-1.el7.x86_64                                                                 203/344 
      Verifying  : lzo-2.06-8.el7.x86_64                                                                          204/344 
      Verifying  : m4-1.4.16-10.el7.x86_64                                                                        205/344 
      Verifying  : ImageMagick-6.7.8.9-16.el7_6.x86_64                                                            206/344 
      Verifying  : fontpackages-filesystem-1.44-8.el7.noarch                                                      207/344 
      Verifying  : gettext-libs-0.19.8.1-2.el7.x86_64                                                             208/344 
      Verifying  : passwd-0.79-4.el7.x86_64                                                                       209/344 
      Verifying  : avahi-libs-0.6.31-19.el7.x86_64                                                                210/344 
      Verifying  : libcroco-0.6.12-4.el7.x86_64                                                                   211/344 
      Verifying  : libXcomposite-0.4.4-4.1.el7.x86_64                                                             212/344 
      Verifying  : 2:texlive-kpathsea-svn28792.0-43.el7.noarch                                                    213/344 
      Verifying  : libpipeline-1.2.3-3.el7.x86_64                                                                 214/344 
      Verifying  : 1:dbus-libs-1.10.24-13.el7_6.x86_64                                                            215/344 
      Verifying  : libsmartcols-2.23.2-59.el7_6.1.x86_64                                                          216/344 
      Verifying  : pycairo-1.8.10-8.el7.x86_64                                                                    217/344 
      Verifying  : 2:texlive-kpathsea-lib-2012-43.20130427_r30134.el7.x86_64                                      218/344 
      Verifying  : hostname-3.13-3.el7.x86_64                                                                     219/344 
      Verifying  : libxshmfence-1.2-1.el7.x86_64                                                                  220/344 
      Verifying  : libSM-1.2.2-2.el7.x86_64                                                                       221/344 
      Verifying  : at-spi2-core-2.28.0-1.el7.x86_64                                                               222/344 
      Verifying  : blas-3.4.2-8.el7.x86_64                                                                        223/344 
      Verifying  : python-2.7.5-80.el7_6.x86_64                                                                   224/344 
      Verifying  : libXxf86vm-1.1.4-1.el7.x86_64                                                                  225/344 
      Verifying  : perl-constant-1.27-2.el7.noarch                                                                226/344 
      Verifying  : adwaita-icon-theme-3.28.0-1.el7.noarch                                                         227/344 
      Verifying  : 1:emacs-filesystem-24.3-22.el7.noarch                                                          228/344 
      Verifying  : 1:hardlink-1.0-19.el7.x86_64                                                                   229/344 
      Verifying  : procps-ng-3.3.10-23.el7.x86_64                                                                 230/344 
      Verifying  : gtk-update-icon-cache-3.22.30-3.el7.x86_64                                                     231/344 
      Verifying  : alsa-lib-1.1.6-2.el7.x86_64                                                                    232/344 
      Verifying  : 1:perl-Pod-Simple-3.28-4.el7.noarch                                                            233/344 
      Verifying  : 2:phonon-backend-gstreamer-4.6.3-3.el7.x86_64                                                  234/344 
      Verifying  : json-c-0.11-4.el7_0.x86_64                                                                     235/344 
      Verifying  : mesa-libEGL-18.0.5-4.el7_6.x86_64                                                              236/344 
      Verifying  : at-3.1.13-24.el7.x86_64                                                                        237/344 
      Verifying  : 1:perl-Error-0.17020-2.el7.noarch                                                              238/344 
      Verifying  : libX11-1.6.5-2.el7.x86_64                                                                      239/344 
      Verifying  : libv4l-0.9.5-4.el7.x86_64                                                                      240/344 
      Verifying  : perl-Scalar-List-Utils-1.27-248.el7.x86_64                                                     241/344 
      Verifying  : 2:vim-enhanced-7.4.160-6.el7_6.x86_64                                                          242/344 
      Verifying  : gsettings-desktop-schemas-3.28.0-2.el7.x86_64                                                  243/344 
      Verifying  : bison-3.0.4-2.el7.x86_64                                                                       244/344 
      Verifying  : wavpack-4.60.1-9.el7.x86_64                                                                    245/344 
      Verifying  : redhat-lsb-core-4.1-27.el7.x86_64                                                              246/344 
      Verifying  : 1:pkgconfig-0.27.1-4.el7.x86_64                                                                247/344 
      Verifying  : libblkid-2.23.2-59.el7_6.1.x86_64                                                              248/344 
      Verifying  : ilmbase-1.0.3-7.el7.x86_64                                                                     249/344 
      Verifying  : cryptsetup-libs-2.0.3-3.el7.x86_64                                                             250/344 
      Verifying  : libwmf-lite-0.2.8.4-41.el7_1.x86_64                                                            251/344 
      Verifying  : perl-TermReadKey-2.30-20.el7.x86_64                                                            252/344 
      Verifying  : which-2.20-7.el7.x86_64                                                                        253/344 
      Verifying  : gpm-libs-1.20.7-5.el7.x86_64                                                                   254/344 
      Verifying  : desktop-file-utils-0.23-1.el7.x86_64                                                           255/344 
      Verifying  : json-glib-1.4.2-2.el7.x86_64                                                                   256/344 
      Verifying  : perl-Socket-2.010-4.el7.x86_64                                                                 257/344 
      Verifying  : libxcb-1.13-1.el7.x86_64                                                                       258/344 
      Verifying  : git-1.8.3.1-20.el7.x86_64                                                                      259/344 
      Verifying  : libsepol-devel-2.5-10.el7.x86_64                                                               260/344 
      Verifying  : cairo-1.15.12-3.el7.x86_64                                                                     261/344 
      Verifying  : cracklib-dicts-2.9.0-11.el7.x86_64                                                             262/344 
      Verifying  : pcre-devel-8.32-17.el7.x86_64                                                                  263/344 
      Verifying  : libedit-3.0-12.20121213cvs.el7.x86_64                                                          264/344 
      Verifying  : 2:texlive-kpathsea-bin-svn27347.0-43.20130427_r30134.el7.x86_64                                265/344 
      Verifying  : libselinux-devel-2.5-14.1.el7.x86_64                                                           266/344 
      Verifying  : ustr-1.0.4-16.el7.x86_64                                                                       267/344 
      Verifying  : ghostscript-9.07-31.el7_6.11.x86_64                                                            268/344 
      Verifying  : trousers-0.3.14-2.el7.x86_64                                                                   269/344 
      Verifying  : giflib-4.1.6-9.el7.x86_64                                                                      270/344 
      Verifying  : speex-1.2-0.19.rc1.el7.x86_64                                                                  271/344 
      Verifying  : dbus-python-1.1.1-9.el7.x86_64                                                                 272/344 
      Verifying  : hwdata-0.252-9.1.el7.x86_64                                                                    273/344 
      Verifying  : pygtk2-2.24.0-9.el7.x86_64                                                                     274/344 
      Verifying  : libXtst-1.2.3-1.el7.x86_64                                                                     275/344 
      Verifying  : pulseaudio-libs-10.0-5.el7.x86_64                                                              276/344 
      Verifying  : lz4-1.7.5-2.el7.x86_64                                                                         277/344 
      Verifying  : 2:libogg-1.3.0-7.el7.x86_64                                                                    278/344 
      Verifying  : python-pillow-2.0.0-19.gitd1c6db8.el7.x86_64                                                   279/344 
      Verifying  : perl-Pod-Usage-1.63-3.el7.noarch                                                               280/344 
      Verifying  : gstreamer-plugins-good-0.10.31-13.el7.x86_64                                                   281/344 
      Verifying  : libsoup-2.62.2-2.el7.x86_64                                                                    282/344 
      Verifying  : graphite2-1.3.10-1.el7_3.x86_64                                                                283/344 
      Verifying  : ed-1.9-4.el7.x86_64                                                                            284/344 
      Verifying  : polkit-pkla-compat-0.1-4.el7.x86_64                                                            285/344 
      Verifying  : 7:device-mapper-libs-1.02.149-10.el7_6.8.x86_64                                                286/344 
      Verifying  : libpciaccess-0.14-1.el7.x86_64                                                                 287/344 
      Verifying  : libXv-1.0.11-1.el7.x86_64                                                                      288/344 
      Verifying  : 1:libglvnd-glx-1.0.1-0.8.git5baa1e5.el7.x86_64                                                 289/344 
      Verifying  : libunistring-0.9.3-9.el7.x86_64                                                                290/344 
      Verifying  : colord-libs-1.3.4-1.el7.x86_64                                                                 291/344 
      Verifying  : libjpeg-turbo-1.2.90-6.el7.x86_64                                                              292/344 
      Verifying  : hicolor-icon-theme-0.12-7.el7.noarch                                                           293/344 
      Verifying  : 1:perl-parent-0.225-244.el7.noarch                                                             294/344 
      Verifying  : graphviz-2.30.1-21.el7.x86_64                                                                  295/344 
      Verifying  : python-dateutil-1.5-7.el7.noarch                                                               296/344 
      Verifying  : qrencode-libs-3.4.1-3.el7.x86_64                                                               297/344 
      Verifying  : 1:valgrind-3.13.0-13.el7.x86_64                                                                298/344 
      Verifying  : cdparanoia-libs-10.2-17.el7.x86_64                                                             299/344 
      Verifying  : perl-Carp-1.26-244.el7.noarch                                                                  300/344 
      Verifying  : libvisual-0.4.0-16.el7.x86_64                                                                  301/344 
      Verifying  : elfutils-default-yama-scope-0.172-2.el7.noarch                                                 302/344 
      Verifying  : poppler-data-0.4.6-3.el7.noarch                                                                303/344 
      Verifying  : patch-2.7.1-10.el7_5.x86_64                                                                    304/344 
      Verifying  : libXdamage-1.1.4-4.1.el7.x86_64                                                                305/344 
      Verifying  : mailx-12.5-19.el7.x86_64                                                                       306/344 
      Verifying  : 7:device-mapper-1.02.149-10.el7_6.8.x86_64                                                     307/344 
      Verifying  : mesa-libglapi-18.0.5-4.el7_6.x86_64                                                            308/344 
      Verifying  : less-458-9.el7.x86_64                                                                          309/344 
      Verifying  : pexpect-2.3-11.el7.noarch                                                                      310/344 
      Verifying  : 2:tar-1.26-35.el7.x86_64                                                                       311/344 
      Verifying  : perl-PathTools-3.40-5.el7.x86_64                                                               312/344 
      Verifying  : libXt-1.1.5-3.el7.x86_64                                                                       313/344 
      Verifying  : libcom_err-devel-1.42.9-13.el7.x86_64                                                          314/344 
      Verifying  : libasyncns-0.8-7.el7.x86_64                                                                    315/344 
      Verifying  : kmod-libs-20-23.el7.x86_64                                                                     316/344 
      Verifying  : openpgm-5.2.122-2.el7.x86_64                                                                   317/344 
      Verifying  : libthai-0.1.14-9.el7.x86_64                                                                    318/344 
      Verifying  : mesa-libGL-18.0.5-4.el7_6.x86_64                                                               319/344 
      Verifying  : libXft-2.3.2-2.el7.x86_64                                                                      320/344 
      Verifying  : zeromq-4.1.4-6.el7.x86_64                                                                      321/344 
      Verifying  : man-db-2.6.3-11.el7.x86_64                                                                     322/344 
      Verifying  : 4:perl-macros-5.16.3-294.el7_6.x86_64                                                          323/344 
      Verifying  : libepoxy-1.5.2-1.el7.x86_64                                                                    324/344 
      Verifying  : libuuid-devel-2.23.2-59.el7_6.1.x86_64                                                         325/344 
      Verifying  : redhat-lsb-submod-security-4.1-27.el7.x86_64                                                   326/344 
      Verifying  : xz-5.2.2-1.el7.x86_64                                                                          327/344 
      Verifying  : dconf-0.28.0-4.el7.x86_64                                                                      328/344 
      Verifying  : dbus-glib-0.100-7.el7.x86_64                                                                   329/344 
      Verifying  : jbigkit-libs-2.0-11.el7.x86_64                                                                 330/344 
      Verifying  : libproxy-0.4.11-11.el7.x86_64                                                                  331/344 
      Verifying  : 1:cups-libs-1.6.3-35.el7.x86_64                                                                332/344 
      Verifying  : perl-Pod-Perldoc-3.20-4.el7.noarch                                                             333/344 
      Verifying  : bzip2-1.0.6-13.el7.x86_64                                                                      334/344 
      Verifying  : spax-1.5.2-13.el7.x86_64                                                                       335/344 
      Verifying  : ssmtp-2.64-14.el7.x86_64                                                                       336/344 
      Verifying  : libfontenc-1.1.3-3.el7.x86_64                                                                  337/344 
      Verifying  : libblkid-2.23.2-59.el7.x86_64                                                                  338/344 
      Verifying  : libmount-2.23.2-59.el7.x86_64                                                                  339/344 
      Verifying  : python-2.7.5-76.el7.x86_64                                                                     340/344 
      Verifying  : krb5-libs-1.15.1-34.el7.x86_64                                                                 341/344 
      Verifying  : libuuid-2.23.2-59.el7.x86_64                                                                   342/344 
      Verifying  : python-libs-2.7.5-76.el7.x86_64                                                                343/344 
      Verifying  : 1:openssl-libs-1.0.2k-16.el7.x86_64                                                            344/344 

    Installed:
      bison.x86_64 0:3.0.4-2.el7                                bzip2.x86_64 0:1.0.6-13.el7                              
      ccache.x86_64 0:3.3.4-1.el7                               cmake.x86_64 0:2.8.12.2-2.el7                            
      distcc.x86_64 0:3.2rc1-22.el7                             emacs.x86_64 1:24.3-22.el7                               
      git.x86_64 0:1.8.3.1-20.el7                               graphviz.x86_64 0:2.30.1-21.el7                          
      hostname.x86_64 0:3.13-3.el7                              jq.x86_64 0:1.5-1.el7                                    
      lbzip2.x86_64 0:2.5-1.el7                                 libuuid-devel.x86_64 0:2.23.2-59.el7_6.1                 
      make.x86_64 1:3.82-23.el7                                 numpy.x86_64 1:1.7.1-13.el7                              
      openssl-devel.x86_64 1:1.0.2k-16.el7_6.1                  pkgconfig.x86_64 1:0.27.1-4.el7                          
      python-devel.x86_64 0:2.7.5-80.el7_6                      python-ipython.noarch 0:3.2.1-1.el7                      
      python-matplotlib.x86_64 0:1.2.0-15.el7                   python2-pip.noarch 0:8.1.2-8.el7                         
      redhat-lsb-core.x86_64 0:4.1-27.el7                       tar.x86_64 2:1.26-35.el7                                 
      time.x86_64 0:1.7-45.el7                                  valgrind.x86_64 1:3.13.0-13.el7                          
      vim-enhanced.x86_64 2:7.4.160-6.el7_6                     which.x86_64 0:2.20-7.el7                                
      zlib-devel.x86_64 0:1.2.7-18.el7                         

    Dependency Installed:
      GConf2.x86_64 0:3.2.6-8.el7                                                                                         
      ImageMagick.x86_64 0:6.7.8.9-16.el7_6                                                                               
      OpenEXR-libs.x86_64 0:1.7.1-7.el7                                                                                   
      PyQt4.x86_64 0:4.10.1-13.el7                                                                                        
      SDL.x86_64 0:1.2.15-14.el7                                                                                          
      acl.x86_64 0:2.2.51-14.el7                                                                                          
      adwaita-cursor-theme.noarch 0:3.28.0-1.el7                                                                          
      adwaita-icon-theme.noarch 0:3.28.0-1.el7                                                                            
      agg.x86_64 0:2.5-18.el7                                                                                             
      alsa-lib.x86_64 0:1.1.6-2.el7                                                                                       
      at.x86_64 0:3.1.13-24.el7                                                                                           
      at-spi2-atk.x86_64 0:2.26.2-1.el7                                                                                   
      at-spi2-core.x86_64 0:2.28.0-1.el7                                                                                  
      atk.x86_64 0:2.28.1-1.el7                                                                                           
      atlas.x86_64 0:3.10.1-12.el7                                                                                        
      avahi-libs.x86_64 0:0.6.31-19.el7                                                                                   
      bc.x86_64 0:1.06.95-13.el7                                                                                          
      blas.x86_64 0:3.4.2-8.el7                                                                                           
      cairo.x86_64 0:1.15.12-3.el7                                                                                        
      cairo-gobject.x86_64 0:1.15.12-3.el7                                                                                
      cdparanoia-libs.x86_64 0:10.2-17.el7                                                                                
      colord-libs.x86_64 0:1.3.4-1.el7                                                                                    
      cracklib.x86_64 0:2.9.0-11.el7                                                                                      
      cracklib-dicts.x86_64 0:2.9.0-11.el7                                                                                
      cronie.x86_64 0:1.4.11-20.el7_6                                                                                     
      cronie-anacron.x86_64 0:1.4.11-20.el7_6                                                                             
      crontabs.noarch 0:1.11-6.20121102git.el7                                                                            
      cryptsetup-libs.x86_64 0:2.0.3-3.el7                                                                                
      cups-client.x86_64 1:1.6.3-35.el7                                                                                   
      cups-libs.x86_64 1:1.6.3-35.el7                                                                                     
      dbus.x86_64 1:1.10.24-13.el7_6                                                                                      
      dbus-glib.x86_64 0:0.100-7.el7                                                                                      
      dbus-libs.x86_64 1:1.10.24-13.el7_6                                                                                 
      dbus-python.x86_64 0:1.1.1-9.el7                                                                                    
      dconf.x86_64 0:0.28.0-4.el7                                                                                         
      dejavu-fonts-common.noarch 0:2.33-6.el7                                                                             
      dejavu-sans-fonts.noarch 0:2.33-6.el7                                                                               
      dejavu-sans-mono-fonts.noarch 0:2.33-6.el7                                                                          
      desktop-file-utils.x86_64 0:0.23-1.el7                                                                              
      device-mapper.x86_64 7:1.02.149-10.el7_6.8                                                                          
      device-mapper-libs.x86_64 7:1.02.149-10.el7_6.8                                                                     
      dracut.x86_64 0:033-554.el7                                                                                         
      ed.x86_64 0:1.9-4.el7                                                                                               
      elfutils-default-yama-scope.noarch 0:0.172-2.el7                                                                    
      elfutils-libs.x86_64 0:0.172-2.el7                                                                                  
      emacs-common.x86_64 1:24.3-22.el7                                                                                   
      emacs-filesystem.noarch 1:24.3-22.el7                                                                               
      file.x86_64 0:5.11-35.el7                                                                                           
      fipscheck.x86_64 0:1.4.1-6.el7                                                                                      
      fipscheck-lib.x86_64 0:1.4.1-6.el7                                                                                  
      flac-libs.x86_64 0:1.3.0-5.el7_1                                                                                    
      fontconfig.x86_64 0:2.13.0-4.3.el7                                                                                  
      fontpackages-filesystem.noarch 0:1.44-8.el7                                                                         
      freetype.x86_64 0:2.8-12.el7_6.1                                                                                    
      fribidi.x86_64 0:1.0.2-1.el7                                                                                        
      gd.x86_64 0:2.0.35-26.el7                                                                                           
      gdk-pixbuf2.x86_64 0:2.36.12-3.el7                                                                                  
      gettext.x86_64 0:0.19.8.1-2.el7                                                                                     
      gettext-libs.x86_64 0:0.19.8.1-2.el7                                                                                
      ghostscript.x86_64 0:9.07-31.el7_6.11                                                                               
      ghostscript-fonts.noarch 0:5.50-32.el7                                                                              
      giflib.x86_64 0:4.1.6-9.el7                                                                                         
      glib-networking.x86_64 0:2.56.1-1.el7                                                                               
      gnutls.x86_64 0:3.3.29-9.el7_6                                                                                      
      gpm-libs.x86_64 0:1.20.7-5.el7                                                                                      
      graphite2.x86_64 0:1.3.10-1.el7_3                                                                                   
      groff-base.x86_64 0:1.22.2-8.el7                                                                                    
      gsettings-desktop-schemas.x86_64 0:3.28.0-2.el7                                                                     
      gsm.x86_64 0:1.0.13-11.el7                                                                                          
      gstreamer.x86_64 0:0.10.36-7.el7                                                                                    
      gstreamer-plugins-base.x86_64 0:0.10.36-10.el7                                                                      
      gstreamer-plugins-good.x86_64 0:0.10.31-13.el7                                                                      
      gstreamer-tools.x86_64 0:0.10.36-7.el7                                                                              
      gtk-update-icon-cache.x86_64 0:3.22.30-3.el7                                                                        
      gtk2.x86_64 0:2.24.31-1.el7                                                                                         
      gtk3.x86_64 0:3.22.30-3.el7                                                                                         
      gzip.x86_64 0:1.5-10.el7                                                                                            
      hardlink.x86_64 1:1.0-19.el7                                                                                        
      harfbuzz.x86_64 0:1.7.5-2.el7                                                                                       
      hicolor-icon-theme.noarch 0:0.12-7.el7                                                                              
      hwdata.x86_64 0:0.252-9.1.el7                                                                                       
      ilmbase.x86_64 0:1.0.3-7.el7                                                                                        
      iso-codes.noarch 0:3.46-2.el7                                                                                       
      jasper-libs.x86_64 0:1.900.1-33.el7                                                                                 
      jbigkit-libs.x86_64 0:2.0-11.el7                                                                                    
      json-c.x86_64 0:0.11-4.el7_0                                                                                        
      json-glib.x86_64 0:1.4.2-2.el7                                                                                      
      kde-filesystem.x86_64 0:4-47.el7                                                                                    
      keyutils-libs-devel.x86_64 0:1.5.8-3.el7                                                                            
      kmod.x86_64 0:20-23.el7                                                                                             
      kmod-libs.x86_64 0:20-23.el7                                                                                        
      kpartx.x86_64 0:0.4.9-123.el7                                                                                       
      krb5-devel.x86_64 0:1.15.1-37.el7_6                                                                                 
      lapack.x86_64 0:3.4.2-8.el7                                                                                         
      lcms2.x86_64 0:2.6-3.el7                                                                                            
      less.x86_64 0:458-9.el7                                                                                             
      libICE.x86_64 0:1.0.9-9.el7                                                                                         
      libSM.x86_64 0:1.2.2-2.el7                                                                                          
      libX11.x86_64 0:1.6.5-2.el7                                                                                         
      libX11-common.noarch 0:1.6.5-2.el7                                                                                  
      libXau.x86_64 0:1.0.8-2.1.el7                                                                                       
      libXaw.x86_64 0:1.0.13-4.el7                                                                                        
      libXcomposite.x86_64 0:0.4.4-4.1.el7                                                                                
      libXcursor.x86_64 0:1.1.15-1.el7                                                                                    
      libXdamage.x86_64 0:1.1.4-4.1.el7                                                                                   
      libXext.x86_64 0:1.3.3-3.el7                                                                                        
      libXfixes.x86_64 0:5.0.3-1.el7                                                                                      
      libXft.x86_64 0:2.3.2-2.el7                                                                                         
      libXi.x86_64 0:1.7.9-1.el7                                                                                          
      libXinerama.x86_64 0:1.1.3-2.1.el7                                                                                  
      libXmu.x86_64 0:1.1.2-2.el7                                                                                         
      libXpm.x86_64 0:3.5.12-1.el7                                                                                        
      libXrandr.x86_64 0:1.5.1-2.el7                                                                                      
      libXrender.x86_64 0:0.9.10-1.el7                                                                                    
      libXt.x86_64 0:1.1.5-3.el7                                                                                          
      libXtst.x86_64 0:1.2.3-1.el7                                                                                        
      libXv.x86_64 0:1.0.11-1.el7                                                                                         
      libXxf86vm.x86_64 0:1.1.4-1.el7                                                                                     
      libarchive.x86_64 0:3.1.2-10.el7_2                                                                                  
      libasyncns.x86_64 0:0.8-7.el7                                                                                       
      libavc1394.x86_64 0:0.5.3-14.el7                                                                                    
      libcom_err-devel.x86_64 0:1.42.9-13.el7                                                                             
      libcroco.x86_64 0:0.6.12-4.el7                                                                                      
      libdrm.x86_64 0:2.4.91-3.el7                                                                                        
      libdv.x86_64 0:1.0.0-17.el7                                                                                         
      libedit.x86_64 0:3.0-12.20121213cvs.el7                                                                             
      libepoxy.x86_64 0:1.5.2-1.el7                                                                                       
      libfontenc.x86_64 0:1.1.3-3.el7                                                                                     
      libgfortran.x86_64 0:4.8.5-36.el7_6.2                                                                               
      libglvnd.x86_64 1:1.0.1-0.8.git5baa1e5.el7                                                                          
      libglvnd-egl.x86_64 1:1.0.1-0.8.git5baa1e5.el7                                                                      
      libglvnd-glx.x86_64 1:1.0.1-0.8.git5baa1e5.el7                                                                      
      libgusb.x86_64 0:0.2.9-1.el7                                                                                        
      libiec61883.x86_64 0:1.2.0-10.el7                                                                                   
      libjpeg-turbo.x86_64 0:1.2.90-6.el7                                                                                 
      libkadm5.x86_64 0:1.15.1-37.el7_6                                                                                   
      liblockfile.x86_64 0:1.08-17.el7                                                                                    
      libmng.x86_64 0:1.0.10-14.el7                                                                                       
      libmodman.x86_64 0:2.0.1-8.el7                                                                                      
      libogg.x86_64 2:1.3.0-7.el7                                                                                         
      libotf.x86_64 0:0.9.13-4.el7                                                                                        
      libpciaccess.x86_64 0:0.14-1.el7                                                                                    
      libpipeline.x86_64 0:1.2.3-3.el7                                                                                    
      libpng.x86_64 2:1.5.13-7.el7_2                                                                                      
      libproxy.x86_64 0:0.4.11-11.el7                                                                                     
      libpwquality.x86_64 0:1.2.3-5.el7                                                                                   
      libquadmath.x86_64 0:4.8.5-36.el7_6.2                                                                               
      libraw1394.x86_64 0:2.1.0-2.el7                                                                                     
      librsvg2.x86_64 0:2.40.20-1.el7                                                                                     
      libselinux-devel.x86_64 0:2.5-14.1.el7                                                                              
      libsemanage.x86_64 0:2.5-14.el7                                                                                     
      libsepol-devel.x86_64 0:2.5-10.el7                                                                                  
      libshout.x86_64 0:2.2.2-11.el7                                                                                      
      libsmartcols.x86_64 0:2.23.2-59.el7_6.1                                                                             
      libsndfile.x86_64 0:1.0.25-10.el7                                                                                   
      libsodium.x86_64 0:1.0.18-1.el7                                                                                     
      libsoup.x86_64 0:2.62.2-2.el7                                                                                       
      libthai.x86_64 0:0.1.14-9.el7                                                                                       
      libtheora.x86_64 1:1.1.1-8.el7                                                                                      
      libtiff.x86_64 0:4.0.3-27.el7_3                                                                                     
      libtool-ltdl.x86_64 0:2.4.2-22.el7_3                                                                                
      libunistring.x86_64 0:0.9.3-9.el7                                                                                   
      libusbx.x86_64 0:1.0.21-1.el7                                                                                       
      libuser.x86_64 0:0.60-9.el7                                                                                         
      libutempter.x86_64 0:1.1.6-4.el7                                                                                    
      libv4l.x86_64 0:0.9.5-4.el7                                                                                         
      libverto-devel.x86_64 0:0.2.5-4.el7                                                                                 
      libvisual.x86_64 0:0.4.0-16.el7                                                                                     
      libvorbis.x86_64 1:1.3.3-8.el7.1                                                                                    
      libwayland-client.x86_64 0:1.15.0-1.el7                                                                             
      libwayland-cursor.x86_64 0:1.15.0-1.el7                                                                             
      libwayland-egl.x86_64 0:1.15.0-1.el7                                                                                
      libwayland-server.x86_64 0:1.15.0-1.el7                                                                             
      libwebp.x86_64 0:0.3.0-7.el7                                                                                        
      libwmf-lite.x86_64 0:0.2.8.4-41.el7_1                                                                               
      libxcb.x86_64 0:1.13-1.el7                                                                                          
      libxkbcommon.x86_64 0:0.7.1-1.el7                                                                                   
      libxshmfence.x86_64 0:1.2-1.el7                                                                                     
      lz4.x86_64 0:1.7.5-2.el7                                                                                            
      lzo.x86_64 0:2.06-8.el7                                                                                             
      m17n-db.noarch 0:1.6.4-4.el7                                                                                        
      m17n-lib.x86_64 0:1.6.4-14.el7                                                                                      
      m4.x86_64 0:1.4.16-10.el7                                                                                           
      mailx.x86_64 0:12.5-19.el7                                                                                          
      man-db.x86_64 0:2.6.3-11.el7                                                                                        
      mesa-libEGL.x86_64 0:18.0.5-4.el7_6                                                                                 
      mesa-libGL.x86_64 0:18.0.5-4.el7_6                                                                                  
      mesa-libgbm.x86_64 0:18.0.5-4.el7_6                                                                                 
      mesa-libglapi.x86_64 0:18.0.5-4.el7_6                                                                               
      mozjs17.x86_64 0:17.0.0-20.el7                                                                                      
      nettle.x86_64 0:2.7.1-8.el7                                                                                         
      oniguruma.x86_64 0:5.9.5-3.el7                                                                                      
      openpgm.x86_64 0:5.2.122-2.el7                                                                                      
      openssh.x86_64 0:7.4p1-16.el7                                                                                       
      openssh-clients.x86_64 0:7.4p1-16.el7                                                                               
      orc.x86_64 0:0.4.26-1.el7                                                                                           
      pam.x86_64 0:1.1.8-22.el7                                                                                           
      pango.x86_64 0:1.42.4-2.el7_6                                                                                       
      passwd.x86_64 0:0.79-4.el7                                                                                          
      patch.x86_64 0:2.7.1-10.el7_5                                                                                       
      pciutils.x86_64 0:3.5.1-3.el7                                                                                       
      pciutils-libs.x86_64 0:3.5.1-3.el7                                                                                  
      pcre-devel.x86_64 0:8.32-17.el7                                                                                     
      perl.x86_64 4:5.16.3-294.el7_6                                                                                      
      perl-Carp.noarch 0:1.26-244.el7                                                                                     
      perl-Encode.x86_64 0:2.51-7.el7                                                                                     
      perl-Error.noarch 1:0.17020-2.el7                                                                                   
      perl-Exporter.noarch 0:5.68-3.el7                                                                                   
      perl-File-Path.noarch 0:2.09-2.el7                                                                                  
      perl-File-Temp.noarch 0:0.23.01-3.el7                                                                               
      perl-Filter.x86_64 0:1.49-3.el7                                                                                     
      perl-Getopt-Long.noarch 0:2.40-3.el7                                                                                
      perl-Git.noarch 0:1.8.3.1-20.el7                                                                                    
      perl-HTTP-Tiny.noarch 0:0.033-3.el7                                                                                 
      perl-PathTools.x86_64 0:3.40-5.el7                                                                                  
      perl-Pod-Escapes.noarch 1:1.04-294.el7_6                                                                            
      perl-Pod-Perldoc.noarch 0:3.20-4.el7                                                                                
      perl-Pod-Simple.noarch 1:3.28-4.el7                                                                                 
      perl-Pod-Usage.noarch 0:1.63-3.el7                                                                                  
      perl-Scalar-List-Utils.x86_64 0:1.27-248.el7                                                                        
      perl-Socket.x86_64 0:2.010-4.el7                                                                                    
      perl-Storable.x86_64 0:2.45-3.el7                                                                                   
      perl-TermReadKey.x86_64 0:2.30-20.el7                                                                               
      perl-Text-ParseWords.noarch 0:3.29-4.el7                                                                            
      perl-Time-HiRes.x86_64 4:1.9725-3.el7                                                                               
      perl-Time-Local.noarch 0:1.2300-2.el7                                                                               
      perl-constant.noarch 0:1.27-2.el7                                                                                   
      perl-libs.x86_64 4:5.16.3-294.el7_6                                                                                 
      perl-macros.x86_64 4:5.16.3-294.el7_6                                                                               
      perl-parent.noarch 1:0.225-244.el7                                                                                  
      perl-podlators.noarch 0:2.5.1-3.el7                                                                                 
      perl-threads.x86_64 0:1.87-4.el7                                                                                    
      perl-threads-shared.x86_64 0:1.43-6.el7                                                                             
      pexpect.noarch 0:2.3-11.el7                                                                                         
      phonon.x86_64 0:4.6.0-10.el7                                                                                        
      phonon-backend-gstreamer.x86_64 2:4.6.3-3.el7                                                                       
      pixman.x86_64 0:0.34.0-1.el7                                                                                        
      polkit.x86_64 0:0.112-18.el7_6.1                                                                                    
      polkit-pkla-compat.x86_64 0:0.1-4.el7                                                                               
      poppler-data.noarch 0:0.4.6-3.el7                                                                                   
      procps-ng.x86_64 0:3.3.10-23.el7                                                                                    
      psmisc.x86_64 0:22.20-15.el7                                                                                        
      pulseaudio-libs.x86_64 0:10.0-5.el7                                                                                 
      pulseaudio-libs-glib2.x86_64 0:10.0-5.el7                                                                           
      pycairo.x86_64 0:1.8.10-8.el7                                                                                       
      pygobject2.x86_64 0:2.28.6-11.el7                                                                                   
      pygtk2.x86_64 0:2.24.0-9.el7                                                                                        
      pyparsing.noarch 0:1.5.6-9.el7                                                                                      
      python-backports.x86_64 0:1.0-8.el7                                                                                 
      python-backports-ssl_match_hostname.noarch 0:3.5.0.1-1.el7                                                          
      python-dateutil.noarch 0:1.5-7.el7                                                                                  
      python-decorator.noarch 0:3.4.0-3.el7                                                                               
      python-ipaddress.noarch 0:1.0.16-2.el7                                                                              
      python-ipython-console.noarch 0:3.2.1-1.el7                                                                         
      python-ipython-gui.noarch 0:3.2.1-1.el7                                                                             
      python-mistune.x86_64 0:0.8.3-1.el7                                                                                 
      python-nose.noarch 0:1.3.7-1.el7                                                                                    
      python-path.noarch 0:5.2-1.el7                                                                                      
      python-pillow.x86_64 0:2.0.0-19.gitd1c6db8.el7                                                                      
      python-pygments.noarch 0:1.4-10.el7                                                                                 
      python-repoze-lru.noarch 0:0.4-3.el7                                                                                
      python-setuptools.noarch 0:0.9.8-7.el7                                                                              
      python-simplegeneric.noarch 0:0.8-7.el7                                                                             
      python2-jsonschema.noarch 0:2.5.1-4.el7                                                                             
      python2-zmq.x86_64 0:14.7.0-8.el7                                                                                   
      pytz.noarch 0:2016.10-2.el7                                                                                         
      qrencode-libs.x86_64 0:3.4.1-3.el7                                                                                  
      qt.x86_64 1:4.8.7-3.el7_6                                                                                           
      qt-settings.noarch 0:19-23.8.el7                                                                                    
      qt-x11.x86_64 1:4.8.7-3.el7_6                                                                                       
      redhat-lsb-submod-security.x86_64 0:4.1-27.el7                                                                      
      rest.x86_64 0:0.8.1-2.el7                                                                                           
      rsync.x86_64 0:3.1.2-6.el7_6.1                                                                                      
      shadow-utils.x86_64 2:4.1.5.1-25.el7_6.1                                                                            
      sip.x86_64 0:4.14.6-4.el7                                                                                           
      spax.x86_64 0:1.5.2-13.el7                                                                                          
      speex.x86_64 0:1.2-0.19.rc1.el7                                                                                     
      ssmtp.x86_64 0:2.64-14.el7                                                                                          
      stix-fonts.noarch 0:1.1.0-5.el7                                                                                     
      systemd.x86_64 0:219-62.el7_6.7                                                                                     
      systemd-libs.x86_64 0:219-62.el7_6.7                                                                                
      sysvinit-tools.x86_64 0:2.88-14.dsf.el7                                                                             
      t1lib.x86_64 0:5.1.2-14.el7                                                                                         
      taglib.x86_64 0:1.8-7.20130218git.el7                                                                               
      tcp_wrappers-libs.x86_64 0:7.6-77.el7                                                                               
      texlive-base.noarch 2:2012-43.20130427_r30134.el7                                                                   
      texlive-dvipng.noarch 2:svn26689.1.14-43.el7                                                                        
      texlive-dvipng-bin.x86_64 2:svn26509.0-43.20130427_r30134.el7                                                       
      texlive-kpathsea.noarch 2:svn28792.0-43.el7                                                                         
      texlive-kpathsea-bin.x86_64 2:svn27347.0-43.20130427_r30134.el7                                                     
      texlive-kpathsea-lib.x86_64 2:2012-43.20130427_r30134.el7                                                           
      trousers.x86_64 0:0.3.14-2.el7                                                                                      
      urw-fonts.noarch 0:2.4-16.el7                                                                                       
      ustr.x86_64 0:1.0.4-16.el7                                                                                          
      util-linux.x86_64 0:2.23.2-59.el7_6.1                                                                               
      vim-common.x86_64 2:7.4.160-6.el7_6                                                                                 
      vim-filesystem.x86_64 2:7.4.160-6.el7_6                                                                             
      wavpack.x86_64 0:4.60.1-9.el7                                                                                       
      xkeyboard-config.noarch 0:2.24-1.el7                                                                                
      xml-common.noarch 0:0.6.3-39.el7                                                                                    
      xorg-x11-font-utils.x86_64 1:7.5-21.el7                                                                             
      xz.x86_64 0:5.2.2-1.el7                                                                                             
      zeromq.x86_64 0:4.1.4-6.el7                                                                                         

    Updated:
      libuuid.x86_64 0:2.23.2-59.el7_6.1                          python.x86_64 0:2.7.5-80.el7_6                         

    Dependency Updated:
      krb5-libs.x86_64 0:1.15.1-37.el7_6       libblkid.x86_64 0:2.23.2-59.el7_6.1  libmount.x86_64 0:2.23.2-59.el7_6.1 
      openssl-libs.x86_64 1:1.0.2k-16.el7_6.1  python-libs.x86_64 0:2.7.5-80.el7_6 

    Complete!
    + yum -y install http://ftp.scientificlinux.org/linux/scientific/7x/contexts/fermilab/x86_64/yum-conf-context-fermilab-1.0-6.el7.noarch.rpm
    yum-conf-context-fermilab-1.0-6.el7.noarch.rpm                                                 | 7.9 kB  00:00:00     
    Examining /var/tmp/yum-root-QIo1TO/yum-conf-context-fermilab-1.0-6.el7.noarch.rpm: yum-conf-context-fermilab-1.0-6.el7.noarch
    Marking /var/tmp/yum-root-QIo1TO/yum-conf-context-fermilab-1.0-6.el7.noarch.rpm to be installed
    Resolving Dependencies
    --> Running transaction check
    ---> Package yum-conf-context-fermilab.noarch 0:1.0-6.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                         Arch         Version         Repository                                         Size
    ======================================================================================================================
    Installing:
     yum-conf-context-fermilab       noarch       1.0-6.el7       /yum-conf-context-fermilab-1.0-6.el7.noarch       6.4 k

    Transaction Summary
    ======================================================================================================================
    Install  1 Package

    Total size: 6.4 k
    Installed size: 6.4 k
    Downloading packages:
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : yum-conf-context-fermilab-1.0-6.el7.noarch                                                         1/1 
      Verifying  : yum-conf-context-fermilab-1.0-6.el7.noarch                                                         1/1 

    Installed:
      yum-conf-context-fermilab.noarch 0:1.0-6.el7                                                                        

    Complete!
    + sleep 2
    + yum -y upgrade
    Resolving Dependencies
    --> Running transaction check
    ---> Package SL_gdm_no_user_list.noarch 0:1.0-3.sl7 will be installed
    ---> Package fermilab-base_kerberos.noarch 0:1.0-2.el7 will be installed
    --> Processing Dependency: krb5-workstation for package: fermilab-base_kerberos-1.0-2.el7.noarch
    --> Processing Dependency: fermilab-util_k5push for package: fermilab-base_kerberos-1.0-2.el7.noarch
    --> Processing Dependency: fermilab-util_makehostkeys for package: fermilab-base_kerberos-1.0-2.el7.noarch
    ---> Package fermilab-base_on-site.noarch 0:1.0-3 will be installed
    ---> Package fermilab-conf_apache-no-browsable-directory.noarch 0:1.2-3 will be installed
    --> Processing Dependency: augeas >= 0.9.0-5 for package: fermilab-conf_apache-no-browsable-directory-1.2-3.noarch
    --> Processing Dependency: policycoreutils for package: fermilab-conf_apache-no-browsable-directory-1.2-3.noarch
    ---> Package fermilab-conf_apache-use-syslog.noarch 0:1.1-3.1 will be installed
    --> Processing Dependency: rsyslog for package: fermilab-conf_apache-use-syslog-1.1-3.1.noarch
    --> Processing Dependency: rsyslog for package: fermilab-conf_apache-use-syslog-1.1-3.1.noarch
    ---> Package fermilab-conf_ca-certs.noarch 0:2019.01-2.el7 will be installed
    ---> Package fermilab-conf_doe-banner-console.noarch 0:1.0-4 will be installed
    ---> Package fermilab-conf_doe-banner-login-screen.noarch 0:1.0-3 will be installed
    ---> Package fermilab-conf_email-gateway.noarch 0:1.1-3 will be installed
    ---> Package fermilab-conf_kerberos.noarch 0:5.3-1.6.1 will be installed
    ---> Package fermilab-conf_kerberos-local-passwords.noarch 0:1.0-2.1 will be installed
    --> Processing Dependency: authconfig for package: fermilab-conf_kerberos-local-passwords-1.0-2.1.noarch
    --> Processing Dependency: pam_krb5 for package: fermilab-conf_kerberos-local-passwords-1.0-2.1.noarch
    ---> Package fermilab-conf_screenlock.noarch 0:1.0-2 will be installed
    ---> Package fermilab-conf_ssh-client.noarch 0:1.0-3 will be installed
    ---> Package fermilab-conf_ssh-server.noarch 0:1.0-4.1 will be installed
    --> Processing Dependency: xorg-x11-xauth for package: fermilab-conf_ssh-server-1.0-4.1.noarch
    ---> Package fermilab-conf_system-logger.noarch 0:1.1-5.1 will be installed
    ---> Package fermilab-conf_tcp-wrappers.noarch 0:1.0-3 will be installed
    --> Processing Dependency: tcp_wrappers for package: fermilab-conf_tcp-wrappers-1.0-3.noarch
    ---> Package fermilab-conf_timesync.noarch 0:1.0-3 will be installed
    ---> Package fermilab-util_ocsinventory.noarch 0:0.9.9-26 will be installed
    --> Processing Dependency: iproute for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: iputils for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: net-tools for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl(Compress::Zlib) for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl(Digest::MD5) for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl(LWP::UserAgent) for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl(XML::Simple) for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-Compress-Zlib for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-HTML-Parser for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-HTML-Tagset for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-URI for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-XML-Parser for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-XML-Simple for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    --> Processing Dependency: perl-libwww-perl for package: fermilab-util_ocsinventory-0.9.9-26.noarch
    ---> Package glib2.x86_64 0:2.56.1-2.el7 will be updated
    ---> Package glib2.x86_64 0:2.56.1-4.el7_6 will be an update
    ---> Package libssh2.x86_64 0:1.4.3-12.el7 will be updated
    ---> Package libssh2.x86_64 0:1.4.3-12.el7_6.2 will be an update
    ---> Package nss.x86_64 0:3.36.0-7.el7_5 will be updated
    ---> Package nss.x86_64 0:3.36.0-7.1.el7_6 will be an update
    ---> Package nss-pem.x86_64 0:1.0.3-5.el7 will be updated
    ---> Package nss-pem.x86_64 0:1.0.3-5.el7_6.1 will be an update
    ---> Package nss-sysinit.x86_64 0:3.36.0-7.el7_5 will be updated
    ---> Package nss-sysinit.x86_64 0:3.36.0-7.1.el7_6 will be an update
    ---> Package nss-tools.x86_64 0:3.36.0-7.el7_5 will be updated
    ---> Package nss-tools.x86_64 0:3.36.0-7.1.el7_6 will be an update
    ---> Package nss-util.x86_64 0:3.36.0-1.el7_5 will be updated
    ---> Package nss-util.x86_64 0:3.36.0-1.1.el7_6 will be an update
    ---> Package openldap.x86_64 0:2.4.44-20.el7 will be updated
    ---> Package openldap.x86_64 0:2.4.44-21.el7_6 will be an update
    ---> Package tzdata.noarch 0:2018f-2.el7 will be updated
    ---> Package tzdata.noarch 0:2019b-1.el7 will be an update
    ---> Package yum-cron.noarch 0:3.4.3-161.sl7 will be installed
    --> Running transaction check
    ---> Package augeas.x86_64 0:1.4.0-6.el7_6.1 will be installed
    --> Processing Dependency: augeas-libs = 1.4.0-6.el7_6.1 for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libaugeas.so.0(AUGEAS_0.1.0)(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libaugeas.so.0(AUGEAS_0.10.0)(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libaugeas.so.0(AUGEAS_0.14.0)(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libaugeas.so.0(AUGEAS_0.8.0)(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libfa.so.1(FA_1.0.0)(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libaugeas.so.0()(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    --> Processing Dependency: libfa.so.1()(64bit) for package: augeas-1.4.0-6.el7_6.1.x86_64
    ---> Package authconfig.x86_64 0:6.2.8-30.el7 will be installed
    --> Processing Dependency: /usr/bin/openssl for package: authconfig-6.2.8-30.el7.x86_64
    --> Processing Dependency: newt-python for package: authconfig-6.2.8-30.el7.x86_64
    ---> Package fermilab-util_k5push.noarch 0:1.0-3 will be installed
    ---> Package fermilab-util_makehostkeys.noarch 0:1.0-4 will be installed
    ---> Package iproute.x86_64 0:4.11.0-14.el7_6.2 will be installed
    --> Processing Dependency: libmnl.so.0(LIBMNL_1.0)(64bit) for package: iproute-4.11.0-14.el7_6.2.x86_64
    --> Processing Dependency: libmnl.so.0()(64bit) for package: iproute-4.11.0-14.el7_6.2.x86_64
    --> Processing Dependency: libxtables.so.10()(64bit) for package: iproute-4.11.0-14.el7_6.2.x86_64
    ---> Package iputils.x86_64 0:20160308-10.el7 will be installed
    ---> Package krb5-workstation.x86_64 0:1.15.1-37.el7_6 will be installed
    --> Processing Dependency: libss.so.2()(64bit) for package: krb5-workstation-1.15.1-37.el7_6.x86_64
    ---> Package net-tools.x86_64 0:2.0-0.24.20131004git.el7 will be installed
    ---> Package pam_krb5.x86_64 0:2.4.8-6.el7 will be installed
    ---> Package perl-Digest-MD5.x86_64 0:2.52-3.el7 will be installed
    --> Processing Dependency: perl(Digest::base) >= 1.00 for package: perl-Digest-MD5-2.52-3.el7.x86_64
    ---> Package perl-HTML-Parser.x86_64 0:3.71-4.el7 will be installed
    --> Processing Dependency: perl(HTTP::Headers) for package: perl-HTML-Parser-3.71-4.el7.x86_64
    ---> Package perl-HTML-Tagset.noarch 0:3.20-15.el7 will be installed
    ---> Package perl-IO-Compress.noarch 0:2.061-2.el7 will be installed
    --> Processing Dependency: perl(Compress::Raw::Bzip2) >= 2.061 for package: perl-IO-Compress-2.061-2.el7.noarch
    --> Processing Dependency: perl(Compress::Raw::Zlib) >= 2.061 for package: perl-IO-Compress-2.061-2.el7.noarch
    ---> Package perl-URI.noarch 0:1.60-9.el7 will be installed
    --> Processing Dependency: perl(Business::ISBN) for package: perl-URI-1.60-9.el7.noarch
    --> Processing Dependency: perl(Data::Dumper) for package: perl-URI-1.60-9.el7.noarch
    ---> Package perl-XML-Parser.x86_64 0:2.41-10.el7 will be installed
    ---> Package perl-XML-Simple.noarch 0:2.20-5.el7 will be installed
    --> Processing Dependency: perl(XML::NamespaceSupport) for package: perl-XML-Simple-2.20-5.el7.noarch
    --> Processing Dependency: perl(XML::SAX) for package: perl-XML-Simple-2.20-5.el7.noarch
    ---> Package perl-libwww-perl.noarch 0:6.05-2.el7 will be installed
    --> Processing Dependency: perl(File::Listing) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(HTTP::Cookies) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(HTTP::Daemon) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(HTTP::Date) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(HTTP::Negotiate) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(LWP::MediaTypes) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(Net::HTTP) >= 6.04 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(WWW::RobotRules) >= 6 for package: perl-libwww-perl-6.05-2.el7.noarch
    --> Processing Dependency: perl(Encode::Locale) for package: perl-libwww-perl-6.05-2.el7.noarch
    ---> Package policycoreutils.x86_64 0:2.5-29.el7_6.1 will be installed
    --> Processing Dependency: libselinux-utils >= 2.5-14 for package: policycoreutils-2.5-29.el7_6.1.x86_64
    ---> Package rsyslog.x86_64 0:8.24.0-34.el7 will be installed
    --> Processing Dependency: libestr >= 0.1.9 for package: rsyslog-8.24.0-34.el7.x86_64
    --> Processing Dependency: logrotate >= 3.5.2 for package: rsyslog-8.24.0-34.el7.x86_64
    --> Processing Dependency: libestr.so.0()(64bit) for package: rsyslog-8.24.0-34.el7.x86_64
    --> Processing Dependency: libfastjson.so.4()(64bit) for package: rsyslog-8.24.0-34.el7.x86_64
    ---> Package tcp_wrappers.x86_64 0:7.6-77.el7 will be installed
    ---> Package xorg-x11-xauth.x86_64 1:1.0.9-1.el7 will be installed
    --> Running transaction check
    ---> Package augeas-libs.x86_64 0:1.4.0-6.el7_6.1 will be installed
    ---> Package iptables.x86_64 0:1.4.21-28.el7 will be installed
    --> Processing Dependency: libnetfilter_conntrack.so.3()(64bit) for package: iptables-1.4.21-28.el7.x86_64
    --> Processing Dependency: libnfnetlink.so.0()(64bit) for package: iptables-1.4.21-28.el7.x86_64
    ---> Package libestr.x86_64 0:0.1.9-2.el7 will be installed
    ---> Package libfastjson.x86_64 0:0.99.4-3.el7 will be installed
    ---> Package libmnl.x86_64 0:1.0.3-7.el7 will be installed
    ---> Package libselinux-utils.x86_64 0:2.5-14.1.el7 will be installed
    ---> Package libss.x86_64 0:1.42.9-13.el7 will be installed
    ---> Package logrotate.x86_64 0:3.8.6-17.el7 will be installed
    ---> Package newt-python.x86_64 0:0.52.15-4.el7 will be installed
    --> Processing Dependency: newt(x86-64) = 0.52.15-4.el7 for package: newt-python-0.52.15-4.el7.x86_64
    --> Processing Dependency: libnewt.so.0.52(NEWT_0.52)(64bit) for package: newt-python-0.52.15-4.el7.x86_64
    --> Processing Dependency: libnewt.so.0.52(NEWT_0.52.13)(64bit) for package: newt-python-0.52.15-4.el7.x86_64
    --> Processing Dependency: libnewt.so.0.52(NEWT_0.52.6)(64bit) for package: newt-python-0.52.15-4.el7.x86_64
    --> Processing Dependency: libnewt.so.0.52()(64bit) for package: newt-python-0.52.15-4.el7.x86_64
    --> Processing Dependency: libslang.so.2()(64bit) for package: newt-python-0.52.15-4.el7.x86_64
    ---> Package openssl.x86_64 1:1.0.2k-16.el7_6.1 will be installed
    ---> Package perl-Business-ISBN.noarch 0:2.06-2.el7 will be installed
    --> Processing Dependency: perl(Business::ISBN::Data) >= 20120719.001 for package: perl-Business-ISBN-2.06-2.el7.noarch
    ---> Package perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7 will be installed
    ---> Package perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7 will be installed
    ---> Package perl-Data-Dumper.x86_64 0:2.145-3.el7 will be installed
    ---> Package perl-Digest.noarch 0:1.17-245.el7 will be installed
    ---> Package perl-Encode-Locale.noarch 0:1.03-5.el7 will be installed
    ---> Package perl-File-Listing.noarch 0:6.04-7.el7 will be installed
    ---> Package perl-HTTP-Cookies.noarch 0:6.01-5.el7 will be installed
    ---> Package perl-HTTP-Daemon.noarch 0:6.01-8.el7 will be installed
    --> Processing Dependency: perl(IO::Socket::IP) for package: perl-HTTP-Daemon-6.01-8.el7.noarch
    ---> Package perl-HTTP-Date.noarch 0:6.02-8.el7 will be installed
    --> Processing Dependency: perl(Time::Zone) for package: perl-HTTP-Date-6.02-8.el7.noarch
    ---> Package perl-HTTP-Message.noarch 0:6.06-6.el7 will be installed
    --> Processing Dependency: perl(IO::HTML) for package: perl-HTTP-Message-6.06-6.el7.noarch
    ---> Package perl-HTTP-Negotiate.noarch 0:6.01-5.el7 will be installed
    ---> Package perl-LWP-MediaTypes.noarch 0:6.02-2.el7 will be installed
    --> Processing Dependency: mailcap for package: perl-LWP-MediaTypes-6.02-2.el7.noarch
    ---> Package perl-Net-HTTP.noarch 0:6.06-2.el7 will be installed
    --> Processing Dependency: perl(IO::Socket::SSL) >= 1.38 for package: perl-Net-HTTP-6.06-2.el7.noarch
    ---> Package perl-WWW-RobotRules.noarch 0:6.02-5.el7 will be installed
    ---> Package perl-XML-NamespaceSupport.noarch 0:1.11-10.el7 will be installed
    ---> Package perl-XML-SAX.noarch 0:0.99-9.el7 will be installed
    --> Processing Dependency: perl(XML::SAX::Base) for package: perl-XML-SAX-0.99-9.el7.noarch
    --> Processing Dependency: perl(XML::SAX::Exception) for package: perl-XML-SAX-0.99-9.el7.noarch
    --> Running transaction check
    ---> Package libnetfilter_conntrack.x86_64 0:1.0.6-1.el7_3 will be installed
    ---> Package libnfnetlink.x86_64 0:1.0.1-4.el7 will be installed
    ---> Package mailcap.noarch 0:2.1.41-2.el7 will be installed
    ---> Package newt.x86_64 0:0.52.15-4.el7 will be installed
    ---> Package perl-Business-ISBN-Data.noarch 0:20120719.001-2.el7 will be installed
    ---> Package perl-IO-HTML.noarch 0:1.00-2.el7 will be installed
    ---> Package perl-IO-Socket-IP.noarch 0:0.21-5.el7 will be installed
    ---> Package perl-IO-Socket-SSL.noarch 0:1.94-7.el7 will be installed
    --> Processing Dependency: perl(Net::SSLeay) >= 1.21 for package: perl-IO-Socket-SSL-1.94-7.el7.noarch
    --> Processing Dependency: perl-Net-SSLeay >= 1.55-5 for package: perl-IO-Socket-SSL-1.94-7.el7.noarch
    --> Processing Dependency: perl(Mozilla::CA) for package: perl-IO-Socket-SSL-1.94-7.el7.noarch
    --> Processing Dependency: perl(Net::LibIDN) for package: perl-IO-Socket-SSL-1.94-7.el7.noarch
    --> Processing Dependency: perl(Net::SSLeay) for package: perl-IO-Socket-SSL-1.94-7.el7.noarch
    ---> Package perl-TimeDate.noarch 1:2.30-2.el7 will be installed
    ---> Package perl-XML-SAX-Base.noarch 0:1.08-7.el7 will be installed
    ---> Package slang.x86_64 0:2.2.4-11.el7 will be installed
    --> Running transaction check
    ---> Package perl-Mozilla-CA.noarch 0:20130114-5.el7 will be installed
    ---> Package perl-Net-LibIDN.x86_64 0:0.12-15.el7 will be installed
    ---> Package perl-Net-SSLeay.x86_64 0:1.55-6.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                                          Arch        Version                          Repository        Size
    ======================================================================================================================
    Installing for group upgrade "Packages to support the Fermilab Context":
     SL_gdm_no_user_list                              noarch      1.0-3.sl7                        fermilab         3.6 k
     fermilab-base_kerberos                           noarch      1.0-2.el7                        fermilab         2.2 k
     fermilab-base_on-site                            noarch      1.0-3                            fermilab         2.4 k
     fermilab-conf_apache-no-browsable-directory      noarch      1.2-3                            fermilab         9.9 k
     fermilab-conf_apache-use-syslog                  noarch      1.1-3.1                          fermilab         9.5 k
     fermilab-conf_ca-certs                           noarch      2019.01-2.el7                    fermilab          10 k
     fermilab-conf_doe-banner-console                 noarch      1.0-4                            fermilab         4.9 k
     fermilab-conf_doe-banner-login-screen            noarch      1.0-3                            fermilab         4.9 k
     fermilab-conf_email-gateway                      noarch      1.1-3                            fermilab          10 k
     fermilab-conf_kerberos                           noarch      5.3-1.6.1                        fermilab          11 k
     fermilab-conf_kerberos-local-passwords           noarch      1.0-2.1                          fermilab         4.2 k
     fermilab-conf_screenlock                         noarch      1.0-2                            fermilab         3.8 k
     fermilab-conf_ssh-client                         noarch      1.0-3                            fermilab          13 k
     fermilab-conf_ssh-server                         noarch      1.0-4.1                          fermilab          15 k
     fermilab-conf_system-logger                      noarch      1.1-5.1                          fermilab         3.8 k
     fermilab-conf_tcp-wrappers                       noarch      1.0-3                            fermilab         5.0 k
     fermilab-conf_timesync                           noarch      1.0-3                            fermilab          33 k
     fermilab-util_ocsinventory                       noarch      0.9.9-26                         fermilab          24 k
     yum-cron                                         noarch      3.4.3-161.sl7                    sl                63 k
    Updating:
     glib2                                            x86_64      2.56.1-4.el7_6                   sl-fastbugs      2.2 M
     libssh2                                          x86_64      1.4.3-12.el7_6.2                 sl-security      126 k
     nss                                              x86_64      3.36.0-7.1.el7_6                 sl-fastbugs      789 k
     nss-pem                                          x86_64      1.0.3-5.el7_6.1                  sl-fastbugs       69 k
     nss-sysinit                                      x86_64      3.36.0-7.1.el7_6                 sl-fastbugs       61 k
     nss-tools                                        x86_64      3.36.0-7.1.el7_6                 sl-fastbugs      497 k
     nss-util                                         x86_64      3.36.0-1.1.el7_6                 sl-fastbugs       74 k
     openldap                                         x86_64      2.4.44-21.el7_6                  sl-fastbugs      339 k
     tzdata                                           noarch      2019b-1.el7                      sl-security      473 k
    Installing for dependencies:
     augeas                                           x86_64      1.4.0-6.el7_6.1                  sl-fastbugs       38 k
     augeas-libs                                      x86_64      1.4.0-6.el7_6.1                  sl-fastbugs      332 k
     authconfig                                       x86_64      6.2.8-30.el7                     sl               423 k
     fermilab-util_k5push                             noarch      1.0-3                            fermilab         4.3 k
     fermilab-util_makehostkeys                       noarch      1.0-4                            fermilab         4.5 k
     iproute                                          x86_64      4.11.0-14.el7_6.2                sl-fastbugs      728 k
     iptables                                         x86_64      1.4.21-28.el7                    sl               416 k
     iputils                                          x86_64      20160308-10.el7                  sl               147 k
     krb5-workstation                                 x86_64      1.15.1-37.el7_6                  sl-fastbugs      786 k
     libestr                                          x86_64      0.1.9-2.el7                      sl                19 k
     libfastjson                                      x86_64      0.99.4-3.el7                     sl                26 k
     libmnl                                           x86_64      1.0.3-7.el7                      sl                22 k
     libnetfilter_conntrack                           x86_64      1.0.6-1.el7_3                    sl                55 k
     libnfnetlink                                     x86_64      1.0.1-4.el7                      sl                25 k
     libselinux-utils                                 x86_64      2.5-14.1.el7                     sl               149 k
     libss                                            x86_64      1.42.9-13.el7                    sl                44 k
     logrotate                                        x86_64      3.8.6-17.el7                     sl                67 k
     mailcap                                          noarch      2.1.41-2.el7                     sl                30 k
     net-tools                                        x86_64      2.0-0.24.20131004git.el7         sl               293 k
     newt                                             x86_64      0.52.15-4.el7                    sl               104 k
     newt-python                                      x86_64      0.52.15-4.el7                    sl                53 k
     openssl                                          x86_64      1:1.0.2k-16.el7_6.1              sl-security      481 k
     pam_krb5                                         x86_64      2.4.8-6.el7                      sl               157 k
     perl-Business-ISBN                               noarch      2.06-2.el7                       sl                24 k
     perl-Business-ISBN-Data                          noarch      20120719.001-2.el7               sl                23 k
     perl-Compress-Raw-Bzip2                          x86_64      2.061-3.el7                      sl                32 k
     perl-Compress-Raw-Zlib                           x86_64      1:2.061-4.el7                    sl                57 k
     perl-Data-Dumper                                 x86_64      2.145-3.el7                      sl                46 k
     perl-Digest                                      noarch      1.17-245.el7                     sl                22 k
     perl-Digest-MD5                                  x86_64      2.52-3.el7                       sl                29 k
     perl-Encode-Locale                               noarch      1.03-5.el7                       sl                15 k
     perl-File-Listing                                noarch      6.04-7.el7                       sl                12 k
     perl-HTML-Parser                                 x86_64      3.71-4.el7                       sl               114 k
     perl-HTML-Tagset                                 noarch      3.20-15.el7                      sl                17 k
     perl-HTTP-Cookies                                noarch      6.01-5.el7                       sl                25 k
     perl-HTTP-Daemon                                 noarch      6.01-8.el7                       sl                19 k
     perl-HTTP-Date                                   noarch      6.02-8.el7                       sl                13 k
     perl-HTTP-Message                                noarch      6.06-6.el7                       sl                81 k
     perl-HTTP-Negotiate                              noarch      6.01-5.el7                       sl                16 k
     perl-IO-Compress                                 noarch      2.061-2.el7                      sl               259 k
     perl-IO-HTML                                     noarch      1.00-2.el7                       sl                22 k
     perl-IO-Socket-IP                                noarch      0.21-5.el7                       sl                34 k
     perl-IO-Socket-SSL                               noarch      1.94-7.el7                       sl               110 k
     perl-LWP-MediaTypes                              noarch      6.02-2.el7                       sl                23 k
     perl-Mozilla-CA                                  noarch      20130114-5.el7                   sl                10 k
     perl-Net-HTTP                                    noarch      6.06-2.el7                       sl                28 k
     perl-Net-LibIDN                                  x86_64      0.12-15.el7                      sl                28 k
     perl-Net-SSLeay                                  x86_64      1.55-6.el7                       sl               285 k
     perl-TimeDate                                    noarch      1:2.30-2.el7                     sl                51 k
     perl-URI                                         noarch      1.60-9.el7                       sl               106 k
     perl-WWW-RobotRules                              noarch      6.02-5.el7                       sl                17 k
     perl-XML-NamespaceSupport                        noarch      1.11-10.el7                      sl                17 k
     perl-XML-Parser                                  x86_64      2.41-10.el7                      sl               222 k
     perl-XML-SAX                                     noarch      0.99-9.el7                       sl                63 k
     perl-XML-SAX-Base                                noarch      1.08-7.el7                       sl                32 k
     perl-XML-Simple                                  noarch      2.20-5.el7                       sl                74 k
     perl-libwww-perl                                 noarch      6.05-2.el7                       sl               205 k
     policycoreutils                                  x86_64      2.5-29.el7_6.1                   sl-fastbugs      820 k
     rsyslog                                          x86_64      8.24.0-34.el7                    sl               576 k
     slang                                            x86_64      2.2.4-11.el7                     sl               511 k
     tcp_wrappers                                     x86_64      7.6-77.el7                       sl                78 k
     xorg-x11-xauth                                   x86_64      1:1.0.9-1.el7                    sl                29 k

    Transaction Summary
    ======================================================================================================================
    Install  19 Packages (+62 Dependent packages)
    Upgrade   9 Packages

    Total download size: 13 M
    Downloading packages:
    Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
    (1/90): SL_gdm_no_user_list-1.0-3.sl7.noarch.rpm                                               | 3.6 kB  00:00:00     
    (2/90): augeas-1.4.0-6.el7_6.1.x86_64.rpm                                                      |  38 kB  00:00:00     
    (3/90): authconfig-6.2.8-30.el7.x86_64.rpm                                                     | 423 kB  00:00:00     
    (4/90): fermilab-base_kerberos-1.0-2.el7.noarch.rpm                                            | 2.2 kB  00:00:00     
    (5/90): augeas-libs-1.4.0-6.el7_6.1.x86_64.rpm                                                 | 332 kB  00:00:00     
    (6/90): fermilab-base_on-site-1.0-3.noarch.rpm                                                 | 2.4 kB  00:00:00     
    (7/90): fermilab-conf_apache-use-syslog-1.1-3.1.noarch.rpm                                     | 9.5 kB  00:00:00     
    (8/90): fermilab-conf_email-gateway-1.1-3.noarch.rpm                                           |  10 kB  00:00:00     
    (9/90): fermilab-conf_doe-banner-console-1.0-4.noarch.rpm                                      | 4.9 kB  00:00:00     
    (10/90): fermilab-conf_kerberos-5.3-1.6.1.noarch.rpm                                           |  11 kB  00:00:00     
    (11/90): fermilab-conf_screenlock-1.0-2.noarch.rpm                                             | 3.8 kB  00:00:00     
    (12/90): fermilab-conf_apache-no-browsable-directory-1.2-3.noarch.rpm                          | 9.9 kB  00:00:00     
    (13/90): fermilab-conf_ssh-client-1.0-3.noarch.rpm                                             |  13 kB  00:00:00     
    (14/90): fermilab-conf_ssh-server-1.0-4.1.noarch.rpm                                           |  15 kB  00:00:00     
    (15/90): fermilab-conf_kerberos-local-passwords-1.0-2.1.noarch.rpm                             | 4.2 kB  00:00:00     
    (16/90): fermilab-conf_doe-banner-login-screen-1.0-3.noarch.rpm                                | 4.9 kB  00:00:00     
    (17/90): fermilab-conf_system-logger-1.1-5.1.noarch.rpm                                        | 3.8 kB  00:00:00     
    (18/90): fermilab-conf_tcp-wrappers-1.0-3.noarch.rpm                                           | 5.0 kB  00:00:00     
    (19/90): fermilab-conf_timesync-1.0-3.noarch.rpm                                               |  33 kB  00:00:00     
    (20/90): fermilab-util_makehostkeys-1.0-4.noarch.rpm                                           | 4.5 kB  00:00:00     
    (21/90): fermilab-conf_ca-certs-2019.01-2.el7.noarch.rpm                                       |  10 kB  00:00:00     
    (22/90): fermilab-util_ocsinventory-0.9.9-26.noarch.rpm                                        |  24 kB  00:00:00     
    (23/90): fermilab-util_k5push-1.0-3.noarch.rpm                                                 | 4.3 kB  00:00:00     
    (24/90): iputils-20160308-10.el7.x86_64.rpm                                                    | 147 kB  00:00:00     
    (25/90): iptables-1.4.21-28.el7.x86_64.rpm                                                     | 416 kB  00:00:00     
    (26/90): glib2-2.56.1-4.el7_6.x86_64.rpm                                                       | 2.2 MB  00:00:00     
    (27/90): libestr-0.1.9-2.el7.x86_64.rpm                                                        |  19 kB  00:00:00     
    (28/90): libfastjson-0.99.4-3.el7.x86_64.rpm                                                   |  26 kB  00:00:00     
    (29/90): libnfnetlink-1.0.1-4.el7.x86_64.rpm                                                   |  25 kB  00:00:00     
    (30/90): libnetfilter_conntrack-1.0.6-1.el7_3.x86_64.rpm                                       |  55 kB  00:00:00     
    (31/90): krb5-workstation-1.15.1-37.el7_6.x86_64.rpm                                           | 786 kB  00:00:00     
    (32/90): libselinux-utils-2.5-14.1.el7.x86_64.rpm                                              | 149 kB  00:00:00     
    (33/90): libss-1.42.9-13.el7.x86_64.rpm                                                        |  44 kB  00:00:00     
    (34/90): iproute-4.11.0-14.el7_6.2.x86_64.rpm                                                  | 728 kB  00:00:00     
    (35/90): logrotate-3.8.6-17.el7.x86_64.rpm                                                     |  67 kB  00:00:00     
    (36/90): mailcap-2.1.41-2.el7.noarch.rpm                                                       |  30 kB  00:00:00     
    (37/90): newt-0.52.15-4.el7.x86_64.rpm                                                         | 104 kB  00:00:00     
    (38/90): newt-python-0.52.15-4.el7.x86_64.rpm                                                  |  53 kB  00:00:00     
    (39/90): nss-pem-1.0.3-5.el7_6.1.x86_64.rpm                                                    |  69 kB  00:00:00     
    (40/90): libmnl-1.0.3-7.el7.x86_64.rpm                                                         |  22 kB  00:00:00     
    (41/90): nss-sysinit-3.36.0-7.1.el7_6.x86_64.rpm                                               |  61 kB  00:00:00     
    (42/90): libssh2-1.4.3-12.el7_6.2.x86_64.rpm                                                   | 126 kB  00:00:00     
    (43/90): nss-3.36.0-7.1.el7_6.x86_64.rpm                                                       | 789 kB  00:00:00     
    (44/90): nss-util-3.36.0-1.1.el7_6.x86_64.rpm                                                  |  74 kB  00:00:00     
    (45/90): openldap-2.4.44-21.el7_6.x86_64.rpm                                                   | 339 kB  00:00:00     
    (46/90): nss-tools-3.36.0-7.1.el7_6.x86_64.rpm                                                 | 497 kB  00:00:00     
    (47/90): net-tools-2.0-0.24.20131004git.el7.x86_64.rpm                                         | 293 kB  00:00:00     
    (48/90): pam_krb5-2.4.8-6.el7.x86_64.rpm                                                       | 157 kB  00:00:00     
    (49/90): perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64.rpm                                        |  32 kB  00:00:00     
    (50/90): perl-Compress-Raw-Zlib-2.061-4.el7.x86_64.rpm                                         |  57 kB  00:00:00     
    (51/90): perl-Business-ISBN-2.06-2.el7.noarch.rpm                                              |  24 kB  00:00:00     
    (52/90): perl-Digest-1.17-245.el7.noarch.rpm                                                   |  22 kB  00:00:00     
    (53/90): perl-Business-ISBN-Data-20120719.001-2.el7.noarch.rpm                                 |  23 kB  00:00:00     
    (54/90): perl-Data-Dumper-2.145-3.el7.x86_64.rpm                                               |  46 kB  00:00:00     
    (55/90): perl-Digest-MD5-2.52-3.el7.x86_64.rpm                                                 |  29 kB  00:00:00     
    (56/90): perl-Encode-Locale-1.03-5.el7.noarch.rpm                                              |  15 kB  00:00:00     
    (57/90): perl-HTTP-Cookies-6.01-5.el7.noarch.rpm                                               |  25 kB  00:00:00     
    (58/90): perl-File-Listing-6.04-7.el7.noarch.rpm                                               |  12 kB  00:00:00     
    (59/90): perl-HTTP-Daemon-6.01-8.el7.noarch.rpm                                                |  19 kB  00:00:00     
    (60/90): openssl-1.0.2k-16.el7_6.1.x86_64.rpm                                                  | 481 kB  00:00:00     
    (61/90): perl-HTTP-Message-6.06-6.el7.noarch.rpm                                               |  81 kB  00:00:00     
    (62/90): perl-HTML-Tagset-3.20-15.el7.noarch.rpm                                               |  17 kB  00:00:00     
    (63/90): perl-HTML-Parser-3.71-4.el7.x86_64.rpm                                                | 114 kB  00:00:00     
    (64/90): perl-HTTP-Negotiate-6.01-5.el7.noarch.rpm                                             |  16 kB  00:00:00     
    (65/90): perl-IO-Compress-2.061-2.el7.noarch.rpm                                               | 259 kB  00:00:00     
    (66/90): perl-IO-Socket-SSL-1.94-7.el7.noarch.rpm                                              | 110 kB  00:00:00     
    (67/90): perl-IO-HTML-1.00-2.el7.noarch.rpm                                                    |  22 kB  00:00:00     
    (68/90): perl-LWP-MediaTypes-6.02-2.el7.noarch.rpm                                             |  23 kB  00:00:00     
    (69/90): perl-HTTP-Date-6.02-8.el7.noarch.rpm                                                  |  13 kB  00:00:00     
    (70/90): perl-Mozilla-CA-20130114-5.el7.noarch.rpm                                             |  10 kB  00:00:00     
    (71/90): perl-Net-HTTP-6.06-2.el7.noarch.rpm                                                   |  28 kB  00:00:00     
    (72/90): perl-IO-Socket-IP-0.21-5.el7.noarch.rpm                                               |  34 kB  00:00:00     
    (73/90): perl-Net-LibIDN-0.12-15.el7.x86_64.rpm                                                |  28 kB  00:00:00     
    (74/90): perl-WWW-RobotRules-6.02-5.el7.noarch.rpm                                             |  17 kB  00:00:00     
    (75/90): perl-URI-1.60-9.el7.noarch.rpm                                                        | 106 kB  00:00:00     
    (76/90): perl-TimeDate-2.30-2.el7.noarch.rpm                                                   |  51 kB  00:00:00     
    (77/90): perl-XML-NamespaceSupport-1.11-10.el7.noarch.rpm                                      |  17 kB  00:00:00     
    (78/90): perl-XML-Parser-2.41-10.el7.x86_64.rpm                                                | 222 kB  00:00:00     
    (79/90): perl-Net-SSLeay-1.55-6.el7.x86_64.rpm                                                 | 285 kB  00:00:00     
    (80/90): perl-XML-SAX-0.99-9.el7.noarch.rpm                                                    |  63 kB  00:00:00     
    (81/90): perl-XML-SAX-Base-1.08-7.el7.noarch.rpm                                               |  32 kB  00:00:00     
    (82/90): policycoreutils-2.5-29.el7_6.1.x86_64.rpm                                             | 820 kB  00:00:00     
    (83/90): perl-libwww-perl-6.05-2.el7.noarch.rpm                                                | 205 kB  00:00:00     
    (84/90): tcp_wrappers-7.6-77.el7.x86_64.rpm                                                    |  78 kB  00:00:00     
    (85/90): xorg-x11-xauth-1.0.9-1.el7.x86_64.rpm                                                 |  29 kB  00:00:00     
    (86/90): perl-XML-Simple-2.20-5.el7.noarch.rpm                                                 |  74 kB  00:00:00     
    (87/90): slang-2.2.4-11.el7.x86_64.rpm                                                         | 511 kB  00:00:00     
    (88/90): yum-cron-3.4.3-161.sl7.noarch.rpm                                                     |  63 kB  00:00:00     
    (89/90): tzdata-2019b-1.el7.noarch.rpm                                                         | 473 kB  00:00:00     
    (90/90): rsyslog-8.24.0-34.el7.x86_64.rpm                                                      | 576 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  25 MB/s |  13 MB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Updating   : nss-util-3.36.0-1.1.el7_6.x86_64                                                                  1/99 
      Installing : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                       2/99 
      Installing : perl-Encode-Locale-1.03-5.el7.noarch                                                              3/99 
      Installing : libmnl-1.0.3-7.el7.x86_64                                                                         4/99 
      Installing : 1:openssl-1.0.2k-16.el7_6.1.x86_64                                                                5/99 
      Installing : slang-2.2.4-11.el7.x86_64                                                                         6/99 
      Installing : perl-XML-Parser-2.41-10.el7.x86_64                                                                7/99 
      Installing : perl-HTML-Tagset-3.20-15.el7.noarch                                                               8/99 
      Installing : libnfnetlink-1.0.1-4.el7.x86_64                                                                   9/99 
      Installing : perl-IO-Socket-IP-0.21-5.el7.noarch                                                              10/99 
      Installing : perl-Data-Dumper-2.145-3.el7.x86_64                                                              11/99 
      Installing : perl-XML-NamespaceSupport-1.11-10.el7.noarch                                                     12/99 
      Installing : libnetfilter_conntrack-1.0.6-1.el7_3.x86_64                                                      13/99 
      Installing : iptables-1.4.21-28.el7.x86_64                                                                    14/99 
      Installing : iproute-4.11.0-14.el7_6.2.x86_64                                                                 15/99 
      Installing : newt-0.52.15-4.el7.x86_64                                                                        16/99 
      Installing : newt-python-0.52.15-4.el7.x86_64                                                                 17/99 
      Updating   : nss-sysinit-3.36.0-7.1.el7_6.x86_64                                                              18/99 
      Updating   : nss-3.36.0-7.1.el7_6.x86_64                                                                      19/99 
      Updating   : nss-pem-1.0.3-5.el7_6.1.x86_64                                                                   20/99 
      Updating   : nss-tools-3.36.0-7.1.el7_6.x86_64                                                                21/99 
      Installing : perl-Net-LibIDN-0.12-15.el7.x86_64                                                               22/99 
      Installing : perl-Net-SSLeay-1.55-6.el7.x86_64                                                                23/99 
      Installing : perl-Digest-1.17-245.el7.noarch                                                                  24/99 
      Installing : perl-Digest-MD5-2.52-3.el7.x86_64                                                                25/99 
      Installing : net-tools-2.0-0.24.20131004git.el7.x86_64                                                        26/99 
      Installing : perl-Mozilla-CA-20130114-5.el7.noarch                                                            27/99 
      Installing : perl-IO-Socket-SSL-1.94-7.el7.noarch                                                             28/99 
      Installing : perl-XML-SAX-Base-1.08-7.el7.noarch                                                              29/99 
      Installing : tcp_wrappers-7.6-77.el7.x86_64                                                                   30/99 
      Installing : yum-cron-3.4.3-161.sl7.noarch                                                                    31/99 
      Installing : 1:perl-TimeDate-2.30-2.el7.noarch                                                                32/99 
      Installing : perl-HTTP-Date-6.02-8.el7.noarch                                                                 33/99 
      Installing : perl-File-Listing-6.04-7.el7.noarch                                                              34/99 
      Installing : perl-IO-HTML-1.00-2.el7.noarch                                                                   35/99 
      Installing : libestr-0.1.9-2.el7.x86_64                                                                       36/99 
      Installing : libfastjson-0.99.4-3.el7.x86_64                                                                  37/99 
      Installing : mailcap-2.1.41-2.el7.noarch                                                                      38/99 
      Installing : perl-LWP-MediaTypes-6.02-2.el7.noarch                                                            39/99 
      Installing : pam_krb5-2.4.8-6.el7.x86_64                                                                      40/99 
      Installing : libselinux-utils-2.5-14.1.el7.x86_64                                                             41/99 
      Installing : policycoreutils-2.5-29.el7_6.1.x86_64                                                            42/99 
      Installing : fermilab-conf_kerberos-5.3-1.6.1.noarch                                                          43/99 
        Beginning installation of krb5conf v5.3 on host.
        Previous /etc/krb5.conf saved as /etc/krb5.conf.25Jul2019...
        Logging the installation in /var/log/krb5.conf-host.log...
        Installation of krb5conf v5.3 (without afs) on host complete.
      Installing : fermilab-conf_doe-banner-console-1.0-4.noarch                                                    44/99 
      Installing : authconfig-6.2.8-30.el7.x86_64                                                                   45/99 
      Installing : 1:xorg-x11-xauth-1.0.9-1.el7.x86_64                                                              46/99 
      Installing : iputils-20160308-10.el7.x86_64                                                                   47/99 
      Installing : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                       48/99 
      Installing : perl-IO-Compress-2.061-2.el7.noarch                                                              49/99 
      Installing : perl-Net-HTTP-6.06-2.el7.noarch                                                                  50/99 
      Installing : fermilab-conf_doe-banner-login-screen-1.0-3.noarch                                               51/99 
      Installing : SL_gdm_no_user_list-1.0-3.sl7.noarch                                                             52/99 
      Installing : augeas-libs-1.4.0-6.el7_6.1.x86_64                                                               53/99 
      Installing : augeas-1.4.0-6.el7_6.1.x86_64                                                                    54/99 
      Installing : fermilab-conf_ssh-server-1.0-4.1.noarch                                                          55/99 
      Installing : fermilab-conf_apache-no-browsable-directory-1.2-3.noarch                                         56/99 
      Installing : fermilab-conf_screenlock-1.0-2.noarch                                                            57/99 
      Installing : logrotate-3.8.6-17.el7.x86_64                                                                    58/99 
      Installing : rsyslog-8.24.0-34.el7.x86_64                                                                     59/99 
      Installing : fermilab-conf_system-logger-1.1-5.1.noarch                                                       60/99 
    Running in chroot, ignoring request.
      Installing : fermilab-conf_apache-use-syslog-1.1-3.1.noarch                                                   61/99 
      Installing : libss-1.42.9-13.el7.x86_64                                                                       62/99 
      Installing : krb5-workstation-1.15.1-37.el7_6.x86_64                                                          63/99 
      Installing : fermilab-util_makehostkeys-1.0-4.noarch                                                          64/99 
      Installing : fermilab-conf_kerberos-local-passwords-1.0-2.1.noarch                                            65/99 
      Installing : fermilab-util_k5push-1.0-3.noarch                                                                66/99 
      Installing : perl-Business-ISBN-Data-20120719.001-2.el7.noarch                                                67/99 
      Installing : perl-Business-ISBN-2.06-2.el7.noarch                                                             68/99 
      Installing : perl-URI-1.60-9.el7.noarch                                                                       69/99 
      Installing : perl-HTTP-Message-6.06-6.el7.noarch                                                              70/99 
      Installing : perl-HTML-Parser-3.71-4.el7.x86_64                                                               71/99 
      Installing : perl-HTTP-Cookies-6.01-5.el7.noarch                                                              72/99 
      Installing : perl-HTTP-Negotiate-6.01-5.el7.noarch                                                            73/99 
      Installing : perl-HTTP-Daemon-6.01-8.el7.noarch                                                               74/99 
      Installing : perl-WWW-RobotRules-6.02-5.el7.noarch                                                            75/99 
      Installing : perl-libwww-perl-6.05-2.el7.noarch                                                               76/99 
      Installing : perl-XML-SAX-0.99-9.el7.noarch                                                                   77/99 
      Installing : perl-XML-Simple-2.20-5.el7.noarch                                                                78/99 
      Installing : fermilab-util_ocsinventory-0.9.9-26.noarch                                                       79/99 
      Installing : fermilab-base_on-site-1.0-3.noarch                                                               80/99 
      Installing : fermilab-base_kerberos-1.0-2.el7.noarch                                                          81/99 
      Installing : fermilab-conf_tcp-wrappers-1.0-3.noarch                                                          82/99 
      Installing : fermilab-conf_ssh-client-1.0-3.noarch                                                            83/99 
      Installing : fermilab-conf_timesync-1.0-3.noarch                                                              84/99 
      Updating   : openldap-2.4.44-21.el7_6.x86_64                                                                  85/99 
      Updating   : tzdata-2019b-1.el7.noarch                                                                        86/99 
      Installing : fermilab-conf_ca-certs-2019.01-2.el7.noarch                                                      87/99 
      Installing : fermilab-conf_email-gateway-1.1-3.noarch                                                         88/99 
      Updating   : libssh2-1.4.3-12.el7_6.2.x86_64                                                                  89/99 
      Updating   : glib2-2.56.1-4.el7_6.x86_64                                                                      90/99 
      Cleanup    : openldap-2.4.44-20.el7.x86_64                                                                    91/99 
      Cleanup    : tzdata-2018f-2.el7.noarch                                                                        92/99 
      Cleanup    : nss-tools-3.36.0-7.el7_5.x86_64                                                                  93/99 
      Cleanup    : nss-sysinit-3.36.0-7.el7_5.x86_64                                                                94/99 
      Cleanup    : nss-3.36.0-7.el7_5.x86_64                                                                        95/99 
      Cleanup    : nss-pem-1.0.3-5.el7.x86_64                                                                       96/99 
      Cleanup    : nss-util-3.36.0-1.el7_5.x86_64                                                                   97/99 
      Cleanup    : libssh2-1.4.3-12.el7.x86_64                                                                      98/99 
      Cleanup    : glib2-2.56.1-2.el7.x86_64                                                                        99/99 
      Verifying  : glib2-2.56.1-4.el7_6.x86_64                                                                       1/99 
      Verifying  : nss-pem-1.0.3-5.el7_6.1.x86_64                                                                    2/99 
      Verifying  : newt-0.52.15-4.el7.x86_64                                                                         3/99 
      Verifying  : iproute-4.11.0-14.el7_6.2.x86_64                                                                  4/99 
      Verifying  : fermilab-util_ocsinventory-0.9.9-26.noarch                                                        5/99 
      Verifying  : perl-HTTP-Date-6.02-8.el7.noarch                                                                  6/99 
      Verifying  : perl-LWP-MediaTypes-6.02-2.el7.noarch                                                             7/99 
      Verifying  : fermilab-conf_ssh-server-1.0-4.1.noarch                                                           8/99 
      Verifying  : nss-tools-3.36.0-7.1.el7_6.x86_64                                                                 9/99 
      Verifying  : perl-Business-ISBN-Data-20120719.001-2.el7.noarch                                                10/99 
      Verifying  : perl-IO-Socket-SSL-1.94-7.el7.noarch                                                             11/99 
      Verifying  : fermilab-util_makehostkeys-1.0-4.noarch                                                          12/99 
      Verifying  : perl-XML-NamespaceSupport-1.11-10.el7.noarch                                                     13/99 
      Verifying  : libss-1.42.9-13.el7.x86_64                                                                       14/99 
      Verifying  : perl-Data-Dumper-2.145-3.el7.x86_64                                                              15/99 
      Verifying  : perl-IO-Socket-IP-0.21-5.el7.noarch                                                              16/99 
      Verifying  : logrotate-3.8.6-17.el7.x86_64                                                                    17/99 
      Verifying  : fermilab-conf_kerberos-5.3-1.6.1.noarch                                                          18/99 
      Verifying  : fermilab-conf_screenlock-1.0-2.noarch                                                            19/99 
      Verifying  : libnfnetlink-1.0.1-4.el7.x86_64                                                                  20/99 
      Verifying  : perl-Net-HTTP-6.06-2.el7.noarch                                                                  21/99 
      Verifying  : fermilab-conf_tcp-wrappers-1.0-3.noarch                                                          22/99 
      Verifying  : augeas-libs-1.4.0-6.el7_6.1.x86_64                                                               23/99 
      Verifying  : perl-HTML-Tagset-3.20-15.el7.noarch                                                              24/99 
      Verifying  : rsyslog-8.24.0-34.el7.x86_64                                                                     25/99 
      Verifying  : krb5-workstation-1.15.1-37.el7_6.x86_64                                                          26/99 
      Verifying  : SL_gdm_no_user_list-1.0-3.sl7.noarch                                                             27/99 
      Verifying  : fermilab-conf_doe-banner-login-screen-1.0-3.noarch                                               28/99 
      Verifying  : perl-XML-Parser-2.41-10.el7.x86_64                                                               29/99 
      Verifying  : slang-2.2.4-11.el7.x86_64                                                                        30/99 
      Verifying  : perl-Compress-Raw-Bzip2-2.061-3.el7.x86_64                                                       31/99 
      Verifying  : nss-sysinit-3.36.0-7.1.el7_6.x86_64                                                              32/99 
      Verifying  : nss-3.36.0-7.1.el7_6.x86_64                                                                      33/99 
      Verifying  : 1:openssl-1.0.2k-16.el7_6.1.x86_64                                                               34/99 
      Verifying  : fermilab-base_on-site-1.0-3.noarch                                                               35/99 
      Verifying  : iputils-20160308-10.el7.x86_64                                                                   36/99 
      Verifying  : 1:xorg-x11-xauth-1.0.9-1.el7.x86_64                                                              37/99 
      Verifying  : libselinux-utils-2.5-14.1.el7.x86_64                                                             38/99 
      Verifying  : augeas-1.4.0-6.el7_6.1.x86_64                                                                    39/99 
      Verifying  : fermilab-conf_kerberos-local-passwords-1.0-2.1.noarch                                            40/99 
      Verifying  : pam_krb5-2.4.8-6.el7.x86_64                                                                      41/99 
      Verifying  : openldap-2.4.44-21.el7_6.x86_64                                                                  42/99 
      Verifying  : perl-URI-1.60-9.el7.noarch                                                                       43/99 
      Verifying  : perl-File-Listing-6.04-7.el7.noarch                                                              44/99 
      Verifying  : libmnl-1.0.3-7.el7.x86_64                                                                        45/99 
      Verifying  : perl-Business-ISBN-2.06-2.el7.noarch                                                             46/99 
      Verifying  : libssh2-1.4.3-12.el7_6.2.x86_64                                                                  47/99 
      Verifying  : mailcap-2.1.41-2.el7.noarch                                                                      48/99 
      Verifying  : policycoreutils-2.5-29.el7_6.1.x86_64                                                            49/99 
      Verifying  : perl-HTML-Parser-3.71-4.el7.x86_64                                                               50/99 
      Verifying  : perl-WWW-RobotRules-6.02-5.el7.noarch                                                            51/99 
      Verifying  : perl-Digest-MD5-2.52-3.el7.x86_64                                                                52/99 
      Verifying  : libfastjson-0.99.4-3.el7.x86_64                                                                  53/99 
      Verifying  : perl-HTTP-Message-6.06-6.el7.noarch                                                              54/99 
      Verifying  : fermilab-conf_doe-banner-console-1.0-4.noarch                                                    55/99 
      Verifying  : newt-python-0.52.15-4.el7.x86_64                                                                 56/99 
      Verifying  : fermilab-conf_apache-use-syslog-1.1-3.1.noarch                                                   57/99 
      Verifying  : perl-HTTP-Cookies-6.01-5.el7.noarch                                                              58/99 
      Verifying  : perl-HTTP-Negotiate-6.01-5.el7.noarch                                                            59/99 
      Verifying  : libestr-0.1.9-2.el7.x86_64                                                                       60/99 
      Verifying  : perl-HTTP-Daemon-6.01-8.el7.noarch                                                               61/99 
      Verifying  : perl-IO-HTML-1.00-2.el7.noarch                                                                   62/99 
      Verifying  : iptables-1.4.21-28.el7.x86_64                                                                    63/99 
      Verifying  : fermilab-conf_ssh-client-1.0-3.noarch                                                            64/99 
      Verifying  : 1:perl-TimeDate-2.30-2.el7.noarch                                                                65/99 
      Verifying  : yum-cron-3.4.3-161.sl7.noarch                                                                    66/99 
      Verifying  : tcp_wrappers-7.6-77.el7.x86_64                                                                   67/99 
      Verifying  : perl-XML-SAX-Base-1.08-7.el7.noarch                                                              68/99 
      Verifying  : perl-XML-Simple-2.20-5.el7.noarch                                                                69/99 
      Verifying  : perl-IO-Compress-2.061-2.el7.noarch                                                              70/99 
      Verifying  : libnetfilter_conntrack-1.0.6-1.el7_3.x86_64                                                      71/99 
      Verifying  : authconfig-6.2.8-30.el7.x86_64                                                                   72/99 
      Verifying  : nss-util-3.36.0-1.1.el7_6.x86_64                                                                 73/99 
      Verifying  : fermilab-conf_apache-no-browsable-directory-1.2-3.noarch                                         74/99 
      Verifying  : perl-Encode-Locale-1.03-5.el7.noarch                                                             75/99 
      Verifying  : fermilab-base_kerberos-1.0-2.el7.noarch                                                          76/99 
      Verifying  : perl-Mozilla-CA-20130114-5.el7.noarch                                                            77/99 
      Verifying  : fermilab-util_k5push-1.0-3.noarch                                                                78/99 
      Verifying  : net-tools-2.0-0.24.20131004git.el7.x86_64                                                        79/99 
      Verifying  : fermilab-conf_email-gateway-1.1-3.noarch                                                         80/99 
      Verifying  : 1:perl-Compress-Raw-Zlib-2.061-4.el7.x86_64                                                      81/99 
      Verifying  : perl-libwww-perl-6.05-2.el7.noarch                                                               82/99 
      Verifying  : perl-Digest-1.17-245.el7.noarch                                                                  83/99 
      Verifying  : fermilab-conf_system-logger-1.1-5.1.noarch                                                       84/99 
      Verifying  : perl-XML-SAX-0.99-9.el7.noarch                                                                   85/99 
      Verifying  : fermilab-conf_ca-certs-2019.01-2.el7.noarch                                                      86/99 
      Verifying  : perl-Net-SSLeay-1.55-6.el7.x86_64                                                                87/99 
      Verifying  : fermilab-conf_timesync-1.0-3.noarch                                                              88/99 
      Verifying  : perl-Net-LibIDN-0.12-15.el7.x86_64                                                               89/99 
      Verifying  : tzdata-2019b-1.el7.noarch                                                                        90/99 
      Verifying  : nss-sysinit-3.36.0-7.el7_5.x86_64                                                                91/99 
      Verifying  : nss-util-3.36.0-1.el7_5.x86_64                                                                   92/99 
      Verifying  : nss-tools-3.36.0-7.el7_5.x86_64                                                                  93/99 
      Verifying  : openldap-2.4.44-20.el7.x86_64                                                                    94/99 
      Verifying  : glib2-2.56.1-2.el7.x86_64                                                                        95/99 
      Verifying  : nss-3.36.0-7.el7_5.x86_64                                                                        96/99 
      Verifying  : nss-pem-1.0.3-5.el7.x86_64                                                                       97/99 
      Verifying  : libssh2-1.4.3-12.el7.x86_64                                                                      98/99 
      Verifying  : tzdata-2018f-2.el7.noarch                                                                        99/99 

    Installed:
      SL_gdm_no_user_list.noarch 0:1.0-3.sl7                   fermilab-base_kerberos.noarch 0:1.0-2.el7                  
      fermilab-base_on-site.noarch 0:1.0-3                     fermilab-conf_apache-no-browsable-directory.noarch 0:1.2-3 
      fermilab-conf_apache-use-syslog.noarch 0:1.1-3.1         fermilab-conf_ca-certs.noarch 0:2019.01-2.el7              
      fermilab-conf_doe-banner-console.noarch 0:1.0-4          fermilab-conf_doe-banner-login-screen.noarch 0:1.0-3       
      fermilab-conf_email-gateway.noarch 0:1.1-3               fermilab-conf_kerberos.noarch 0:5.3-1.6.1                  
      fermilab-conf_kerberos-local-passwords.noarch 0:1.0-2.1  fermilab-conf_screenlock.noarch 0:1.0-2                    
      fermilab-conf_ssh-client.noarch 0:1.0-3                  fermilab-conf_ssh-server.noarch 0:1.0-4.1                  
      fermilab-conf_system-logger.noarch 0:1.1-5.1             fermilab-conf_tcp-wrappers.noarch 0:1.0-3                  
      fermilab-conf_timesync.noarch 0:1.0-3                    fermilab-util_ocsinventory.noarch 0:0.9.9-26               
      yum-cron.noarch 0:3.4.3-161.sl7                         

    Dependency Installed:
      augeas.x86_64 0:1.4.0-6.el7_6.1                              augeas-libs.x86_64 0:1.4.0-6.el7_6.1                   
      authconfig.x86_64 0:6.2.8-30.el7                             fermilab-util_k5push.noarch 0:1.0-3                    
      fermilab-util_makehostkeys.noarch 0:1.0-4                    iproute.x86_64 0:4.11.0-14.el7_6.2                     
      iptables.x86_64 0:1.4.21-28.el7                              iputils.x86_64 0:20160308-10.el7                       
      krb5-workstation.x86_64 0:1.15.1-37.el7_6                    libestr.x86_64 0:0.1.9-2.el7                           
      libfastjson.x86_64 0:0.99.4-3.el7                            libmnl.x86_64 0:1.0.3-7.el7                            
      libnetfilter_conntrack.x86_64 0:1.0.6-1.el7_3                libnfnetlink.x86_64 0:1.0.1-4.el7                      
      libselinux-utils.x86_64 0:2.5-14.1.el7                       libss.x86_64 0:1.42.9-13.el7                           
      logrotate.x86_64 0:3.8.6-17.el7                              mailcap.noarch 0:2.1.41-2.el7                          
      net-tools.x86_64 0:2.0-0.24.20131004git.el7                  newt.x86_64 0:0.52.15-4.el7                            
      newt-python.x86_64 0:0.52.15-4.el7                           openssl.x86_64 1:1.0.2k-16.el7_6.1                     
      pam_krb5.x86_64 0:2.4.8-6.el7                                perl-Business-ISBN.noarch 0:2.06-2.el7                 
      perl-Business-ISBN-Data.noarch 0:20120719.001-2.el7          perl-Compress-Raw-Bzip2.x86_64 0:2.061-3.el7           
      perl-Compress-Raw-Zlib.x86_64 1:2.061-4.el7                  perl-Data-Dumper.x86_64 0:2.145-3.el7                  
      perl-Digest.noarch 0:1.17-245.el7                            perl-Digest-MD5.x86_64 0:2.52-3.el7                    
      perl-Encode-Locale.noarch 0:1.03-5.el7                       perl-File-Listing.noarch 0:6.04-7.el7                  
      perl-HTML-Parser.x86_64 0:3.71-4.el7                         perl-HTML-Tagset.noarch 0:3.20-15.el7                  
      perl-HTTP-Cookies.noarch 0:6.01-5.el7                        perl-HTTP-Daemon.noarch 0:6.01-8.el7                   
      perl-HTTP-Date.noarch 0:6.02-8.el7                           perl-HTTP-Message.noarch 0:6.06-6.el7                  
      perl-HTTP-Negotiate.noarch 0:6.01-5.el7                      perl-IO-Compress.noarch 0:2.061-2.el7                  
      perl-IO-HTML.noarch 0:1.00-2.el7                             perl-IO-Socket-IP.noarch 0:0.21-5.el7                  
      perl-IO-Socket-SSL.noarch 0:1.94-7.el7                       perl-LWP-MediaTypes.noarch 0:6.02-2.el7                
      perl-Mozilla-CA.noarch 0:20130114-5.el7                      perl-Net-HTTP.noarch 0:6.06-2.el7                      
      perl-Net-LibIDN.x86_64 0:0.12-15.el7                         perl-Net-SSLeay.x86_64 0:1.55-6.el7                    
      perl-TimeDate.noarch 1:2.30-2.el7                            perl-URI.noarch 0:1.60-9.el7                           
      perl-WWW-RobotRules.noarch 0:6.02-5.el7                      perl-XML-NamespaceSupport.noarch 0:1.11-10.el7         
      perl-XML-Parser.x86_64 0:2.41-10.el7                         perl-XML-SAX.noarch 0:0.99-9.el7                       
      perl-XML-SAX-Base.noarch 0:1.08-7.el7                        perl-XML-Simple.noarch 0:2.20-5.el7                    
      perl-libwww-perl.noarch 0:6.05-2.el7                         policycoreutils.x86_64 0:2.5-29.el7_6.1                
      rsyslog.x86_64 0:8.24.0-34.el7                               slang.x86_64 0:2.2.4-11.el7                            
      tcp_wrappers.x86_64 0:7.6-77.el7                             xorg-x11-xauth.x86_64 1:1.0.9-1.el7                    

    Updated:
      glib2.x86_64 0:2.56.1-4.el7_6        libssh2.x86_64 0:1.4.3-12.el7_6.2       nss.x86_64 0:3.36.0-7.1.el7_6        
      nss-pem.x86_64 0:1.0.3-5.el7_6.1     nss-sysinit.x86_64 0:3.36.0-7.1.el7_6   nss-tools.x86_64 0:3.36.0-7.1.el7_6  
      nss-util.x86_64 0:3.36.0-1.1.el7_6   openldap.x86_64 0:2.4.44-21.el7_6       tzdata.noarch 0:2019b-1.el7          

    Complete!
    + yum -y install fermilab-util_kx509 voms voms-clients-cpp globus-gss-assist globus-xio-gsi-driver globus-gsi-proxy-core globus-ftp-control uberftp yum-plugin-priorities myproxy-voms
    Resolving Dependencies
    --> Running transaction check
    ---> Package fermilab-util_kx509.noarch 0:3.1-1.el7 will be installed
    --> Processing Dependency: cigetcert for package: fermilab-util_kx509-3.1-1.el7.noarch
    ---> Package globus-ftp-control.x86_64 0:9.4-1.el7 will be installed
    --> Processing Dependency: globus-gssapi-gsi(x86-64) >= 13 for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: globus-io(x86-64) >= 11 for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_common.so.0(GLOBUS_COMMON_14)(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_gssapi_gsi.so.4(globus_gssapi_gsi)(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_common.so.0()(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_gssapi_error.so.2()(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_gssapi_gsi.so.4()(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_io.so.3()(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    --> Processing Dependency: libglobus_xio.so.0()(64bit) for package: globus-ftp-control-9.4-1.el7.x86_64
    ---> Package globus-gsi-proxy-core.x86_64 0:9.2-1.el7 will be installed
    --> Processing Dependency: libglobus_gsi_credential.so.1()(64bit) for package: globus-gsi-proxy-core-9.2-1.el7.x86_64
    --> Processing Dependency: libglobus_openssl.so.0()(64bit) for package: globus-gsi-proxy-core-9.2-1.el7.x86_64
    --> Processing Dependency: libglobus_openssl_error.so.0()(64bit) for package: globus-gsi-proxy-core-9.2-1.el7.x86_64
    --> Processing Dependency: libglobus_proxy_ssl.so.1()(64bit) for package: globus-gsi-proxy-core-9.2-1.el7.x86_64
    ---> Package globus-gss-assist.x86_64 0:12.2-1.el7 will be installed
    --> Processing Dependency: globus-gsi-sysconfig(x86-64) >= 7 for package: globus-gss-assist-12.2-1.el7.x86_64
    --> Processing Dependency: libglobus_callout.so.0()(64bit) for package: globus-gss-assist-12.2-1.el7.x86_64
    --> Processing Dependency: libglobus_gsi_cert_utils.so.0()(64bit) for package: globus-gss-assist-12.2-1.el7.x86_64
    --> Processing Dependency: libglobus_gsi_sysconfig.so.1()(64bit) for package: globus-gss-assist-12.2-1.el7.x86_64
    ---> Package globus-xio-gsi-driver.x86_64 0:5.1-1.el7 will be installed
    ---> Package myproxy-voms.x86_64 0:6.2.4-1.el7 will be installed
    --> Processing Dependency: myproxy-libs(x86-64) = 6.2.4-1.el7 for package: myproxy-voms-6.2.4-1.el7.x86_64
    --> Processing Dependency: libmyproxy.so.6()(64bit) for package: myproxy-voms-6.2.4-1.el7.x86_64
    ---> Package uberftp.x86_64 0:2.8-2.el7 will be installed
    ---> Package voms.x86_64 0:2.0.14-1.el7 will be installed
    ---> Package voms-clients-cpp.x86_64 0:2.0.14-1.el7 will be installed
    ---> Package yum-plugin-priorities.noarch 0:1.1.31-50.el7 will be installed
    --> Running transaction check
    ---> Package cigetcert.noarch 0:1.16-2.el7 will be installed
    --> Processing Dependency: m2crypto for package: cigetcert-1.16-2.el7.noarch
    --> Processing Dependency: pyOpenSSL for package: cigetcert-1.16-2.el7.noarch
    --> Processing Dependency: python-kerberos for package: cigetcert-1.16-2.el7.noarch
    --> Processing Dependency: python-lxml for package: cigetcert-1.16-2.el7.noarch
    ---> Package globus-callout.x86_64 0:4.1-1.el7 will be installed
    ---> Package globus-common.x86_64 0:18.2-1.el7 will be installed
    ---> Package globus-gsi-cert-utils.x86_64 0:10.2-1.el7 will be installed
    ---> Package globus-gsi-credential.x86_64 0:8.1-1.el7 will be installed
    --> Processing Dependency: libglobus_gsi_callback.so.0()(64bit) for package: globus-gsi-credential-8.1-1.el7.x86_64
    ---> Package globus-gsi-openssl-error.x86_64 0:4.1-1.el7 will be installed
    ---> Package globus-gsi-proxy-ssl.x86_64 0:6.1-1.el7 will be installed
    ---> Package globus-gsi-sysconfig.x86_64 0:9.2-1.el7 will be installed
    ---> Package globus-gssapi-error.x86_64 0:6.1-1.el7 will be installed
    ---> Package globus-gssapi-gsi.x86_64 0:14.10-1.el7 will be installed
    ---> Package globus-io.x86_64 0:12.1-1.el7 will be installed
    ---> Package globus-openssl-module.x86_64 0:5.1-1.el7 will be installed
    ---> Package globus-xio.x86_64 0:6.1-1.el7 will be installed
    ---> Package myproxy-libs.x86_64 0:6.2.4-1.el7 will be installed
    --> Processing Dependency: globus-proxy-utils for package: myproxy-libs-6.2.4-1.el7.x86_64
    --> Running transaction check
    ---> Package globus-gsi-callback.x86_64 0:6.1-1.el7 will be installed
    ---> Package globus-proxy-utils.x86_64 0:7.1-1.el7 will be installed
    ---> Package m2crypto.x86_64 0:0.21.1-17.el7 will be installed
    ---> Package pyOpenSSL.x86_64 0:0.13.1-4.el7 will be installed
    ---> Package python-kerberos.x86_64 0:1.1-15.el7 will be installed
    ---> Package python-lxml.x86_64 0:3.2.1-4.el7 will be installed
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.0.11)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.0.18)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.0.22)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.0.24)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.1.2)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.1.26)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1(LIBXML2_1.1.9)(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libexslt.so.0()(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Processing Dependency: libxslt.so.1()(64bit) for package: python-lxml-3.2.1-4.el7.x86_64
    --> Running transaction check
    ---> Package libxslt.x86_64 0:1.1.28-5.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                                Arch                 Version                     Repository              Size
    ======================================================================================================================
    Installing:
     fermilab-util_kx509                    noarch               3.1-1.el7                   fermilab               3.8 k
     globus-ftp-control                     x86_64               9.4-1.el7                   epel                    77 k
     globus-gsi-proxy-core                  x86_64               9.2-1.el7                   epel                    39 k
     globus-gss-assist                      x86_64               12.2-1.el7                  epel                    38 k
     globus-xio-gsi-driver                  x86_64               5.1-1.el7                   epel                    39 k
     myproxy-voms                           x86_64               6.2.4-1.el7                 epel                    23 k
     uberftp                                x86_64               2.8-2.el7                   epel                    91 k
     voms                                   x86_64               2.0.14-1.el7                epel                   161 k
     voms-clients-cpp                       x86_64               2.0.14-1.el7                epel                   143 k
     yum-plugin-priorities                  noarch               1.1.31-50.el7               sl                      27 k
    Installing for dependencies:
     cigetcert                              noarch               1.16-2.el7                  fermilab                38 k
     globus-callout                         x86_64               4.1-1.el7                   epel                    22 k
     globus-common                          x86_64               18.2-1.el7                  epel                   128 k
     globus-gsi-callback                    x86_64               6.1-1.el7                   epel                    44 k
     globus-gsi-cert-utils                  x86_64               10.2-1.el7                  epel                    24 k
     globus-gsi-credential                  x86_64               8.1-1.el7                   epel                    37 k
     globus-gsi-openssl-error               x86_64               4.1-1.el7                   epel                    20 k
     globus-gsi-proxy-ssl                   x86_64               6.1-1.el7                   epel                    20 k
     globus-gsi-sysconfig                   x86_64               9.2-1.el7                   epel                    33 k
     globus-gssapi-error                    x86_64               6.1-1.el7                   epel                    18 k
     globus-gssapi-gsi                      x86_64               14.10-1.el7                 epel                    73 k
     globus-io                              x86_64               12.1-1.el7                  epel                    44 k
     globus-openssl-module                  x86_64               5.1-1.el7                   epel                    18 k
     globus-proxy-utils                     x86_64               7.1-1.el7                   epel                    55 k
     globus-xio                             x86_64               6.1-1.el7                   epel                   160 k
     libxslt                                x86_64               1.1.28-5.el7                sl                     241 k
     m2crypto                               x86_64               0.21.1-17.el7               sl                     428 k
     myproxy-libs                           x86_64               6.2.4-1.el7                 epel                   131 k
     pyOpenSSL                              x86_64               0.13.1-4.el7                sl                     124 k
     python-kerberos                        x86_64               1.1-15.el7                  sl                      24 k
     python-lxml                            x86_64               3.2.1-4.el7                 sl                     757 k

    Transaction Summary
    ======================================================================================================================
    Install  10 Packages (+21 Dependent packages)

    Total download size: 3.0 M
    Installed size: 9.0 M
    Downloading packages:
    (1/31): cigetcert-1.16-2.el7.noarch.rpm                                                        |  38 kB  00:00:00     
    (2/31): fermilab-util_kx509-3.1-1.el7.noarch.rpm                                               | 3.8 kB  00:00:00     
    (3/31): globus-callout-4.1-1.el7.x86_64.rpm                                                    |  22 kB  00:00:00     
    (4/31): globus-common-18.2-1.el7.x86_64.rpm                                                    | 128 kB  00:00:00     
    (5/31): globus-ftp-control-9.4-1.el7.x86_64.rpm                                                |  77 kB  00:00:00     
    (6/31): globus-gsi-callback-6.1-1.el7.x86_64.rpm                                               |  44 kB  00:00:00     
    (7/31): globus-gsi-cert-utils-10.2-1.el7.x86_64.rpm                                            |  24 kB  00:00:00     
    (8/31): globus-gsi-credential-8.1-1.el7.x86_64.rpm                                             |  37 kB  00:00:00     
    (9/31): globus-gsi-openssl-error-4.1-1.el7.x86_64.rpm                                          |  20 kB  00:00:00     
    (10/31): globus-gsi-proxy-core-9.2-1.el7.x86_64.rpm                                            |  39 kB  00:00:00     
    (11/31): globus-gsi-proxy-ssl-6.1-1.el7.x86_64.rpm                                             |  20 kB  00:00:00     
    (12/31): globus-gsi-sysconfig-9.2-1.el7.x86_64.rpm                                             |  33 kB  00:00:00     
    (13/31): globus-gss-assist-12.2-1.el7.x86_64.rpm                                               |  38 kB  00:00:00     
    (14/31): globus-gssapi-error-6.1-1.el7.x86_64.rpm                                              |  18 kB  00:00:00     
    (15/31): globus-gssapi-gsi-14.10-1.el7.x86_64.rpm                                              |  73 kB  00:00:00     
    (16/31): globus-io-12.1-1.el7.x86_64.rpm                                                       |  44 kB  00:00:00     
    (17/31): globus-openssl-module-5.1-1.el7.x86_64.rpm                                            |  18 kB  00:00:00     
    (18/31): globus-proxy-utils-7.1-1.el7.x86_64.rpm                                               |  55 kB  00:00:00     
    (19/31): globus-xio-6.1-1.el7.x86_64.rpm                                                       | 160 kB  00:00:00     
    (20/31): libxslt-1.1.28-5.el7.x86_64.rpm                                                       | 241 kB  00:00:00     
    (21/31): globus-xio-gsi-driver-5.1-1.el7.x86_64.rpm                                            |  39 kB  00:00:00     
    (22/31): m2crypto-0.21.1-17.el7.x86_64.rpm                                                     | 428 kB  00:00:00     
    (23/31): myproxy-libs-6.2.4-1.el7.x86_64.rpm                                                   | 131 kB  00:00:00     
    (24/31): pyOpenSSL-0.13.1-4.el7.x86_64.rpm                                                     | 124 kB  00:00:00     
    (25/31): python-kerberos-1.1-15.el7.x86_64.rpm                                                 |  24 kB  00:00:00     
    (26/31): myproxy-voms-6.2.4-1.el7.x86_64.rpm                                                   |  23 kB  00:00:00     
    (27/31): python-lxml-3.2.1-4.el7.x86_64.rpm                                                    | 757 kB  00:00:00     
    (28/31): uberftp-2.8-2.el7.x86_64.rpm                                                          |  91 kB  00:00:00     
    (29/31): voms-2.0.14-1.el7.x86_64.rpm                                                          | 161 kB  00:00:00     
    (30/31): yum-plugin-priorities-1.1.31-50.el7.noarch.rpm                                        |  27 kB  00:00:00     
    (31/31): voms-clients-cpp-2.0.14-1.el7.x86_64.rpm                                              | 143 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                 1.6 MB/s | 3.0 MB  00:00:01     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : globus-common-18.2-1.el7.x86_64                                                                   1/31 
      Installing : globus-gsi-openssl-error-4.1-1.el7.x86_64                                                         2/31 
      Installing : globus-gsi-sysconfig-9.2-1.el7.x86_64                                                             3/31 
      Installing : globus-xio-6.1-1.el7.x86_64                                                                       4/31 
      Installing : voms-2.0.14-1.el7.x86_64                                                                          5/31 
      Installing : globus-gsi-proxy-ssl-6.1-1.el7.x86_64                                                             6/31 
      Installing : globus-openssl-module-5.1-1.el7.x86_64                                                            7/31 
      Installing : globus-gsi-cert-utils-10.2-1.el7.x86_64                                                           8/31 
      Installing : globus-gsi-callback-6.1-1.el7.x86_64                                                              9/31 
      Installing : globus-gsi-credential-8.1-1.el7.x86_64                                                           10/31 
      Installing : globus-gsi-proxy-core-9.2-1.el7.x86_64                                                           11/31 
      Installing : globus-gssapi-gsi-14.10-1.el7.x86_64                                                             12/31 
      Installing : voms-clients-cpp-2.0.14-1.el7.x86_64                                                             13/31 
      Installing : globus-callout-4.1-1.el7.x86_64                                                                  14/31 
      Installing : globus-gss-assist-12.2-1.el7.x86_64                                                              15/31 
      Installing : globus-gssapi-error-6.1-1.el7.x86_64                                                             16/31 
      Installing : globus-xio-gsi-driver-5.1-1.el7.x86_64                                                           17/31 
      Installing : globus-io-12.1-1.el7.x86_64                                                                      18/31 
      Installing : globus-proxy-utils-7.1-1.el7.x86_64                                                              19/31 
      Installing : myproxy-libs-6.2.4-1.el7.x86_64                                                                  20/31 
      Installing : pyOpenSSL-0.13.1-4.el7.x86_64                                                                    21/31 
      Installing : libxslt-1.1.28-5.el7.x86_64                                                                      22/31 
      Installing : python-lxml-3.2.1-4.el7.x86_64                                                                   23/31 
      Installing : m2crypto-0.21.1-17.el7.x86_64                                                                    24/31 
      Installing : python-kerberos-1.1-15.el7.x86_64                                                                25/31 
      Installing : cigetcert-1.16-2.el7.noarch                                                                      26/31 
      Installing : fermilab-util_kx509-3.1-1.el7.noarch                                                             27/31 
      Installing : myproxy-voms-6.2.4-1.el7.x86_64                                                                  28/31 
      Installing : globus-ftp-control-9.4-1.el7.x86_64                                                              29/31 
      Installing : uberftp-2.8-2.el7.x86_64                                                                         30/31 
      Installing : yum-plugin-priorities-1.1.31-50.el7.noarch                                                       31/31 
      Verifying  : python-kerberos-1.1-15.el7.x86_64                                                                 1/31 
      Verifying  : globus-gsi-cert-utils-10.2-1.el7.x86_64                                                           2/31 
      Verifying  : globus-gss-assist-12.2-1.el7.x86_64                                                               3/31 
      Verifying  : python-lxml-3.2.1-4.el7.x86_64                                                                    4/31 
      Verifying  : globus-gsi-sysconfig-9.2-1.el7.x86_64                                                             5/31 
      Verifying  : globus-xio-6.1-1.el7.x86_64                                                                       6/31 
      Verifying  : globus-openssl-module-5.1-1.el7.x86_64                                                            7/31 
      Verifying  : globus-gsi-openssl-error-4.1-1.el7.x86_64                                                         8/31 
      Verifying  : globus-gsi-credential-8.1-1.el7.x86_64                                                            9/31 
      Verifying  : globus-proxy-utils-7.1-1.el7.x86_64                                                              10/31 
      Verifying  : yum-plugin-priorities-1.1.31-50.el7.noarch                                                       11/31 
      Verifying  : m2crypto-0.21.1-17.el7.x86_64                                                                    12/31 
      Verifying  : fermilab-util_kx509-3.1-1.el7.noarch                                                             13/31 
      Verifying  : globus-common-18.2-1.el7.x86_64                                                                  14/31 
      Verifying  : globus-ftp-control-9.4-1.el7.x86_64                                                              15/31 
      Verifying  : libxslt-1.1.28-5.el7.x86_64                                                                      16/31 
      Verifying  : uberftp-2.8-2.el7.x86_64                                                                         17/31 
      Verifying  : cigetcert-1.16-2.el7.noarch                                                                      18/31 
      Verifying  : globus-io-12.1-1.el7.x86_64                                                                      19/31 
      Verifying  : pyOpenSSL-0.13.1-4.el7.x86_64                                                                    20/31 
      Verifying  : globus-gssapi-gsi-14.10-1.el7.x86_64                                                             21/31 
      Verifying  : globus-gsi-proxy-ssl-6.1-1.el7.x86_64                                                            22/31 
      Verifying  : globus-gssapi-error-6.1-1.el7.x86_64                                                             23/31 
      Verifying  : myproxy-voms-6.2.4-1.el7.x86_64                                                                  24/31 
      Verifying  : globus-callout-4.1-1.el7.x86_64                                                                  25/31 
      Verifying  : voms-2.0.14-1.el7.x86_64                                                                         26/31 
      Verifying  : globus-gsi-callback-6.1-1.el7.x86_64                                                             27/31 
      Verifying  : voms-clients-cpp-2.0.14-1.el7.x86_64                                                             28/31 
      Verifying  : globus-xio-gsi-driver-5.1-1.el7.x86_64                                                           29/31 
      Verifying  : globus-gsi-proxy-core-9.2-1.el7.x86_64                                                           30/31 
      Verifying  : myproxy-libs-6.2.4-1.el7.x86_64                                                                  31/31 

    Installed:
      fermilab-util_kx509.noarch 0:3.1-1.el7                  globus-ftp-control.x86_64 0:9.4-1.el7                      
      globus-gsi-proxy-core.x86_64 0:9.2-1.el7                globus-gss-assist.x86_64 0:12.2-1.el7                      
      globus-xio-gsi-driver.x86_64 0:5.1-1.el7                myproxy-voms.x86_64 0:6.2.4-1.el7                          
      uberftp.x86_64 0:2.8-2.el7                              voms.x86_64 0:2.0.14-1.el7                                 
      voms-clients-cpp.x86_64 0:2.0.14-1.el7                  yum-plugin-priorities.noarch 0:1.1.31-50.el7               

    Dependency Installed:
      cigetcert.noarch 0:1.16-2.el7                               globus-callout.x86_64 0:4.1-1.el7                       
      globus-common.x86_64 0:18.2-1.el7                           globus-gsi-callback.x86_64 0:6.1-1.el7                  
      globus-gsi-cert-utils.x86_64 0:10.2-1.el7                   globus-gsi-credential.x86_64 0:8.1-1.el7                
      globus-gsi-openssl-error.x86_64 0:4.1-1.el7                 globus-gsi-proxy-ssl.x86_64 0:6.1-1.el7                 
      globus-gsi-sysconfig.x86_64 0:9.2-1.el7                     globus-gssapi-error.x86_64 0:6.1-1.el7                  
      globus-gssapi-gsi.x86_64 0:14.10-1.el7                      globus-io.x86_64 0:12.1-1.el7                           
      globus-openssl-module.x86_64 0:5.1-1.el7                    globus-proxy-utils.x86_64 0:7.1-1.el7                   
      globus-xio.x86_64 0:6.1-1.el7                               libxslt.x86_64 0:1.1.28-5.el7                           
      m2crypto.x86_64 0:0.21.1-17.el7                             myproxy-libs.x86_64 0:6.2.4-1.el7                       
      pyOpenSSL.x86_64 0:0.13.1-4.el7                             python-kerberos.x86_64 0:1.1-15.el7                     
      python-lxml.x86_64 0:3.2.1-4.el7                           

    Complete!
    + rpm -Uvh https://repo.opensciencegrid.org/osg/3.4/osg-3.4-el7-release-latest.rpm
    Retrieving https://repo.opensciencegrid.org/osg/3.4/osg-3.4-el7-release-latest.rpm
    warning: /var/tmp/rpm-tmp.X1Yit8: Header V4 DSA/SHA1 Signature, key ID 824b8603: NOKEY
    Preparing...                          ################################# [100%]
    Updating / installing...
       1:osg-release-3.4-8.osg34.el7      ################################# [100%]
    + yum -y install osg-ca-certs vo-client
    Loaded plugins: priorities
    osg                                                                                            | 3.1 kB  00:00:00     
    osg/x86_64/primary_db                                                                          | 1.3 MB  00:00:00     
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package osg-ca-certs.noarch 0:1.83-1.osg34.el7 will be installed
    ---> Package vo-client.noarch 0:93-1.osg34.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                       Arch                    Version                             Repository            Size
    ======================================================================================================================
    Installing:
     osg-ca-certs                  noarch                  1.83-1.osg34.el7                    osg                  283 k
     vo-client                     noarch                  93-1.osg34.el7                      osg                   27 k

    Transaction Summary
    ======================================================================================================================
    Install  2 Packages

    Total download size: 310 k
    Installed size: 392 k
    Downloading packages:
    warning: /var/cache/yum/x86_64/7/osg/packages/vo-client-93-1.osg34.el7.noarch.rpm: Header V4 DSA/SHA1 Signature, key ID 824b8603: NOKEY
    Public key for vo-client-93-1.osg34.el7.noarch.rpm is not installed
    (1/2): vo-client-93-1.osg34.el7.noarch.rpm                                                     |  27 kB  00:00:00     
    (2/2): osg-ca-certs-1.83-1.osg34.el7.noarch.rpm                                                | 283 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                 1.4 MB/s | 310 kB  00:00:00     
    Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-OSG
    Importing GPG key 0x824B8603:
     Userid     : "OSG Software Team (RPM Signing Key for Koji Packages) <vdt-support@opensciencegrid.org>"
     Fingerprint: 6459 d9d2 aaa9 ab67 a251 fb44 2110 b1c8 824b 8603
     Package    : osg-release-3.4-8.osg34.el7.noarch (installed)
     From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-OSG
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
    Warning: RPMDB altered outside of yum.
      Installing : osg-ca-certs-1.83-1.osg34.el7.noarch                                                               1/2 
      Installing : vo-client-93-1.osg34.el7.noarch                                                                    2/2 
      Verifying  : vo-client-93-1.osg34.el7.noarch                                                                    1/2 
      Verifying  : osg-ca-certs-1.83-1.osg34.el7.noarch                                                               2/2 

    Installed:
      osg-ca-certs.noarch 0:1.83-1.osg34.el7                       vo-client.noarch 0:93-1.osg34.el7                      

    Complete!
    + yum -y install subversion asciidoc bzip2-devel fontconfig-devel freetype-devel gdbm-devel glew-devel ncurses-devel openldap-devel readline-devel autoconf automake libtool swig texinfo tcl-devel tk-devel xz-devel xmlto libcurl-devel libjpeg-turbo-devel libpng-devel libX11-devel libXext-devel libXft-devel libXi-devel libXrender-devel libXt-devel libXpm-devel libXmu-devel mesa-libGL-devel mesa-libGLU-devel perl-DBD-SQLite perl-ExtUtils-MakeMaker libgcc.i686 glibc-devel.i686 libstdc++.i686 libffi-devel
    Loaded plugins: priorities
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package asciidoc.noarch 0:8.6.8-5.el7 will be installed
    --> Processing Dependency: docbook-style-xsl for package: asciidoc-8.6.8-5.el7.noarch
    --> Processing Dependency: source-highlight for package: asciidoc-8.6.8-5.el7.noarch
    ---> Package autoconf.noarch 0:2.69-11.el7 will be installed
    ---> Package automake.noarch 0:1.13.4-3.el7 will be installed
    --> Processing Dependency: perl(TAP::Parser) for package: automake-1.13.4-3.el7.noarch
    --> Processing Dependency: perl(Thread::Queue) for package: automake-1.13.4-3.el7.noarch
    ---> Package bzip2-devel.x86_64 0:1.0.6-13.el7 will be installed
    ---> Package fontconfig-devel.x86_64 0:2.13.0-4.3.el7 will be installed
    --> Processing Dependency: pkgconfig(expat) for package: fontconfig-devel-2.13.0-4.3.el7.x86_64
    ---> Package freetype-devel.x86_64 0:2.8-12.el7_6.1 will be installed
    ---> Package gdbm-devel.x86_64 0:1.10-8.el7 will be installed
    ---> Package glew-devel.x86_64 0:1.10.0-5.el7 will be installed
    --> Processing Dependency: libGLEW = 1.10.0-5.el7 for package: glew-devel-1.10.0-5.el7.x86_64
    --> Processing Dependency: libGLEWmx = 1.10.0-5.el7 for package: glew-devel-1.10.0-5.el7.x86_64
    --> Processing Dependency: libGLEW.so.1.10()(64bit) for package: glew-devel-1.10.0-5.el7.x86_64
    --> Processing Dependency: libGLEWmx.so.1.10()(64bit) for package: glew-devel-1.10.0-5.el7.x86_64
    ---> Package glibc-devel.i686 0:2.17-260.el7_6.6 will be installed
    --> Processing Dependency: libBrokenLocale.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libanl.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libcidn.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libcrypt.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libdl.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libm.so.6 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnsl.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_compat.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_db.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_dns.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_files.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_hesiod.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_nis.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libnss_nisplus.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libresolv.so.2 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: librt.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libthread_db.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    --> Processing Dependency: libutil.so.1 for package: glibc-devel-2.17-260.el7_6.6.i686
    ---> Package libX11-devel.x86_64 0:1.6.5-2.el7 will be installed
    --> Processing Dependency: pkgconfig(xcb) >= 1.11.1 for package: libX11-devel-1.6.5-2.el7.x86_64
    --> Processing Dependency: pkgconfig(kbproto) for package: libX11-devel-1.6.5-2.el7.x86_64
    --> Processing Dependency: pkgconfig(xcb) for package: libX11-devel-1.6.5-2.el7.x86_64
    --> Processing Dependency: pkgconfig(xproto) for package: libX11-devel-1.6.5-2.el7.x86_64
    ---> Package libXext-devel.x86_64 0:1.3.3-3.el7 will be installed
    ---> Package libXft-devel.x86_64 0:2.3.2-2.el7 will be installed
    ---> Package libXi-devel.x86_64 0:1.7.9-1.el7 will be installed
    --> Processing Dependency: pkgconfig(xfixes) for package: libXi-devel-1.7.9-1.el7.x86_64
    ---> Package libXmu-devel.x86_64 0:1.1.2-2.el7 will be installed
    ---> Package libXpm-devel.x86_64 0:3.5.12-1.el7 will be installed
    ---> Package libXrender-devel.x86_64 0:0.9.10-1.el7 will be installed
    ---> Package libXt-devel.x86_64 0:1.1.5-3.el7 will be installed
    --> Processing Dependency: pkgconfig(ice) for package: libXt-devel-1.1.5-3.el7.x86_64
    --> Processing Dependency: pkgconfig(sm) for package: libXt-devel-1.1.5-3.el7.x86_64
    ---> Package libcurl-devel.x86_64 0:7.29.0-51.el7 will be installed
    sl-fastbugs/x86_64/filelists_db                                                                | 1.3 MB  00:00:00     
    sl/x86_64/filelists_db                                                                         | 6.3 MB  00:00:00     
    ---> Package libffi-devel.x86_64 0:3.0.13-18.el7 will be installed
    ---> Package libgcc.i686 0:4.8.5-36.el7_6.2 will be installed
    ---> Package libjpeg-turbo-devel.x86_64 0:1.2.90-6.el7 will be installed
    ---> Package libpng-devel.x86_64 2:1.5.13-7.el7_2 will be installed
    ---> Package libstdc++.i686 0:4.8.5-36.el7_6.2 will be installed
    ---> Package libtool.x86_64 0:2.4.2-22.el7_3 will be installed
    ---> Package mesa-libGL-devel.x86_64 0:18.0.5-4.el7_6 will be installed
    --> Processing Dependency: pkgconfig(libdrm) >= 2.4.75 for package: mesa-libGL-devel-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: pkgconfig(xdamage) >= 1.1 for package: mesa-libGL-devel-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: gl-manpages for package: mesa-libGL-devel-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: libglvnd-devel(x86-64) for package: mesa-libGL-devel-18.0.5-4.el7_6.x86_64
    --> Processing Dependency: pkgconfig(xxf86vm) for package: mesa-libGL-devel-18.0.5-4.el7_6.x86_64
    ---> Package mesa-libGLU-devel.x86_64 0:9.0.0-4.el7 will be installed
    --> Processing Dependency: mesa-libGLU(x86-64) = 9.0.0-4.el7 for package: mesa-libGLU-devel-9.0.0-4.el7.x86_64
    --> Processing Dependency: libGLU.so.1()(64bit) for package: mesa-libGLU-devel-9.0.0-4.el7.x86_64
    ---> Package ncurses-devel.x86_64 0:5.9-14.20130511.el7_4 will be installed
    ---> Package openldap-devel.x86_64 0:2.4.44-21.el7_6 will be installed
    --> Processing Dependency: cyrus-sasl-devel(x86-64) for package: openldap-devel-2.4.44-21.el7_6.x86_64
    ---> Package perl-DBD-SQLite.x86_64 0:1.39-3.el7 will be installed
    --> Processing Dependency: perl(DBI) >= 1.57 for package: perl-DBD-SQLite-1.39-3.el7.x86_64
    ---> Package perl-ExtUtils-MakeMaker.noarch 0:6.68-3.el7 will be installed
    --> Processing Dependency: perl(ExtUtils::Install) for package: perl-ExtUtils-MakeMaker-6.68-3.el7.noarch
    sl-security/x86_64/filelists_db                                                                | 2.3 MB  00:00:00     
    --> Processing Dependency: perl(ExtUtils::Installed) for package: perl-ExtUtils-MakeMaker-6.68-3.el7.noarch
    --> Processing Dependency: perl(ExtUtils::Manifest) for package: perl-ExtUtils-MakeMaker-6.68-3.el7.noarch
    --> Processing Dependency: perl(ExtUtils::Packlist) for package: perl-ExtUtils-MakeMaker-6.68-3.el7.noarch
    ---> Package readline-devel.x86_64 0:6.2-10.el7 will be installed
    ---> Package subversion.x86_64 0:1.7.14-14.el7 will be installed
    --> Processing Dependency: subversion-libs(x86-64) = 1.7.14-14.el7 for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: systemd-sysv for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libapr-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libaprutil-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libneon.so.27()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_client-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_delta-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_diff-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_fs-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_fs_base-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_fs_fs-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_fs_util-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_ra-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_ra_local-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_ra_neon-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_ra_svn-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_repos-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_subr-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    --> Processing Dependency: libsvn_wc-1.so.0()(64bit) for package: subversion-1.7.14-14.el7.x86_64
    ---> Package swig.x86_64 0:2.0.10-5.el7 will be installed
    ---> Package tcl-devel.x86_64 1:8.5.13-8.el7 will be installed
    --> Processing Dependency: tcl = 1:8.5.13-8.el7 for package: 1:tcl-devel-8.5.13-8.el7.x86_64
    ---> Package texinfo.x86_64 0:5.1-5.el7 will be installed
    --> Processing Dependency: perl(Locale::Messages) for package: texinfo-5.1-5.el7.x86_64
    --> Processing Dependency: perl(Text::Unidecode) for package: texinfo-5.1-5.el7.x86_64
    ---> Package tk-devel.x86_64 1:8.5.13-6.el7 will be installed
    --> Processing Dependency: tk = 1:8.5.13-6.el7 for package: 1:tk-devel-8.5.13-6.el7.x86_64
    ---> Package xmlto.x86_64 0:0.0.25-7.el7 will be installed
    --> Processing Dependency: docbook-dtds for package: xmlto-0.0.25-7.el7.x86_64
    --> Processing Dependency: flex for package: xmlto-0.0.25-7.el7.x86_64
    --> Processing Dependency: text-www-browser for package: xmlto-0.0.25-7.el7.x86_64
    ---> Package xz-devel.x86_64 0:5.2.2-1.el7 will be installed
    --> Running transaction check
    ---> Package apr.x86_64 0:1.4.8-3.el7_4.1 will be installed
    ---> Package apr-util.x86_64 0:1.5.2-6.el7 will be installed
    ---> Package cyrus-sasl-devel.x86_64 0:2.1.26-23.el7 will be installed
    --> Processing Dependency: cyrus-sasl(x86-64) = 2.1.26-23.el7 for package: cyrus-sasl-devel-2.1.26-23.el7.x86_64
    ---> Package docbook-dtds.noarch 0:1.0-60.el7 will be installed
    --> Processing Dependency: sgml-common for package: docbook-dtds-1.0-60.el7.noarch
    ---> Package docbook-style-xsl.noarch 0:1.78.1-3.el7 will be installed
    ---> Package expat-devel.x86_64 0:2.1.0-10.el7_3 will be installed
    ---> Package flex.x86_64 0:2.5.37-6.el7 will be installed
    ---> Package gl-manpages.noarch 0:1.1-7.20130122.el7 will be installed
    ---> Package glibc.i686 0:2.17-260.el7_6.6 will be installed
    --> Processing Dependency: libfreebl3.so for package: glibc-2.17-260.el7_6.6.i686
    --> Processing Dependency: libfreebl3.so(NSSRAWHASH_3.12.3) for package: glibc-2.17-260.el7_6.6.i686
    ---> Package libGLEW.x86_64 0:1.10.0-5.el7 will be installed
    ---> Package libGLEWmx.x86_64 0:1.10.0-5.el7 will be installed
    ---> Package libICE-devel.x86_64 0:1.0.9-9.el7 will be installed
    ---> Package libSM-devel.x86_64 0:1.2.2-2.el7 will be installed
    ---> Package libXdamage-devel.x86_64 0:1.1.4-4.1.el7 will be installed
    ---> Package libXfixes-devel.x86_64 0:5.0.3-1.el7 will be installed
    ---> Package libXxf86vm-devel.x86_64 0:1.1.4-1.el7 will be installed
    ---> Package libdrm-devel.x86_64 0:2.4.91-3.el7 will be installed
    ---> Package libglvnd-devel.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    --> Processing Dependency: libglvnd-core-devel(x86-64) = 1:1.0.1-0.8.git5baa1e5.el7 for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libglvnd-gles(x86-64) = 1:1.0.1-0.8.git5baa1e5.el7 for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libglvnd-opengl(x86-64) = 1:1.0.1-0.8.git5baa1e5.el7 for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libGLESv1_CM.so.1()(64bit) for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libGLESv2.so.2()(64bit) for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    --> Processing Dependency: libOpenGL.so.0()(64bit) for package: 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64
    ---> Package libxcb-devel.x86_64 0:1.13-1.el7 will be installed
    --> Processing Dependency: pkgconfig(xau) >= 0.99.2 for package: libxcb-devel-1.13-1.el7.x86_64
    ---> Package lynx.x86_64 0:2.8.8-0.3.dev15.el7 will be installed
    --> Processing Dependency: redhat-indexhtml for package: lynx-2.8.8-0.3.dev15.el7.x86_64
    ---> Package mesa-libGLU.x86_64 0:9.0.0-4.el7 will be installed
    ---> Package neon.x86_64 0:0.30.0-3.el7 will be installed
    --> Processing Dependency: libpakchois.so.0()(64bit) for package: neon-0.30.0-3.el7.x86_64
    ---> Package perl-DBI.x86_64 0:1.627-4.el7 will be installed
    --> Processing Dependency: perl(RPC::PlClient) >= 0.2000 for package: perl-DBI-1.627-4.el7.x86_64
    --> Processing Dependency: perl(RPC::PlServer) >= 0.2001 for package: perl-DBI-1.627-4.el7.x86_64
    ---> Package perl-ExtUtils-Install.noarch 0:1.58-294.el7_6 will be installed
    --> Processing Dependency: perl-devel for package: perl-ExtUtils-Install-1.58-294.el7_6.noarch
    ---> Package perl-ExtUtils-Manifest.noarch 0:1.61-244.el7 will be installed
    ---> Package perl-Test-Harness.noarch 0:3.28-3.el7 will be installed
    ---> Package perl-Text-Unidecode.noarch 0:0.04-20.el7 will be installed
    ---> Package perl-Thread-Queue.noarch 0:3.02-2.el7 will be installed
    ---> Package perl-libintl.x86_64 0:1.20-12.el7 will be installed
    ---> Package source-highlight.x86_64 0:3.1.6-6.el7 will be installed
    --> Processing Dependency: ctags for package: source-highlight-3.1.6-6.el7.x86_64
    --> Processing Dependency: libboost_regex.so.1.53.0()(64bit) for package: source-highlight-3.1.6-6.el7.x86_64
    ---> Package subversion-libs.x86_64 0:1.7.14-14.el7 will be installed
    ---> Package systemd-sysv.x86_64 0:219-62.el7_6.7 will be installed
    ---> Package tcl.x86_64 1:8.5.13-8.el7 will be installed
    ---> Package tk.x86_64 1:8.5.13-6.el7 will be installed
    ---> Package xorg-x11-proto-devel.noarch 0:2018.4-1.el7 will be installed
    --> Running transaction check
    ---> Package boost-regex.x86_64 0:1.53.0-27.el7 will be installed
    --> Processing Dependency: libicudata.so.50()(64bit) for package: boost-regex-1.53.0-27.el7.x86_64
    --> Processing Dependency: libicui18n.so.50()(64bit) for package: boost-regex-1.53.0-27.el7.x86_64
    --> Processing Dependency: libicuuc.so.50()(64bit) for package: boost-regex-1.53.0-27.el7.x86_64
    ---> Package ctags.x86_64 0:5.8-13.el7 will be installed
    ---> Package cyrus-sasl.x86_64 0:2.1.26-23.el7 will be installed
    --> Processing Dependency: /sbin/service for package: cyrus-sasl-2.1.26-23.el7.x86_64
    ---> Package libXau-devel.x86_64 0:1.0.8-2.1.el7 will be installed
    ---> Package libglvnd-core-devel.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    ---> Package libglvnd-gles.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    ---> Package libglvnd-opengl.x86_64 1:1.0.1-0.8.git5baa1e5.el7 will be installed
    ---> Package nss-softokn-freebl.i686 0:3.36.0-5.el7_5 will be installed
    ---> Package pakchois.x86_64 0:0.4-10.el7 will be installed
    ---> Package perl-PlRPC.noarch 0:0.2020-14.el7 will be installed
    --> Processing Dependency: perl(Net::Daemon) >= 0.13 for package: perl-PlRPC-0.2020-14.el7.noarch
    --> Processing Dependency: perl(Net::Daemon::Log) for package: perl-PlRPC-0.2020-14.el7.noarch
    --> Processing Dependency: perl(Net::Daemon::Test) for package: perl-PlRPC-0.2020-14.el7.noarch
    ---> Package perl-devel.x86_64 4:5.16.3-294.el7_6 will be installed
    --> Processing Dependency: libdb-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: perl(ExtUtils::ParseXS) for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
    --> Processing Dependency: systemtap-sdt-devel for package: 4:perl-devel-5.16.3-294.el7_6.x86_64
    ---> Package sgml-common.noarch 0:0.6.3-39.el7 will be installed
    ---> Package sl-indexhtml.noarch 0:7-5.sl7 will be installed
    --> Running transaction check
    ---> Package initscripts.x86_64 0:9.49.46-1.el7 will be installed
    ---> Package libdb-devel.x86_64 0:5.3.21-24.el7 will be installed
    ---> Package libicu.x86_64 0:50.1.2-17.el7 will be installed
    ---> Package perl-ExtUtils-ParseXS.noarch 1:3.18-3.el7 will be installed
    ---> Package perl-Net-Daemon.noarch 0:0.48-5.el7 will be installed
    ---> Package systemtap-sdt-devel.x86_64 0:3.3-3.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                           Arch             Version                               Repository             Size
    ======================================================================================================================
    Installing:
     asciidoc                          noarch           8.6.8-5.el7                           sl                    251 k
     autoconf                          noarch           2.69-11.el7                           sl                    700 k
     automake                          noarch           1.13.4-3.el7                          sl                    678 k
     bzip2-devel                       x86_64           1.0.6-13.el7                          sl                    217 k
     fontconfig-devel                  x86_64           2.13.0-4.3.el7                        sl                    136 k
     freetype-devel                    x86_64           2.8-12.el7_6.1                        sl-fastbugs           391 k
     gdbm-devel                        x86_64           1.10-8.el7                            sl                     46 k
     glew-devel                        x86_64           1.10.0-5.el7                          sl                    171 k
     glibc-devel                       i686             2.17-260.el7_6.6                      sl-fastbugs           1.1 M
     libX11-devel                      x86_64           1.6.5-2.el7                           sl                    971 k
     libXext-devel                     x86_64           1.3.3-3.el7                           sl                     74 k
     libXft-devel                      x86_64           2.3.2-2.el7                           sl                     19 k
     libXi-devel                       x86_64           1.7.9-1.el7                           sl                    104 k
     libXmu-devel                      x86_64           1.1.2-2.el7                           sl                     23 k
     libXpm-devel                      x86_64           3.5.12-1.el7                          sl                     36 k
     libXrender-devel                  x86_64           0.9.10-1.el7                          sl                     16 k
     libXt-devel                       x86_64           1.1.5-3.el7                           sl                    445 k
     libcurl-devel                     x86_64           7.29.0-51.el7                         sl                    292 k
     libffi-devel                      x86_64           3.0.13-18.el7                         sl                     22 k
     libgcc                            i686             4.8.5-36.el7_6.2                      sl-fastbugs           105 k
     libjpeg-turbo-devel               x86_64           1.2.90-6.el7                          sl                     90 k
     libpng-devel                      x86_64           2:1.5.13-7.el7_2                      sl                    121 k
     libstdc++                         i686             4.8.5-36.el7_6.2                      sl-fastbugs           300 k
     libtool                           x86_64           2.4.2-22.el7_3                        sl                    587 k
     mesa-libGL-devel                  x86_64           18.0.5-4.el7_6                        sl-fastbugs           140 k
     mesa-libGLU-devel                 x86_64           9.0.0-4.el7                           sl                    8.1 k
     ncurses-devel                     x86_64           5.9-14.20130511.el7_4                 sl                    712 k
     openldap-devel                    x86_64           2.4.44-21.el7_6                       sl-fastbugs           712 k
     perl-DBD-SQLite                   x86_64           1.39-3.el7                            sl                    1.3 M
     perl-ExtUtils-MakeMaker           noarch           6.68-3.el7                            sl                    274 k
     readline-devel                    x86_64           6.2-10.el7                            sl                    138 k
     subversion                        x86_64           1.7.14-14.el7                         sl                    861 k
     swig                              x86_64           2.0.10-5.el7                          sl                    1.3 M
     tcl-devel                         x86_64           1:8.5.13-8.el7                        sl                    164 k
     texinfo                           x86_64           5.1-5.el7                             sl                    877 k
     tk-devel                          x86_64           1:8.5.13-6.el7                        sl                    487 k
     xmlto                             x86_64           0.0.25-7.el7                          sl                     49 k
     xz-devel                          x86_64           5.2.2-1.el7                           sl                     45 k
    Installing for dependencies:
     apr                               x86_64           1.4.8-3.el7_4.1                       sl                    102 k
     apr-util                          x86_64           1.5.2-6.el7                           sl                     91 k
     boost-regex                       x86_64           1.53.0-27.el7                         sl                    299 k
     ctags                             x86_64           5.8-13.el7                            sl                    154 k
     cyrus-sasl                        x86_64           2.1.26-23.el7                         sl                     85 k
     cyrus-sasl-devel                  x86_64           2.1.26-23.el7                         sl                    286 k
     docbook-dtds                      noarch           1.0-60.el7                            sl                    225 k
     docbook-style-xsl                 noarch           1.78.1-3.el7                          sl                    2.0 M
     expat-devel                       x86_64           2.1.0-10.el7_3                        sl                     56 k
     flex                              x86_64           2.5.37-6.el7                          sl                    280 k
     gl-manpages                       noarch           1.1-7.20130122.el7                    sl                    993 k
     glibc                             i686             2.17-260.el7_6.6                      sl-fastbugs           3.0 M
     initscripts                       x86_64           9.49.46-1.el7                         sl                    414 k
     libGLEW                           x86_64           1.10.0-5.el7                          sl                    133 k
     libGLEWmx                         x86_64           1.10.0-5.el7                          sl                    123 k
     libICE-devel                      x86_64           1.0.9-9.el7                           sl                     49 k
     libSM-devel                       x86_64           1.2.2-2.el7                           sl                     12 k
     libXau-devel                      x86_64           1.0.8-2.1.el7                         sl                     13 k
     libXdamage-devel                  x86_64           1.1.4-4.1.el7                         sl                    8.8 k
     libXfixes-devel                   x86_64           5.0.3-1.el7                           sl                     12 k
     libXxf86vm-devel                  x86_64           1.1.4-1.el7                           sl                     18 k
     libdb-devel                       x86_64           5.3.21-24.el7                         sl                     36 k
     libdrm-devel                      x86_64           2.4.91-3.el7                          sl                    122 k
     libglvnd-core-devel               x86_64           1:1.0.1-0.8.git5baa1e5.el7            sl                     19 k
     libglvnd-devel                    x86_64           1:1.0.1-0.8.git5baa1e5.el7            sl                     11 k
     libglvnd-gles                     x86_64           1:1.0.1-0.8.git5baa1e5.el7            sl                     32 k
     libglvnd-opengl                   x86_64           1:1.0.1-0.8.git5baa1e5.el7            sl                     41 k
     libicu                            x86_64           50.1.2-17.el7                         sl                    6.1 M
     libxcb-devel                      x86_64           1.13-1.el7                            sl                    1.0 M
     lynx                              x86_64           2.8.8-0.3.dev15.el7                   sl                    1.4 M
     mesa-libGLU                       x86_64           9.0.0-4.el7                           sl                    195 k
     neon                              x86_64           0.30.0-3.el7                          sl                    164 k
     nss-softokn-freebl                i686             3.36.0-5.el7_5                        sl                    202 k
     pakchois                          x86_64           0.4-10.el7                            sl                     13 k
     perl-DBI                          x86_64           1.627-4.el7                           sl                    801 k
     perl-ExtUtils-Install             noarch           1.58-294.el7_6                        sl-security            73 k
     perl-ExtUtils-Manifest            noarch           1.61-244.el7                          sl                     30 k
     perl-ExtUtils-ParseXS             noarch           1:3.18-3.el7                          sl                     76 k
     perl-Net-Daemon                   noarch           0.48-5.el7                            sl                     50 k
     perl-PlRPC                        noarch           0.2020-14.el7                         sl                     35 k
     perl-Test-Harness                 noarch           3.28-3.el7                            sl                    301 k
     perl-Text-Unidecode               noarch           0.04-20.el7                           sl                    114 k
     perl-Thread-Queue                 noarch           3.02-2.el7                            sl                     16 k
     perl-devel                        x86_64           4:5.16.3-294.el7_6                    sl-security           420 k
     perl-libintl                      x86_64           1.20-12.el7                           sl                    873 k
     sgml-common                       noarch           0.6.3-39.el7                          sl                     54 k
     sl-indexhtml                      noarch           7-5.sl7                               sl                    104 k
     source-highlight                  x86_64           3.1.6-6.el7                           sl                    611 k
     subversion-libs                   x86_64           1.7.14-14.el7                         sl                    852 k
     systemd-sysv                      x86_64           219-62.el7_6.7                        sl-fastbugs            83 k
     systemtap-sdt-devel               x86_64           3.3-3.el7                             sl                     69 k
     tcl                               x86_64           1:8.5.13-8.el7                        sl                    1.9 M
     tk                                x86_64           1:8.5.13-6.el7                        sl                    1.4 M
     xorg-x11-proto-devel              noarch           2018.4-1.el7                          sl                    256 k

    Transaction Summary
    ======================================================================================================================
    Install  38 Packages (+54 Dependent packages)

    Total download size: 39 M
    Installed size: 149 M
    Downloading packages:
    (1/92): apr-1.4.8-3.el7_4.1.x86_64.rpm                                                         | 102 kB  00:00:00     
    (2/92): apr-util-1.5.2-6.el7.x86_64.rpm                                                        |  91 kB  00:00:00     
    (3/92): boost-regex-1.53.0-27.el7.x86_64.rpm                                                   | 299 kB  00:00:00     
    (4/92): ctags-5.8-13.el7.x86_64.rpm                                                            | 154 kB  00:00:00     
    (5/92): cyrus-sasl-2.1.26-23.el7.x86_64.rpm                                                    |  85 kB  00:00:00     
    (6/92): autoconf-2.69-11.el7.noarch.rpm                                                        | 700 kB  00:00:00     
    (7/92): cyrus-sasl-devel-2.1.26-23.el7.x86_64.rpm                                              | 286 kB  00:00:00     
    (8/92): docbook-dtds-1.0-60.el7.noarch.rpm                                                     | 225 kB  00:00:00     
    (9/92): expat-devel-2.1.0-10.el7_3.x86_64.rpm                                                  |  56 kB  00:00:00     
    (10/92): automake-1.13.4-3.el7.noarch.rpm                                                      | 678 kB  00:00:00     
    (11/92): bzip2-devel-1.0.6-13.el7.x86_64.rpm                                                   | 217 kB  00:00:00     
    (12/92): flex-2.5.37-6.el7.x86_64.rpm                                                          | 280 kB  00:00:00     
    (13/92): asciidoc-8.6.8-5.el7.noarch.rpm                                                       | 251 kB  00:00:00     
    (14/92): fontconfig-devel-2.13.0-4.3.el7.x86_64.rpm                                            | 136 kB  00:00:00     
    (15/92): docbook-style-xsl-1.78.1-3.el7.noarch.rpm                                             | 2.0 MB  00:00:00     
    (16/92): gdbm-devel-1.10-8.el7.x86_64.rpm                                                      |  46 kB  00:00:00     
    (17/92): glew-devel-1.10.0-5.el7.x86_64.rpm                                                    | 171 kB  00:00:00     
    (18/92): initscripts-9.49.46-1.el7.x86_64.rpm                                                  | 414 kB  00:00:00     
    (19/92): freetype-devel-2.8-12.el7_6.1.x86_64.rpm                                              | 391 kB  00:00:00     
    (20/92): libGLEW-1.10.0-5.el7.x86_64.rpm                                                       | 133 kB  00:00:00     
    (21/92): gl-manpages-1.1-7.20130122.el7.noarch.rpm                                             | 993 kB  00:00:00     
    (22/92): libICE-devel-1.0.9-9.el7.x86_64.rpm                                                   |  49 kB  00:00:00     
    (23/92): libX11-devel-1.6.5-2.el7.x86_64.rpm                                                   | 971 kB  00:00:00     
    (24/92): libGLEWmx-1.10.0-5.el7.x86_64.rpm                                                     | 123 kB  00:00:00     
    (25/92): libSM-devel-1.2.2-2.el7.x86_64.rpm                                                    |  12 kB  00:00:00     
    (26/92): libXau-devel-1.0.8-2.1.el7.x86_64.rpm                                                 |  13 kB  00:00:00     
    (27/92): glibc-devel-2.17-260.el7_6.6.i686.rpm                                                 | 1.1 MB  00:00:00     
    (28/92): glibc-2.17-260.el7_6.6.i686.rpm                                                       | 3.0 MB  00:00:00     
    (29/92): libXdamage-devel-1.1.4-4.1.el7.x86_64.rpm                                             | 8.8 kB  00:00:00     
    (30/92): libXfixes-devel-5.0.3-1.el7.x86_64.rpm                                                |  12 kB  00:00:00     
    (31/92): libXft-devel-2.3.2-2.el7.x86_64.rpm                                                   |  19 kB  00:00:00     
    (32/92): libXmu-devel-1.1.2-2.el7.x86_64.rpm                                                   |  23 kB  00:00:00     
    (33/92): libXrender-devel-0.9.10-1.el7.x86_64.rpm                                              |  16 kB  00:00:00     
    (34/92): libXpm-devel-3.5.12-1.el7.x86_64.rpm                                                  |  36 kB  00:00:00     
    (35/92): libXxf86vm-devel-1.1.4-1.el7.x86_64.rpm                                               |  18 kB  00:00:00     
    (36/92): libdb-devel-5.3.21-24.el7.x86_64.rpm                                                  |  36 kB  00:00:00     
    (37/92): libdrm-devel-2.4.91-3.el7.x86_64.rpm                                                  | 122 kB  00:00:00     
    (38/92): libffi-devel-3.0.13-18.el7.x86_64.rpm                                                 |  22 kB  00:00:00     
    (39/92): libgcc-4.8.5-36.el7_6.2.i686.rpm                                                      | 105 kB  00:00:00     
    (40/92): libXt-devel-1.1.5-3.el7.x86_64.rpm                                                    | 445 kB  00:00:00     
    (41/92): libglvnd-core-devel-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                               |  19 kB  00:00:00     
    (42/92): libcurl-devel-7.29.0-51.el7.x86_64.rpm                                                | 292 kB  00:00:00     
    (43/92): libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                    |  11 kB  00:00:00     
    (44/92): libglvnd-gles-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                     |  32 kB  00:00:00     
    (45/92): libglvnd-opengl-1.0.1-0.8.git5baa1e5.el7.x86_64.rpm                                   |  41 kB  00:00:00     
    (46/92): libjpeg-turbo-devel-1.2.90-6.el7.x86_64.rpm                                           |  90 kB  00:00:00     
    (47/92): libXi-devel-1.7.9-1.el7.x86_64.rpm                                                    | 104 kB  00:00:00     
    (48/92): libpng-devel-1.5.13-7.el7_2.x86_64.rpm                                                | 121 kB  00:00:00     
    (49/92): libXext-devel-1.3.3-3.el7.x86_64.rpm                                                  |  74 kB  00:00:00     
    (50/92): libtool-2.4.2-22.el7_3.x86_64.rpm                                                     | 587 kB  00:00:00     
    (51/92): libxcb-devel-1.13-1.el7.x86_64.rpm                                                    | 1.0 MB  00:00:00     
    (52/92): libstdc++-4.8.5-36.el7_6.2.i686.rpm                                                   | 300 kB  00:00:00     
    (53/92): mesa-libGLU-devel-9.0.0-4.el7.x86_64.rpm                                              | 8.1 kB  00:00:00     
    (54/92): libicu-50.1.2-17.el7.x86_64.rpm                                                       | 6.1 MB  00:00:00     
    (55/92): mesa-libGLU-9.0.0-4.el7.x86_64.rpm                                                    | 195 kB  00:00:00     
    (56/92): mesa-libGL-devel-18.0.5-4.el7_6.x86_64.rpm                                            | 140 kB  00:00:00     
    (57/92): ncurses-devel-5.9-14.20130511.el7_4.x86_64.rpm                                        | 712 kB  00:00:00     
    (58/92): lynx-2.8.8-0.3.dev15.el7.x86_64.rpm                                                   | 1.4 MB  00:00:00     
    (59/92): neon-0.30.0-3.el7.x86_64.rpm                                                          | 164 kB  00:00:00     
    (60/92): nss-softokn-freebl-3.36.0-5.el7_5.i686.rpm                                            | 202 kB  00:00:00     
    (61/92): pakchois-0.4-10.el7.x86_64.rpm                                                        |  13 kB  00:00:00     
    (62/92): perl-ExtUtils-MakeMaker-6.68-3.el7.noarch.rpm                                         | 274 kB  00:00:00     
    (63/92): openldap-devel-2.4.44-21.el7_6.x86_64.rpm                                             | 712 kB  00:00:00     
    (64/92): perl-ExtUtils-Manifest-1.61-244.el7.noarch.rpm                                        |  30 kB  00:00:00     
    (65/92): perl-Net-Daemon-0.48-5.el7.noarch.rpm                                                 |  50 kB  00:00:00     
    (66/92): perl-PlRPC-0.2020-14.el7.noarch.rpm                                                   |  35 kB  00:00:00     
    (67/92): perl-ExtUtils-Install-1.58-294.el7_6.noarch.rpm                                       |  73 kB  00:00:00     
    (68/92): perl-ExtUtils-ParseXS-3.18-3.el7.noarch.rpm                                           |  76 kB  00:00:00     
    (69/92): perl-Thread-Queue-3.02-2.el7.noarch.rpm                                               |  16 kB  00:00:00     
    (70/92): perl-Text-Unidecode-0.04-20.el7.noarch.rpm                                            | 114 kB  00:00:00     
    (71/92): perl-Test-Harness-3.28-3.el7.noarch.rpm                                               | 301 kB  00:00:00     
    (72/92): readline-devel-6.2-10.el7.x86_64.rpm                                                  | 138 kB  00:00:00     
    (73/92): perl-DBD-SQLite-1.39-3.el7.x86_64.rpm                                                 | 1.3 MB  00:00:00     
    (74/92): perl-devel-5.16.3-294.el7_6.x86_64.rpm                                                | 420 kB  00:00:00     
    (75/92): sl-indexhtml-7-5.sl7.noarch.rpm                                                       | 104 kB  00:00:00     
    (76/92): sgml-common-0.6.3-39.el7.noarch.rpm                                                   |  54 kB  00:00:00     
    (77/92): source-highlight-3.1.6-6.el7.x86_64.rpm                                               | 611 kB  00:00:00     
    (78/92): subversion-1.7.14-14.el7.x86_64.rpm                                                   | 861 kB  00:00:00     
    (79/92): swig-2.0.10-5.el7.x86_64.rpm                                                          | 1.3 MB  00:00:00     
    (80/92): subversion-libs-1.7.14-14.el7.x86_64.rpm                                              | 852 kB  00:00:00     
    (81/92): perl-libintl-1.20-12.el7.x86_64.rpm                                                   | 873 kB  00:00:00     
    (82/92): perl-DBI-1.627-4.el7.x86_64.rpm                                                       | 801 kB  00:00:00     
    (83/92): systemtap-sdt-devel-3.3-3.el7.x86_64.rpm                                              |  69 kB  00:00:00     
    (84/92): tcl-devel-8.5.13-8.el7.x86_64.rpm                                                     | 164 kB  00:00:00     
    (85/92): systemd-sysv-219-62.el7_6.7.x86_64.rpm                                                |  83 kB  00:00:00     
    (86/92): xmlto-0.0.25-7.el7.x86_64.rpm                                                         |  49 kB  00:00:00     
    (87/92): tcl-8.5.13-8.el7.x86_64.rpm                                                           | 1.9 MB  00:00:00     
    (88/92): xorg-x11-proto-devel-2018.4-1.el7.noarch.rpm                                          | 256 kB  00:00:00     
    (89/92): xz-devel-5.2.2-1.el7.x86_64.rpm                                                       |  45 kB  00:00:00     
    (90/92): tk-devel-8.5.13-6.el7.x86_64.rpm                                                      | 487 kB  00:00:00     
    (91/92): texinfo-5.1-5.el7.x86_64.rpm                                                          | 877 kB  00:00:00     
    (92/92): tk-8.5.13-6.el7.x86_64.rpm                                                            | 1.4 MB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  50 MB/s |  39 MB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : xorg-x11-proto-devel-2018.4-1.el7.noarch                                                          1/92 
      Installing : libICE-devel-1.0.9-9.el7.x86_64                                                                   2/92 
      Installing : gl-manpages-1.1-7.20130122.el7.noarch                                                             3/92 
      Installing : perl-Test-Harness-3.28-3.el7.noarch                                                               4/92 
      Installing : autoconf-2.69-11.el7.noarch                                                                       5/92 
      Installing : libSM-devel-1.2.2-2.el7.x86_64                                                                    6/92 
      Installing : libXau-devel-1.0.8-2.1.el7.x86_64                                                                 7/92 
      Installing : libxcb-devel-1.13-1.el7.x86_64                                                                    8/92 
      Installing : libX11-devel-1.6.5-2.el7.x86_64                                                                   9/92 
      Installing : libXext-devel-1.3.3-3.el7.x86_64                                                                 10/92 
      Installing : libXfixes-devel-5.0.3-1.el7.x86_64                                                               11/92 
      Installing : libXdamage-devel-1.1.4-4.1.el7.x86_64                                                            12/92 
      Installing : libXxf86vm-devel-1.1.4-1.el7.x86_64                                                              13/92 
      Installing : libXrender-devel-0.9.10-1.el7.x86_64                                                             14/92 
      Installing : libXt-devel-1.1.5-3.el7.x86_64                                                                   15/92 
      Installing : perl-Net-Daemon-0.48-5.el7.noarch                                                                16/92 
      Installing : perl-PlRPC-0.2020-14.el7.noarch                                                                  17/92 
      Installing : 2:libpng-devel-1.5.13-7.el7_2.x86_64                                                             18/92 
      Installing : freetype-devel-2.8-12.el7_6.1.x86_64                                                             19/92 
      Installing : expat-devel-2.1.0-10.el7_3.x86_64                                                                20/92 
      Installing : fontconfig-devel-2.13.0-4.3.el7.x86_64                                                           21/92 
      Installing : libXft-devel-2.3.2-2.el7.x86_64                                                                  22/92 
      Installing : perl-Thread-Queue-3.02-2.el7.noarch                                                              23/92 
      Installing : automake-1.13.4-3.el7.noarch                                                                     24/92 
      Installing : systemd-sysv-219-62.el7_6.7.x86_64                                                               25/92 
      Installing : perl-Text-Unidecode-0.04-20.el7.noarch                                                           26/92 
      Installing : sl-indexhtml-7-5.sl7.noarch                                                                      27/92 
      Installing : ncurses-devel-5.9-14.20130511.el7_4.x86_64                                                       28/92 
      Installing : gdbm-devel-1.10-8.el7.x86_64                                                                     29/92 
      Installing : perl-ExtUtils-Manifest-1.61-244.el7.noarch                                                       30/92 
      Installing : systemtap-sdt-devel-3.3-3.el7.x86_64                                                             31/92 
      Installing : sgml-common-0.6.3-39.el7.noarch                                                                  32/92 
      Installing : docbook-dtds-1.0-60.el7.noarch                                                                   33/92 
      Installing : docbook-style-xsl-1.78.1-3.el7.noarch                                                            34/92 
      Installing : 1:libglvnd-core-devel-1.0.1-0.8.git5baa1e5.el7.x86_64                                            35/92 
      Installing : libdb-devel-5.3.21-24.el7.x86_64                                                                 36/92 
      Installing : libdrm-devel-2.4.91-3.el7.x86_64                                                                 37/92 
      Installing : readline-devel-6.2-10.el7.x86_64                                                                 38/92 
      Installing : libtool-2.4.2-22.el7_3.x86_64                                                                    39/92 
      Installing : libXmu-devel-1.1.2-2.el7.x86_64                                                                  40/92 
      Installing : libXi-devel-1.7.9-1.el7.x86_64                                                                   41/92 
      Installing : libffi-devel-3.0.13-18.el7.x86_64                                                                42/92 
      Installing : libcurl-devel-7.29.0-51.el7.x86_64                                                               43/92 
      Installing : xz-devel-5.2.2-1.el7.x86_64                                                                      44/92 
      Installing : libjpeg-turbo-devel-1.2.90-6.el7.x86_64                                                          45/92 
      Installing : bzip2-devel-1.0.6-13.el7.x86_64                                                                  46/92 
      Installing : libgcc-4.8.5-36.el7_6.2.i686                                                                     47/92 
      Installing : nss-softokn-freebl-3.36.0-5.el7_5.i686                                                           48/92 
      Installing : glibc-2.17-260.el7_6.6.i686                                                                      49/92 
      Installing : apr-1.4.8-3.el7_4.1.x86_64                                                                       50/92 
      Installing : mesa-libGLU-9.0.0-4.el7.x86_64                                                                   51/92 
      Installing : apr-util-1.5.2-6.el7.x86_64                                                                      52/92 
      Installing : 1:tcl-8.5.13-8.el7.x86_64                                                                        53/92 
      Installing : 1:tk-8.5.13-6.el7.x86_64                                                                         54/92 
      Installing : 1:tcl-devel-8.5.13-8.el7.x86_64                                                                  55/92 
      Installing : libGLEWmx-1.10.0-5.el7.x86_64                                                                    56/92 
      Installing : libGLEW-1.10.0-5.el7.x86_64                                                                      57/92 
      Installing : perl-DBI-1.627-4.el7.x86_64                                                                      58/92 
      Installing : lynx-2.8.8-0.3.dev15.el7.x86_64                                                                  59/92 
      Installing : initscripts-9.49.46-1.el7.x86_64                                                                 60/92 
      Installing : cyrus-sasl-2.1.26-23.el7.x86_64                                                                  61/92 
      Installing : cyrus-sasl-devel-2.1.26-23.el7.x86_64                                                            62/92 
      Installing : libicu-50.1.2-17.el7.x86_64                                                                      63/92 
      Installing : boost-regex-1.53.0-27.el7.x86_64                                                                 64/92 
      Installing : glibc-devel-2.17-260.el7_6.6.i686                                                                65/92 
      Installing : 1:perl-ExtUtils-ParseXS-3.18-3.el7.noarch                                                        66/92 
      Installing : perl-ExtUtils-MakeMaker-6.68-3.el7.noarch                                                        67/92 
      Installing : perl-ExtUtils-Install-1.58-294.el7_6.noarch                                                      68/92 
      Installing : 4:perl-devel-5.16.3-294.el7_6.x86_64                                                             69/92 
      Installing : flex-2.5.37-6.el7.x86_64                                                                         70/92 
      Installing : pakchois-0.4-10.el7.x86_64                                                                       71/92 
      Installing : neon-0.30.0-3.el7.x86_64                                                                         72/92 
      Installing : subversion-libs-1.7.14-14.el7.x86_64                                                             73/92 
      Installing : ctags-5.8-13.el7.x86_64                                                                          74/92 
      Installing : source-highlight-3.1.6-6.el7.x86_64                                                              75/92 
      Installing : perl-libintl-1.20-12.el7.x86_64                                                                  76/92 
      Installing : 1:libglvnd-gles-1.0.1-0.8.git5baa1e5.el7.x86_64                                                  77/92 
      Installing : 1:libglvnd-opengl-1.0.1-0.8.git5baa1e5.el7.x86_64                                                78/92 
      Installing : 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64                                                 79/92 
      Installing : mesa-libGL-devel-18.0.5-4.el7_6.x86_64                                                           80/92 
      Installing : mesa-libGLU-devel-9.0.0-4.el7.x86_64                                                             81/92 
      Installing : glew-devel-1.10.0-5.el7.x86_64                                                                   82/92 
      Installing : texinfo-5.1-5.el7.x86_64                                                                         83/92 
      Installing : asciidoc-8.6.8-5.el7.noarch                                                                      84/92 
      Installing : subversion-1.7.14-14.el7.x86_64                                                                  85/92 
      Installing : xmlto-0.0.25-7.el7.x86_64                                                                        86/92 
      Installing : openldap-devel-2.4.44-21.el7_6.x86_64                                                            87/92 
      Installing : perl-DBD-SQLite-1.39-3.el7.x86_64                                                                88/92 
      Installing : 1:tk-devel-8.5.13-6.el7.x86_64                                                                   89/92 
      Installing : swig-2.0.10-5.el7.x86_64                                                                         90/92 
      Installing : libXpm-devel-3.5.12-1.el7.x86_64                                                                 91/92 
      Installing : libstdc++-4.8.5-36.el7_6.2.i686                                                                  92/92 
      Verifying  : freetype-devel-2.8-12.el7_6.1.x86_64                                                              1/92 
      Verifying  : libdrm-devel-2.4.91-3.el7.x86_64                                                                  2/92 
      Verifying  : glew-devel-1.10.0-5.el7.x86_64                                                                    3/92 
      Verifying  : libdb-devel-5.3.21-24.el7.x86_64                                                                  4/92 
      Verifying  : bzip2-devel-1.0.6-13.el7.x86_64                                                                   5/92 
      Verifying  : xorg-x11-proto-devel-2018.4-1.el7.noarch                                                          6/92 
      Verifying  : libgcc-4.8.5-36.el7_6.2.i686                                                                      7/92 
      Verifying  : openldap-devel-2.4.44-21.el7_6.x86_64                                                             8/92 
      Verifying  : 1:tk-8.5.13-6.el7.x86_64                                                                          9/92 
      Verifying  : docbook-style-xsl-1.78.1-3.el7.noarch                                                            10/92 
      Verifying  : swig-2.0.10-5.el7.x86_64                                                                         11/92 
      Verifying  : libXrender-devel-0.9.10-1.el7.x86_64                                                             12/92 
      Verifying  : apr-util-1.5.2-6.el7.x86_64                                                                      13/92 
      Verifying  : libXext-devel-1.3.3-3.el7.x86_64                                                                 14/92 
      Verifying  : neon-0.30.0-3.el7.x86_64                                                                         15/92 
      Verifying  : apr-1.4.8-3.el7_4.1.x86_64                                                                       16/92 
      Verifying  : perl-DBI-1.627-4.el7.x86_64                                                                      17/92 
      Verifying  : libXt-devel-1.1.5-3.el7.x86_64                                                                   18/92 
      Verifying  : autoconf-2.69-11.el7.noarch                                                                      19/92 
      Verifying  : cyrus-sasl-2.1.26-23.el7.x86_64                                                                  20/92 
      Verifying  : lynx-2.8.8-0.3.dev15.el7.x86_64                                                                  21/92 
      Verifying  : 4:perl-devel-5.16.3-294.el7_6.x86_64                                                             22/92 
      Verifying  : libXau-devel-1.0.8-2.1.el7.x86_64                                                                23/92 
      Verifying  : texinfo-5.1-5.el7.x86_64                                                                         24/92 
      Verifying  : 1:libglvnd-devel-1.0.1-0.8.git5baa1e5.el7.x86_64                                                 25/92 
      Verifying  : docbook-dtds-1.0-60.el7.noarch                                                                   26/92 
      Verifying  : 1:libglvnd-core-devel-1.0.1-0.8.git5baa1e5.el7.x86_64                                            27/92 
      Verifying  : libjpeg-turbo-devel-1.2.90-6.el7.x86_64                                                          28/92 
      Verifying  : automake-1.13.4-3.el7.noarch                                                                     29/92 
      Verifying  : sgml-common-0.6.3-39.el7.noarch                                                                  30/92 
      Verifying  : perl-ExtUtils-MakeMaker-6.68-3.el7.noarch                                                        31/92 
      Verifying  : initscripts-9.49.46-1.el7.x86_64                                                                 32/92 
      Verifying  : subversion-1.7.14-14.el7.x86_64                                                                  33/92 
      Verifying  : libXpm-devel-3.5.12-1.el7.x86_64                                                                 34/92 
      Verifying  : libGLEWmx-1.10.0-5.el7.x86_64                                                                    35/92 
      Verifying  : source-highlight-3.1.6-6.el7.x86_64                                                              36/92 
      Verifying  : libICE-devel-1.0.9-9.el7.x86_64                                                                  37/92 
      Verifying  : 1:perl-ExtUtils-ParseXS-3.18-3.el7.noarch                                                        38/92 
      Verifying  : perl-ExtUtils-Install-1.58-294.el7_6.noarch                                                      39/92 
      Verifying  : glibc-2.17-260.el7_6.6.i686                                                                      40/92 
      Verifying  : libXfixes-devel-5.0.3-1.el7.x86_64                                                               41/92 
      Verifying  : systemtap-sdt-devel-3.3-3.el7.x86_64                                                             42/92 
      Verifying  : libXft-devel-2.3.2-2.el7.x86_64                                                                  43/92 
      Verifying  : 1:tcl-8.5.13-8.el7.x86_64                                                                        44/92 
      Verifying  : boost-regex-1.53.0-27.el7.x86_64                                                                 45/92 
      Verifying  : perl-ExtUtils-Manifest-1.61-244.el7.noarch                                                       46/92 
      Verifying  : perl-DBD-SQLite-1.39-3.el7.x86_64                                                                47/92 
      Verifying  : xmlto-0.0.25-7.el7.x86_64                                                                        48/92 
      Verifying  : libSM-devel-1.2.2-2.el7.x86_64                                                                   49/92 
      Verifying  : gdbm-devel-1.10-8.el7.x86_64                                                                     50/92 
      Verifying  : fontconfig-devel-2.13.0-4.3.el7.x86_64                                                           51/92 
      Verifying  : perl-Test-Harness-3.28-3.el7.noarch                                                              52/92 
      Verifying  : ncurses-devel-5.9-14.20130511.el7_4.x86_64                                                       53/92 
      Verifying  : libXi-devel-1.7.9-1.el7.x86_64                                                                   54/92 
      Verifying  : libtool-2.4.2-22.el7_3.x86_64                                                                    55/92 
      Verifying  : gl-manpages-1.1-7.20130122.el7.noarch                                                            56/92 
      Verifying  : asciidoc-8.6.8-5.el7.noarch                                                                      57/92 
      Verifying  : libXxf86vm-devel-1.1.4-1.el7.x86_64                                                              58/92 
      Verifying  : libicu-50.1.2-17.el7.x86_64                                                                      59/92 
      Verifying  : glibc-devel-2.17-260.el7_6.6.i686                                                                60/92 
      Verifying  : flex-2.5.37-6.el7.x86_64                                                                         61/92 
      Verifying  : nss-softokn-freebl-3.36.0-5.el7_5.i686                                                           62/92 
      Verifying  : mesa-libGLU-9.0.0-4.el7.x86_64                                                                   63/92 
      Verifying  : sl-indexhtml-7-5.sl7.noarch                                                                      64/92 
      Verifying  : perl-Text-Unidecode-0.04-20.el7.noarch                                                           65/92 
      Verifying  : perl-PlRPC-0.2020-14.el7.noarch                                                                  66/92 
      Verifying  : xz-devel-5.2.2-1.el7.x86_64                                                                      67/92 
      Verifying  : systemd-sysv-219-62.el7_6.7.x86_64                                                               68/92 
      Verifying  : libcurl-devel-7.29.0-51.el7.x86_64                                                               69/92 
      Verifying  : libXmu-devel-1.1.2-2.el7.x86_64                                                                  70/92 
      Verifying  : pakchois-0.4-10.el7.x86_64                                                                       71/92 
      Verifying  : 1:tcl-devel-8.5.13-8.el7.x86_64                                                                  72/92 
      Verifying  : ctags-5.8-13.el7.x86_64                                                                          73/92 
      Verifying  : mesa-libGL-devel-18.0.5-4.el7_6.x86_64                                                           74/92 
      Verifying  : libstdc++-4.8.5-36.el7_6.2.i686                                                                  75/92 
      Verifying  : readline-devel-6.2-10.el7.x86_64                                                                 76/92 
      Verifying  : mesa-libGLU-devel-9.0.0-4.el7.x86_64                                                             77/92 
      Verifying  : libffi-devel-3.0.13-18.el7.x86_64                                                                78/92 
      Verifying  : perl-Thread-Queue-3.02-2.el7.noarch                                                              79/92 
      Verifying  : libXdamage-devel-1.1.4-4.1.el7.x86_64                                                            80/92 
      Verifying  : 1:tk-devel-8.5.13-6.el7.x86_64                                                                   81/92 
      Verifying  : perl-libintl-1.20-12.el7.x86_64                                                                  82/92 
      Verifying  : expat-devel-2.1.0-10.el7_3.x86_64                                                                83/92 
      Verifying  : cyrus-sasl-devel-2.1.26-23.el7.x86_64                                                            84/92 
      Verifying  : 1:libglvnd-gles-1.0.1-0.8.git5baa1e5.el7.x86_64                                                  85/92 
      Verifying  : 2:libpng-devel-1.5.13-7.el7_2.x86_64                                                             86/92 
      Verifying  : libX11-devel-1.6.5-2.el7.x86_64                                                                  87/92 
      Verifying  : perl-Net-Daemon-0.48-5.el7.noarch                                                                88/92 
      Verifying  : 1:libglvnd-opengl-1.0.1-0.8.git5baa1e5.el7.x86_64                                                89/92 
      Verifying  : libxcb-devel-1.13-1.el7.x86_64                                                                   90/92 
      Verifying  : subversion-libs-1.7.14-14.el7.x86_64                                                             91/92 
      Verifying  : libGLEW-1.10.0-5.el7.x86_64                                                                      92/92 

    Installed:
      asciidoc.noarch 0:8.6.8-5.el7                              autoconf.noarch 0:2.69-11.el7                            
      automake.noarch 0:1.13.4-3.el7                             bzip2-devel.x86_64 0:1.0.6-13.el7                        
      fontconfig-devel.x86_64 0:2.13.0-4.3.el7                   freetype-devel.x86_64 0:2.8-12.el7_6.1                   
      gdbm-devel.x86_64 0:1.10-8.el7                             glew-devel.x86_64 0:1.10.0-5.el7                         
      glibc-devel.i686 0:2.17-260.el7_6.6                        libX11-devel.x86_64 0:1.6.5-2.el7                        
      libXext-devel.x86_64 0:1.3.3-3.el7                         libXft-devel.x86_64 0:2.3.2-2.el7                        
      libXi-devel.x86_64 0:1.7.9-1.el7                           libXmu-devel.x86_64 0:1.1.2-2.el7                        
      libXpm-devel.x86_64 0:3.5.12-1.el7                         libXrender-devel.x86_64 0:0.9.10-1.el7                   
      libXt-devel.x86_64 0:1.1.5-3.el7                           libcurl-devel.x86_64 0:7.29.0-51.el7                     
      libffi-devel.x86_64 0:3.0.13-18.el7                        libgcc.i686 0:4.8.5-36.el7_6.2                           
      libjpeg-turbo-devel.x86_64 0:1.2.90-6.el7                  libpng-devel.x86_64 2:1.5.13-7.el7_2                     
      libstdc++.i686 0:4.8.5-36.el7_6.2                          libtool.x86_64 0:2.4.2-22.el7_3                          
      mesa-libGL-devel.x86_64 0:18.0.5-4.el7_6                   mesa-libGLU-devel.x86_64 0:9.0.0-4.el7                   
      ncurses-devel.x86_64 0:5.9-14.20130511.el7_4               openldap-devel.x86_64 0:2.4.44-21.el7_6                  
      perl-DBD-SQLite.x86_64 0:1.39-3.el7                        perl-ExtUtils-MakeMaker.noarch 0:6.68-3.el7              
      readline-devel.x86_64 0:6.2-10.el7                         subversion.x86_64 0:1.7.14-14.el7                        
      swig.x86_64 0:2.0.10-5.el7                                 tcl-devel.x86_64 1:8.5.13-8.el7                          
      texinfo.x86_64 0:5.1-5.el7                                 tk-devel.x86_64 1:8.5.13-6.el7                           
      xmlto.x86_64 0:0.0.25-7.el7                                xz-devel.x86_64 0:5.2.2-1.el7                            

    Dependency Installed:
      apr.x86_64 0:1.4.8-3.el7_4.1                            apr-util.x86_64 0:1.5.2-6.el7                              
      boost-regex.x86_64 0:1.53.0-27.el7                      ctags.x86_64 0:5.8-13.el7                                  
      cyrus-sasl.x86_64 0:2.1.26-23.el7                       cyrus-sasl-devel.x86_64 0:2.1.26-23.el7                    
      docbook-dtds.noarch 0:1.0-60.el7                        docbook-style-xsl.noarch 0:1.78.1-3.el7                    
      expat-devel.x86_64 0:2.1.0-10.el7_3                     flex.x86_64 0:2.5.37-6.el7                                 
      gl-manpages.noarch 0:1.1-7.20130122.el7                 glibc.i686 0:2.17-260.el7_6.6                              
      initscripts.x86_64 0:9.49.46-1.el7                      libGLEW.x86_64 0:1.10.0-5.el7                              
      libGLEWmx.x86_64 0:1.10.0-5.el7                         libICE-devel.x86_64 0:1.0.9-9.el7                          
      libSM-devel.x86_64 0:1.2.2-2.el7                        libXau-devel.x86_64 0:1.0.8-2.1.el7                        
      libXdamage-devel.x86_64 0:1.1.4-4.1.el7                 libXfixes-devel.x86_64 0:5.0.3-1.el7                       
      libXxf86vm-devel.x86_64 0:1.1.4-1.el7                   libdb-devel.x86_64 0:5.3.21-24.el7                         
      libdrm-devel.x86_64 0:2.4.91-3.el7                      libglvnd-core-devel.x86_64 1:1.0.1-0.8.git5baa1e5.el7      
      libglvnd-devel.x86_64 1:1.0.1-0.8.git5baa1e5.el7        libglvnd-gles.x86_64 1:1.0.1-0.8.git5baa1e5.el7            
      libglvnd-opengl.x86_64 1:1.0.1-0.8.git5baa1e5.el7       libicu.x86_64 0:50.1.2-17.el7                              
      libxcb-devel.x86_64 0:1.13-1.el7                        lynx.x86_64 0:2.8.8-0.3.dev15.el7                          
      mesa-libGLU.x86_64 0:9.0.0-4.el7                        neon.x86_64 0:0.30.0-3.el7                                 
      nss-softokn-freebl.i686 0:3.36.0-5.el7_5                pakchois.x86_64 0:0.4-10.el7                               
      perl-DBI.x86_64 0:1.627-4.el7                           perl-ExtUtils-Install.noarch 0:1.58-294.el7_6              
      perl-ExtUtils-Manifest.noarch 0:1.61-244.el7            perl-ExtUtils-ParseXS.noarch 1:3.18-3.el7                  
      perl-Net-Daemon.noarch 0:0.48-5.el7                     perl-PlRPC.noarch 0:0.2020-14.el7                          
      perl-Test-Harness.noarch 0:3.28-3.el7                   perl-Text-Unidecode.noarch 0:0.04-20.el7                   
      perl-Thread-Queue.noarch 0:3.02-2.el7                   perl-devel.x86_64 4:5.16.3-294.el7_6                       
      perl-libintl.x86_64 0:1.20-12.el7                       sgml-common.noarch 0:0.6.3-39.el7                          
      sl-indexhtml.noarch 0:7-5.sl7                           source-highlight.x86_64 0:3.1.6-6.el7                      
      subversion-libs.x86_64 0:1.7.14-14.el7                  systemd-sysv.x86_64 0:219-62.el7_6.7                       
      systemtap-sdt-devel.x86_64 0:3.3-3.el7                  tcl.x86_64 1:8.5.13-8.el7                                  
      tk.x86_64 1:8.5.13-6.el7                                xorg-x11-proto-devel.noarch 0:2018.4-1.el7                 

    Complete!
    + yum -y install libxml2-devel unzip perl-ExtUtils-Embed
    Loaded plugins: priorities
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package libxml2-devel.x86_64 0:2.9.1-6.el7_2.3 will be installed
    ---> Package perl-ExtUtils-Embed.noarch 0:1.30-294.el7_6 will be installed
    ---> Package unzip.x86_64 0:6.0-19.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                           Arch                 Version                       Repository                 Size
    ======================================================================================================================
    Installing:
     libxml2-devel                     x86_64               2.9.1-6.el7_2.3               sl                        1.0 M
     perl-ExtUtils-Embed               noarch               1.30-294.el7_6                sl-security                49 k
     unzip                             x86_64               6.0-19.el7                    sl                        164 k

    Transaction Summary
    ======================================================================================================================
    Install  3 Packages

    Total download size: 1.3 M
    Installed size: 9.2 M
    Downloading packages:
    (1/3): unzip-6.0-19.el7.x86_64.rpm                                                             | 164 kB  00:00:00     
    (2/3): libxml2-devel-2.9.1-6.el7_2.3.x86_64.rpm                                                | 1.0 MB  00:00:00     
    (3/3): perl-ExtUtils-Embed-1.30-294.el7_6.noarch.rpm                                           |  49 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  17 MB/s | 1.3 MB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : unzip-6.0-19.el7.x86_64                                                                            1/3 
      Installing : libxml2-devel-2.9.1-6.el7_2.3.x86_64                                                               2/3 
      Installing : perl-ExtUtils-Embed-1.30-294.el7_6.noarch                                                          3/3 
      Verifying  : perl-ExtUtils-Embed-1.30-294.el7_6.noarch                                                          1/3 
      Verifying  : libxml2-devel-2.9.1-6.el7_2.3.x86_64                                                               2/3 
      Verifying  : unzip-6.0-19.el7.x86_64                                                                            3/3 

    Installed:
      libxml2-devel.x86_64 0:2.9.1-6.el7_2.3   perl-ExtUtils-Embed.noarch 0:1.30-294.el7_6   unzip.x86_64 0:6.0-19.el7  

    Complete!
    + yum -y install ruby ruby-irb java-11-openjdk xterm tcsh
    Loaded plugins: priorities
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package java-11-openjdk.x86_64 1:11.0.4.11-0.el7_6 will be installed
    --> Processing Dependency: java-11-openjdk-headless(x86-64) = 1:11.0.4.11-0.el7_6 for package: 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: xorg-x11-fonts-Type1 for package: 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: libjava.so()(64bit) for package: 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: libjvm.so()(64bit) for package: 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64
    ---> Package ruby.x86_64 0:2.0.0.648-35.el7_6 will be installed
    --> Processing Dependency: ruby-libs(x86-64) = 2.0.0.648-35.el7_6 for package: ruby-2.0.0.648-35.el7_6.x86_64
    --> Processing Dependency: ruby(rubygems) >= 2.0.14.1 for package: ruby-2.0.0.648-35.el7_6.x86_64
    --> Processing Dependency: rubygem(bigdecimal) >= 1.2.0 for package: ruby-2.0.0.648-35.el7_6.x86_64
    --> Processing Dependency: libruby.so.2.0()(64bit) for package: ruby-2.0.0.648-35.el7_6.x86_64
    ---> Package ruby-irb.noarch 0:2.0.0.648-35.el7_6 will be installed
    ---> Package tcsh.x86_64 0:6.18.01-15.el7 will be installed
    ---> Package xterm.x86_64 0:295-3.el7 will be installed
    --> Running transaction check
    ---> Package java-11-openjdk-headless.x86_64 1:11.0.4.11-0.el7_6 will be installed
    --> Processing Dependency: copy-jdk-configs >= 3.3 for package: 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: tzdata-java >= 2015d for package: 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: javapackages-tools for package: 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64
    --> Processing Dependency: lksctp-tools(x86-64) for package: 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64
    ---> Package ruby-libs.x86_64 0:2.0.0.648-35.el7_6 will be installed
    ---> Package rubygem-bigdecimal.x86_64 0:1.2.0-35.el7_6 will be installed
    ---> Package rubygems.noarch 0:2.0.14.1-35.el7_6 will be installed
    --> Processing Dependency: rubygem(io-console) >= 0.4.2 for package: rubygems-2.0.14.1-35.el7_6.noarch
    --> Processing Dependency: rubygem(psych) >= 2.0.0 for package: rubygems-2.0.14.1-35.el7_6.noarch
    --> Processing Dependency: rubygem(rdoc) >= 4.0.0 for package: rubygems-2.0.14.1-35.el7_6.noarch
    ---> Package xorg-x11-fonts-Type1.noarch 0:7.5-9.el7 will be installed
    --> Processing Dependency: ttmkfdir for package: xorg-x11-fonts-Type1-7.5-9.el7.noarch
    --> Processing Dependency: ttmkfdir for package: xorg-x11-fonts-Type1-7.5-9.el7.noarch
    --> Running transaction check
    ---> Package copy-jdk-configs.noarch 0:3.3-10.el7_5 will be installed
    ---> Package javapackages-tools.noarch 0:3.4.1-11.el7 will be installed
    --> Processing Dependency: python-javapackages = 3.4.1-11.el7 for package: javapackages-tools-3.4.1-11.el7.noarch
    ---> Package lksctp-tools.x86_64 0:1.0.17-2.el7 will be installed
    ---> Package rubygem-io-console.x86_64 0:0.4.2-35.el7_6 will be installed
    ---> Package rubygem-psych.x86_64 0:2.0.0-35.el7_6 will be installed
    --> Processing Dependency: libyaml-0.so.2()(64bit) for package: rubygem-psych-2.0.0-35.el7_6.x86_64
    ---> Package rubygem-rdoc.noarch 0:4.0.0-35.el7_6 will be installed
    --> Processing Dependency: rubygem(json) >= 1.7.7 for package: rubygem-rdoc-4.0.0-35.el7_6.noarch
    ---> Package ttmkfdir.x86_64 0:3.0.9-42.el7 will be installed
    ---> Package tzdata-java.noarch 0:2019b-1.el7 will be installed
    --> Running transaction check
    ---> Package libyaml.x86_64 0:0.1.4-11.el7_0 will be installed
    ---> Package python-javapackages.noarch 0:3.4.1-11.el7 will be installed
    ---> Package rubygem-json.x86_64 0:1.7.7-35.el7_6 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                             Arch              Version                           Repository              Size
    ======================================================================================================================
    Installing:
     java-11-openjdk                     x86_64            1:11.0.4.11-0.el7_6               sl-security            189 k
     ruby                                x86_64            2.0.0.648-35.el7_6                sl-security             71 k
     ruby-irb                            noarch            2.0.0.648-35.el7_6                sl-security             92 k
     tcsh                                x86_64            6.18.01-15.el7                    sl                     338 k
     xterm                               x86_64            295-3.el7                         sl                     454 k
    Installing for dependencies:
     copy-jdk-configs                    noarch            3.3-10.el7_5                      sl                      20 k
     java-11-openjdk-headless            x86_64            1:11.0.4.11-0.el7_6               sl-security             32 M
     javapackages-tools                  noarch            3.4.1-11.el7                      sl                      72 k
     libyaml                             x86_64            0.1.4-11.el7_0                    sl                      54 k
     lksctp-tools                        x86_64            1.0.17-2.el7                      sl                      87 k
     python-javapackages                 noarch            3.4.1-11.el7                      sl                      30 k
     ruby-libs                           x86_64            2.0.0.648-35.el7_6                sl-security            2.8 M
     rubygem-bigdecimal                  x86_64            1.2.0-35.el7_6                    sl-security             83 k
     rubygem-io-console                  x86_64            0.4.2-35.el7_6                    sl-security             54 k
     rubygem-json                        x86_64            1.7.7-35.el7_6                    sl-security             79 k
     rubygem-psych                       x86_64            2.0.0-35.el7_6                    sl-security             82 k
     rubygem-rdoc                        noarch            4.0.0-35.el7_6                    sl-security            321 k
     rubygems                            noarch            2.0.14.1-35.el7_6                 sl-security            219 k
     ttmkfdir                            x86_64            3.0.9-42.el7                      sl                      47 k
     tzdata-java                         noarch            2019b-1.el7                       sl-security            180 k
     xorg-x11-fonts-Type1                noarch            7.5-9.el7                         sl                     520 k

    Transaction Summary
    ======================================================================================================================
    Install  5 Packages (+16 Dependent packages)

    Total download size: 38 M
    Installed size: 177 M
    Downloading packages:
    (1/21): copy-jdk-configs-3.3-10.el7_5.noarch.rpm                                               |  20 kB  00:00:00     
    (2/21): lksctp-tools-1.0.17-2.el7.x86_64.rpm                                                   |  87 kB  00:00:00     
    (3/21): python-javapackages-3.4.1-11.el7.noarch.rpm                                            |  30 kB  00:00:00     
    (4/21): java-11-openjdk-11.0.4.11-0.el7_6.x86_64.rpm                                           | 189 kB  00:00:00     
    (5/21): javapackages-tools-3.4.1-11.el7.noarch.rpm                                             |  72 kB  00:00:00     
    (6/21): ruby-irb-2.0.0.648-35.el7_6.noarch.rpm                                                 |  92 kB  00:00:00     
    (7/21): rubygem-bigdecimal-1.2.0-35.el7_6.x86_64.rpm                                           |  83 kB  00:00:00     
    (8/21): rubygem-io-console-0.4.2-35.el7_6.x86_64.rpm                                           |  54 kB  00:00:00     
    (9/21): rubygem-json-1.7.7-35.el7_6.x86_64.rpm                                                 |  79 kB  00:00:00     
    (10/21): rubygem-psych-2.0.0-35.el7_6.x86_64.rpm                                               |  82 kB  00:00:00     
    (11/21): rubygem-rdoc-4.0.0-35.el7_6.noarch.rpm                                                | 321 kB  00:00:00     
    (12/21): rubygems-2.0.14.1-35.el7_6.noarch.rpm                                                 | 219 kB  00:00:00     
    (13/21): libyaml-0.1.4-11.el7_0.x86_64.rpm                                                     |  54 kB  00:00:00     
    (14/21): ttmkfdir-3.0.9-42.el7.x86_64.rpm                                                      |  47 kB  00:00:00     
    (15/21): tcsh-6.18.01-15.el7.x86_64.rpm                                                        | 338 kB  00:00:00     
    (16/21): ruby-libs-2.0.0.648-35.el7_6.x86_64.rpm                                               | 2.8 MB  00:00:00     
    (17/21): xorg-x11-fonts-Type1-7.5-9.el7.noarch.rpm                                             | 520 kB  00:00:00     
    (18/21): tzdata-java-2019b-1.el7.noarch.rpm                                                    | 180 kB  00:00:00     
    (19/21): ruby-2.0.0.648-35.el7_6.x86_64.rpm                                                    |  71 kB  00:00:00     
    (20/21): xterm-295-3.el7.x86_64.rpm                                                            | 454 kB  00:00:00     
    (21/21): java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64.rpm                                 |  32 MB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                  47 MB/s |  38 MB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : ruby-libs-2.0.0.648-35.el7_6.x86_64                                                               1/21 
      Installing : lksctp-tools-1.0.17-2.el7.x86_64                                                                  2/21 
      Installing : libyaml-0.1.4-11.el7_0.x86_64                                                                     3/21 
      Installing : rubygem-bigdecimal-1.2.0-35.el7_6.x86_64                                                          4/21 
      Installing : rubygem-json-1.7.7-35.el7_6.x86_64                                                                5/21 
      Installing : rubygem-io-console-0.4.2-35.el7_6.x86_64                                                          6/21 
      Installing : rubygem-psych-2.0.0-35.el7_6.x86_64                                                               7/21 
      Installing : rubygems-2.0.14.1-35.el7_6.noarch                                                                 8/21 
      Installing : ruby-2.0.0.648-35.el7_6.x86_64                                                                    9/21 
      Installing : ruby-irb-2.0.0.648-35.el7_6.noarch                                                               10/21 
      Installing : rubygem-rdoc-4.0.0-35.el7_6.noarch                                                               11/21 
      Installing : tzdata-java-2019b-1.el7.noarch                                                                   12/21 
      Installing : ttmkfdir-3.0.9-42.el7.x86_64                                                                     13/21 
      Installing : xorg-x11-fonts-Type1-7.5-9.el7.noarch                                                            14/21 
      Installing : python-javapackages-3.4.1-11.el7.noarch                                                          15/21 
      Installing : javapackages-tools-3.4.1-11.el7.noarch                                                           16/21 
      Installing : copy-jdk-configs-3.3-10.el7_5.noarch                                                             17/21 
      Installing : 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64                                              18/21 
      Installing : 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64                                                       19/21 
      Installing : xterm-295-3.el7.x86_64                                                                           20/21 
      Installing : tcsh-6.18.01-15.el7.x86_64                                                                       21/21 
      Verifying  : ruby-2.0.0.648-35.el7_6.x86_64                                                                    1/21 
      Verifying  : copy-jdk-configs-3.3-10.el7_5.noarch                                                              2/21 
      Verifying  : python-javapackages-3.4.1-11.el7.noarch                                                           3/21 
      Verifying  : ttmkfdir-3.0.9-42.el7.x86_64                                                                      4/21 
      Verifying  : tcsh-6.18.01-15.el7.x86_64                                                                        5/21 
      Verifying  : ruby-libs-2.0.0.648-35.el7_6.x86_64                                                               6/21 
      Verifying  : xorg-x11-fonts-Type1-7.5-9.el7.noarch                                                             7/21 
      Verifying  : tzdata-java-2019b-1.el7.noarch                                                                    8/21 
      Verifying  : rubygems-2.0.14.1-35.el7_6.noarch                                                                 9/21 
      Verifying  : rubygem-bigdecimal-1.2.0-35.el7_6.x86_64                                                         10/21 
      Verifying  : 1:java-11-openjdk-headless-11.0.4.11-0.el7_6.x86_64                                              11/21 
      Verifying  : rubygem-json-1.7.7-35.el7_6.x86_64                                                               12/21 
      Verifying  : xterm-295-3.el7.x86_64                                                                           13/21 
      Verifying  : rubygem-io-console-0.4.2-35.el7_6.x86_64                                                         14/21 
      Verifying  : 1:java-11-openjdk-11.0.4.11-0.el7_6.x86_64                                                       15/21 
      Verifying  : rubygem-rdoc-4.0.0-35.el7_6.noarch                                                               16/21 
      Verifying  : javapackages-tools-3.4.1-11.el7.noarch                                                           17/21 
      Verifying  : libyaml-0.1.4-11.el7_0.x86_64                                                                    18/21 
      Verifying  : rubygem-psych-2.0.0-35.el7_6.x86_64                                                              19/21 
      Verifying  : lksctp-tools-1.0.17-2.el7.x86_64                                                                 20/21 
      Verifying  : ruby-irb-2.0.0.648-35.el7_6.noarch                                                               21/21 

    Installed:
      java-11-openjdk.x86_64 1:11.0.4.11-0.el7_6  ruby.x86_64 0:2.0.0.648-35.el7_6  ruby-irb.noarch 0:2.0.0.648-35.el7_6 
      tcsh.x86_64 0:6.18.01-15.el7                xterm.x86_64 0:295-3.el7         

    Dependency Installed:
      copy-jdk-configs.noarch 0:3.3-10.el7_5                java-11-openjdk-headless.x86_64 1:11.0.4.11-0.el7_6           
      javapackages-tools.noarch 0:3.4.1-11.el7              libyaml.x86_64 0:0.1.4-11.el7_0                               
      lksctp-tools.x86_64 0:1.0.17-2.el7                    python-javapackages.noarch 0:3.4.1-11.el7                     
      ruby-libs.x86_64 0:2.0.0.648-35.el7_6                 rubygem-bigdecimal.x86_64 0:1.2.0-35.el7_6                    
      rubygem-io-console.x86_64 0:0.4.2-35.el7_6            rubygem-json.x86_64 0:1.7.7-35.el7_6                          
      rubygem-psych.x86_64 0:2.0.0-35.el7_6                 rubygem-rdoc.noarch 0:4.0.0-35.el7_6                          
      rubygems.noarch 0:2.0.14.1-35.el7_6                   ttmkfdir.x86_64 0:3.0.9-42.el7                                
      tzdata-java.noarch 0:2019b-1.el7                      xorg-x11-fonts-Type1.noarch 0:7.5-9.el7                       

    Complete!
    + yum -y install numactl-libs
    Loaded plugins: priorities
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package numactl-libs.x86_64 0:2.0.9-7.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                         Arch                      Version                        Repository             Size
    ======================================================================================================================
    Installing:
     numactl-libs                    x86_64                    2.0.9-7.el7                    sl                     28 k

    Transaction Summary
    ======================================================================================================================
    Install  1 Package

    Total download size: 28 k
    Installed size: 46 k
    Downloading packages:
    numactl-libs-2.0.9-7.el7.x86_64.rpm                                                            |  28 kB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : numactl-libs-2.0.9-7.el7.x86_64                                                                    1/1 
      Verifying  : numactl-libs-2.0.9-7.el7.x86_64                                                                    1/1 

    Installed:
      numactl-libs.x86_64 0:2.0.9-7.el7                                                                                   

    Complete!
    + yum -y install libconfuse-devel apr-devel
    Loaded plugins: priorities
    66 packages excluded due to repository priority protections
    Resolving Dependencies
    --> Running transaction check
    ---> Package apr-devel.x86_64 0:1.4.8-3.el7_4.1 will be installed
    ---> Package libconfuse-devel.x86_64 0:2.7-7.el7 will be installed
    --> Processing Dependency: libconfuse = 2.7-7.el7 for package: libconfuse-devel-2.7-7.el7.x86_64
    --> Processing Dependency: libconfuse.so.0()(64bit) for package: libconfuse-devel-2.7-7.el7.x86_64
    --> Running transaction check
    ---> Package libconfuse.x86_64 0:2.7-7.el7 will be installed
    --> Finished Dependency Resolution

    Dependencies Resolved

    ======================================================================================================================
     Package                          Arch                   Version                           Repository            Size
    ======================================================================================================================
    Installing:
     apr-devel                        x86_64                 1.4.8-3.el7_4.1                   sl                   187 k
     libconfuse-devel                 x86_64                 2.7-7.el7                         epel                  17 k
    Installing for dependencies:
     libconfuse                       x86_64                 2.7-7.el7                         epel                  80 k

    Transaction Summary
    ======================================================================================================================
    Install  2 Packages (+1 Dependent package)

    Total download size: 284 k
    Installed size: 1.2 M
    Downloading packages:
    (1/3): apr-devel-1.4.8-3.el7_4.1.x86_64.rpm                                                    | 187 kB  00:00:00     
    (2/3): libconfuse-2.7-7.el7.x86_64.rpm                                                         |  80 kB  00:00:00     
    (3/3): libconfuse-devel-2.7-7.el7.x86_64.rpm                                                   |  17 kB  00:00:00     
    ----------------------------------------------------------------------------------------------------------------------
    Total                                                                                 1.0 MB/s | 284 kB  00:00:00     
    Running transaction check
    Running transaction test
    Transaction test succeeded
    Running transaction
      Installing : libconfuse-2.7-7.el7.x86_64                                                                        1/3 
      Installing : libconfuse-devel-2.7-7.el7.x86_64                                                                  2/3 
      Installing : apr-devel-1.4.8-3.el7_4.1.x86_64                                                                   3/3 
      Verifying  : libconfuse-2.7-7.el7.x86_64                                                                        1/3 
      Verifying  : libconfuse-devel-2.7-7.el7.x86_64                                                                  2/3 
      Verifying  : apr-devel-1.4.8-3.el7_4.1.x86_64                                                                   3/3 

    Installed:
      apr-devel.x86_64 0:1.4.8-3.el7_4.1                        libconfuse-devel.x86_64 0:2.7-7.el7                       

    Dependency Installed:
      libconfuse.x86_64 0:2.7-7.el7                                                                                       

    Complete!
    + yum clean all
    Loaded plugins: priorities
    Cleaning repos: epel fermilab osg sl sl-fastbugs sl-security
    + pip install --upgrade pip
    Collecting pip
      Downloading https://files.pythonhosted.org/packages/62/ca/94d32a6516ed197a491d17d46595ce58a83cbb2fca280414e57cd86b84dc/pip-19.2.1-py2.py3-none-any.whl (1.4MB)
        100% |################################| 1.4MB 1.1MB/s 
    Installing collected packages: pip
      Found existing installation: pip 8.1.2
        Uninstalling pip-8.1.2:
          Successfully uninstalled pip-8.1.2
    Successfully installed pip-19.2.1
    + pip install virtualenv
    DEPRECATION: Python 2.7 will reach the end of its life on January 1st, 2020. Please upgrade your Python as Python 2.7 won't be maintained after that date. A future version of pip will drop support for Python 2.7. More details about Python 2 support in pip, can be found at https://pip.pypa.io/en/latest/development/release-process/#python-2-support
    Collecting virtualenv
      Downloading https://files.pythonhosted.org/packages/4d/db/acb67ef8acd1a7c54884eaeb0b60b612c6cc6cce4b3d1bae091b0793e692/virtualenv-16.7.1-py2.py3-none-any.whl (3.3MB)
         |################################| 3.3MB 8.9MB/s 
    Installing collected packages: virtualenv
    Successfully installed virtualenv-16.7.1
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/ups
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/src
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/bin
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/lib
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/include
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/opt
    + for n in ups src bin lib include opt share
    + mkdir -p /usr/local/share
    INFO:    Creating SIF file...
    INFO:    Build complete: artdaq.sif
    --2019-07-25_12:39:45--
    $
  
}}

## start container with re-initialized login environment

Note: entering the container with exec or shell inherits your current
environment which is likely not what you want, so enter the container
with the  
following command:

    singularity exec  artdaq.sif env -i HOME=~ SHELL=$SHELL TERM=$TERM DISPLAY=$DISPLAY $SHELL --login

{{collapse(Output…)

    $ singularity exec  artdaq.sif env -i HOME=~ SHELL=$SHELL TERM=$TERM DISPLAY=$DISPLAY $SHELL --login
    executing .profile
    .profile: changing TERM="xterm-256color" to vt100
    /bin/bash: PATH no dups
    UNALIASING (after /etc/bashrc) ls is aliased to `ls --color=auto'
    UNALIASING (after /etc/bashrc) l. is aliased to `ls -d .* --color=auto'
    UNALIASING (after /etc/bashrc) vi is aliased to `vim'
    --2019-07-25_12:42:28--
    $

  
}}

## get/build demo system

    cd ~/work/artdaqPrj/demo2   # mkdir if appropriate
    rm -fr *;                         : clean;\
    wget https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/tools/quick-mrb-start.sh;\
    chmod +x quick-mrb-start.sh;\
    ./quick-mrb-start.sh    # use the latest tagged version of artdaq_demo

{{collapse(Large amount of output…)

    $ cd ~/work/artdaqPrj/demo2   # mkdir if appropriate
    --2019-07-25_12:55:26--
    $ rm -fr *;                         : clean;\
    > wget https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/tools/quick-mrb-start.sh;\
    > chmod +x quick-mrb-start.sh;\
    > ./quick-mrb-start.sh    # use the latest tagged version of artdaq_demo
    --2019-07-25 12:55:26--  https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/tools/quick-mrb-start.sh
    Resolving cdcvs.fnal.gov (cdcvs.fnal.gov)... 131.225.108.132
    Connecting to cdcvs.fnal.gov (cdcvs.fnal.gov)|131.225.108.132|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: unspecified [text/x-sh]
    Saving to: 'quick-mrb-start.sh'

        [ <=>                                                                         ] 18,768      --.-K/s   in 0s      

    2019-07-25 12:55:26 (42.3 MB/s) - 'quick-mrb-start.sh' saved [18768]

    Cloning cetpkgsupport to determine current OS
    Cloning into 'cetpkgsupport'...
    --2019-07-25 12:55:27--  https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/ups/product_deps
    Resolving cdcvs.fnal.gov (cdcvs.fnal.gov)... 131.225.108.132
    Connecting to cdcvs.fnal.gov (cdcvs.fnal.gov)|131.225.108.132|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: unspecified [application/octet-stream]
    Saving to: 'product_deps'

         0K ..                                                      117M=0s

    2019-07-25 12:55:27 (117 MB/s) - 'product_deps' saved [2168]

    --2019-07-25 12:55:27--  https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/v3_05_00/raw/ups/product_deps
    Resolving cdcvs.fnal.gov (cdcvs.fnal.gov)... 131.225.108.132
    Connecting to cdcvs.fnal.gov (cdcvs.fnal.gov)|131.225.108.132|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: unspecified [application/octet-stream]
    Saving to: 'product_deps'

         0K ..                                                     67.7M=0s

    2019-07-25 12:55:27 (67.7 MB/s) - 'product_deps' saved [2168]

    --2019-07-25 12:55:27--  http://scisoft.fnal.gov/scisoft/bundles/tools/pullProducts
    Resolving scisoft.fnal.gov (scisoft.fnal.gov)... 2620:6a:0:105::105:45, 131.225.105.45
    Connecting to scisoft.fnal.gov (scisoft.fnal.gov)|2620:6a:0:105::105:45|:80... connected.
    HTTP request sent, awaiting response... 301 Moved Permanently
    Location: https://scisoft.fnal.gov/scisoft/bundles/tools/pullProducts [following]
    --2019-07-25 12:55:27--  https://scisoft.fnal.gov/scisoft/bundles/tools/pullProducts
    Connecting to scisoft.fnal.gov (scisoft.fnal.gov)|2620:6a:0:105::105:45|:443... connected.
    HTTP request sent, awaiting response... 200 OK
    Length: 21068 (21K) [text/plain]
    Saving to: 'pullProducts'

         0K .......... ..........                                 100% 76.1M=0s

    2019-07-25 12:55:27 (76.1 MB/s) - 'pullProducts' saved [21068/21068]


    pullProducts 2.02.02
    INFO: looking for artdaq_demo 3.05.00 (v3_05_00) slf7 s67-e15 prof

    INFO: ups will check these product directories:
         ~/work/artdaqPrj/demo2/products

    INFO: pull ups ups-6.0.7-Linux64bit+3.10-2.17.tar.bz2
    INFO: products will be installed in ~/work/artdaqPrj/demo2/products

    INFO: pull / untar TRACE-3.13.13-slf7-x86_64.tar.bz2
    INFO: pull / untar art-2.11.01-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar artdaq-3.05.00-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_core-3.04.16-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_core_demo-1.06.14-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_daqinterface-3.05.00-noarch.tar.bz2
    INFO: pull / untar artdaq_database-1.04.71-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_demo-3.05.00-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_epics_plugin-1.02.07-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_ganglia_plugin-1.02.14-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_mfextensions-1.03.04-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_mpich_plugin-1.00.07-slf7-x86_64-e15-eth-s67-prof.tar.bz2
    INFO: pull / untar artdaq_node_server-1.01.04-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_pcp_mmv_plugin-1.00.00-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar artdaq_utilities-1.04.11-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar boost-1.66.0a-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar canvas-3.03.01-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar canvas_root_io-1.01.05-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar catch-1.11.0-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-5.14.03-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-5.14.04-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-6.00.02-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-6.01.00-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-6.01.01-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.00.02-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.01.00-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.02.01-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.03.01-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.06.04-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.10.00-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.11.00-noarch.tar.bz2
    INFO: pull / untar cetbuildtools-7.12.01-noarch.tar.bz2
    INFO: pull / untar cetlib-3.03.00-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar cetlib_except-1.02.00-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar cetpkgsupport-1.14.01-noarch.tar.bz2
    INFO: pull / untar clhep-2.3.4.6-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar cmake-3.10.1-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.11.4-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.12.1-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.13.1-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.13.2-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.9.0-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.9.2-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.9.5-sl7-x86_64.tar.bz2
    INFO: pull / untar cmake-3.9.6-sl7-x86_64.tar.bz2
    INFO: pull / untar cppunit-1.13.2c-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar epics-3.16.2-sl7-x86_64-e15.tar.bz2
    INFO: pull / untar fftw-3.3.6.pl2-sl7-x86_64-prof.tar.bz2
    INFO: pull / untar fhiclcpp-4.06.07-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar ganglia-3.7.1-sl7-x86_64.tar.bz2
    INFO: pull / untar gcc-6.4.0-sl7-x86_64.tar.bz2
    INFO: pull / untar gdb-8.1-sl7-x86_64.tar.bz2
    INFO: pull / untar git-2.15.1-sl7-x86_64.tar.bz2
    INFO: pull / untar gitflow-1.11.0-noarch.tar.bz2
    INFO: pull / untar gsl-2.4-sl7-x86_64-prof.tar.bz2
    INFO: pull / untar hep_concurrency-1.00.01-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar jemalloc-5.0.1b-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar libxml2-2.9.5-sl7-x86_64-prof.tar.bz2
    INFO: pull / untar messagefacility-2.02.01-slf7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar mongodb-4.0.8a-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar mpich-3.2.1e-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar mrb-3.02.00-noarch.tar.bz2
    INFO: pull / untar mysql_client-5.5.58a-sl7-x86_64-e15.tar.bz2
    INFO: pull / untar ninja-1.8.2-sl7-x86_64.tar.bz2
    INFO: pull / untar nodejs-4.5.0-noarch.tar.bz2
    INFO: pull / untar postgresql-9.6.6a-sl7-x86_64-p2714b.tar.bz2
    INFO: pull / untar pybind11-2.2.1-noarch.tar.bz2
    INFO: pull / untar pythia-6.4.28k-sl7-x86_64-gcc640-prof.tar.bz2
    INFO: pull / untar python-2.7.14b-sl7-x86_64.tar.bz2
    INFO: pull / untar qt-5.12.3-sl7-x86_64-e15.tar.bz2
    INFO: pull / untar range-3.0.3.0-noarch.tar.bz2
    INFO: pull / untar root-6.12.06a-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar smc_compiler-6.6.0-noarch.tar.bz2
    INFO: pull / untar sqlite-3.20.01.00-sl7-x86_64.tar.bz2
    INFO: pull / untar studio-1.01.00-noarch.tar.bz2
    INFO: pull / untar swig-3.0.12d-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar tbb-2018.2a-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar toyExperiment-0.03.17-slf7-x86_64-e15-s67-prof.tar.bz2
    INFO: pull / untar upd-5.0.1-noarch.tar.bz2
    INFO: ups product ups v6_0_7  already exists
    INFO: pull / untar valgrind-3.13.0-sl7-x86_64.tar.bz2
    INFO: pull / untar xmlrpc_c-1.51.03-sl7-x86_64-e15-prof.tar.bz2
    INFO: pull / untar xrootd-4.8.0b-sl7-x86_64-e15-prof.tar.bz2

    building development area for artdaq_demo v3_05_00 -q e15:s67:prof

    MRB_BUILDDIR is ~/work/artdaqPrj/demo2/build_slf7.x86_64
    MRB_SOURCE is ~/work/artdaqPrj/demo2/srcs 
    INFO: cannot find releaseDB/base_dependency_database
          mrb checkDeps and pullDeps may not have complete information

    IMPORTANT: You must type
        source ~/work/artdaqPrj/demo2/localProducts_artdaq_demo_v3_05_00_e15_s67_prof/setup
    NOW and whenever you log in


    MRB_PROJECT=artdaq_demo
    MRB_PROJECT_VERSION=v3_05_00
    MRB_QUALS=e15:s67:prof
    MRB_TOP=~/work/artdaqPrj/demo2
    MRB_SOURCE=~/work/artdaqPrj/demo2/srcs
    MRB_BUILDDIR=~/work/artdaqPrj/demo2/build_slf7.x86_64
    MRB_INSTALL=~/work/artdaqPrj/demo2/localProducts_artdaq_demo_v3_05_00_e15_s67_prof

    PRODUCTS=~/work/artdaqPrj/demo2/localProducts_artdaq_demo_v3_05_00_e15_s67_prof:~/work/artdaqPrj/demo2/products

    Cloning into 'artdaq_core_demo'...
    Note: checking out 'v1_06_14'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by performing another checkout.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -b with the checkout command again. Example:

      git checkout -b <new-branch-name>

    HEAD is now at 3170abd... Fix artdaq_core version
    NOTICE: Adding artdaq_core_demo to CMakeLists.txt file
    Cloning into 'artdaq_demo'...
    Note: checking out 'v3_05_00'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by performing another checkout.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -b with the checkout command again. Example:

      git checkout -b <new-branch-name>

    HEAD is now at 53b72a5... Add Root Core library to link list
    NOTICE: Adding artdaq_demo to CMakeLists.txt file
    Cloning into 'artdaq'...
    Note: checking out 'v3_05_00'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by performing another checkout.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -b with the checkout command again. Example:

      git checkout -b <new-branch-name>

    HEAD is now at d39feac5... Add check on return code for shutdown
    NOTICE: Adding artdaq to CMakeLists.txt file
    The working build directory is ~/work/artdaqPrj/demo2/build_slf7.x86_64
    The source code directory is ~/work/artdaqPrj/demo2/srcs
    ----------- check this block for errors -----------------------
    ----------------------------------------------------------------
    ~/work/artdaqPrj/demo2/build_slf7.x86_64
    calling buildtool -I ~/work/artdaqPrj/demo2/localProducts_artdaq_demo_v3_05_00_e15_s67_prof -b
    INFO: Install prefix = ~/work/artdaqPrj/demo2/localProducts_artdaq_demo_v3_05_00_e15_s67_prof
    INFO: CETPKG_TYPE = Prof

    ------------------------------------
    INFO: Stage cmake.
    ------------------------------------

    -- The C compiler identification is GNU 6.4.0
    -- The CXX compiler identification is GNU 6.4.0
    -- Check for working C compiler: ~/work/artdaqPrj/demo2/products/gcc/v6_4_0/Linux64bit+3.10-2.17/bin/gcc
    -- Check for working C compiler: ~/work/artdaqPrj/demo2/products/gcc/v6_4_0/Linux64bit+3.10-2.17/bin/gcc -- works
    -- Detecting C compiler ABI info
    -- Detecting C compiler ABI info - done
    -- Detecting C compile features
    -- Detecting C compile features - done
    -- Check for working CXX compiler: ~/work/artdaqPrj/demo2/products/gcc/v6_4_0/Linux64bit+3.10-2.17/bin/g++
    -- Check for working CXX compiler: ~/work/artdaqPrj/demo2/products/gcc/v6_4_0/Linux64bit+3.10-2.17/bin/g++ -- works
    -- Detecting CXX compiler ABI info
    -- Detecting CXX compiler ABI info - done
    -- Detecting CXX compile features
    -- Detecting CXX compile features - done
    -- cetbuildtools_BINDIR = ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin
    -- full qual e15:s67:prof reduced to e15:s67
    -- Product is artdaq_core_demo v1_06_14 e15:s67:prof
    -- Module path is ~/work/artdaqPrj/demo2/products/canvas/v3_03_01/Modules;~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/Modules;~/work/artdaqPrj/demo2/products/artdaq_utilities/v1_04_11/Modules
    -- set_install_root: PACKAGE_TOP_DIRECTORY is ~/work/artdaqPrj/demo2/srcs/artdaq_core_demo
    -- cet dot version: 1.06.14
    -- CET_REPORT: ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin/cet_report
    -- Building for Linux slf7 x86_64
    -- Selected diagnostics option VIGILANT
    --    DEFINE (-D): NDEBUG
    -- compiler flags for directory  and below
    --    C++     FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -std=c++98 -Werror -pedantic -std=c++14 -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs -Woverloaded-virtual -Wnon-virtual-dtor -Wdelete-non-virtual-dtor
    --    C       FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -Werror -pedantic -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs
    -- Looking for Boost 1.66.0 COMPONENTS chrono;date_time;filesystem;graph;iostreams;locale;prg_exec_monitor;program_options;random;regex;serialization;system;thread;timer;unit_test_framework;wave;wserialization
    -- Looking for pthread.h
    -- Looking for pthread.h - found
    -- Looking for pthread_create
    -- Looking for pthread_create - not found
    -- Looking for pthread_create in pthreads
    -- Looking for pthread_create in pthreads - not found
    -- Looking for pthread_create in pthread
    -- Looking for pthread_create in pthread - found
    -- Found Threads: TRUE  
    -- Boost version: 1.66.0
    -- Found the following Boost libraries:
    --   chrono
    --   date_time
    --   filesystem
    --   graph
    --   iostreams
    --   locale
    --   prg_exec_monitor
    --   program_options
    --   random
    --   regex
    --   serialization
    --   system
    --   thread
    --   timer
    --   unit_test_framework
    --   wave
    --   wserialization
    --   atomic
    -- find_package(Boost ...) complete
    0: v1_06_14 || v3_05_00
    -- Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE) 
    -- Could NOT find LATEX (missing: LATEX_COMPILER) 
    -- CPACK_PACKAGE_VERSION is 1.06.14
    -- CPACK_PACKAGE_NAME and CPACK_SYSTEM_NAME are artdaq_demo slf7-x86_64-e15-s67-prof
    -- cetbuildtools_BINDIR = ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin
    -- full qual e15:s67:prof reduced to e15:s67
    -- Product is artdaq_demo v3_05_00 e15:s67:prof
    -- Module path is ~/work/artdaqPrj/demo2/products/art/v2_11_01/Modules;~/work/artdaqPrj/demo2/products/canvas/v3_03_01/Modules;~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/Modules;~/work/artdaqPrj/demo2/products/artdaq_utilities/v1_04_11/Modules
    -- set_install_root: PACKAGE_TOP_DIRECTORY is ~/work/artdaqPrj/demo2/srcs/artdaq_demo
    -- cet dot version: 3.05.00
    -- CET_REPORT: ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin/cet_report
    -- Building for Linux slf7 x86_64
    -- Selected diagnostics option VIGILANT
    --    DEFINE (-D): NDEBUG
    -- compiler flags for directory  and below
    --    C++     FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -std=c++98 -Werror -pedantic -std=c++14 -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs -Woverloaded-virtual -Wnon-virtual-dtor -Wdelete-non-virtual-dtor
    --    C       FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -Werror -pedantic -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs
    -- Looking for Boost 1.66.0 COMPONENTS chrono;date_time;filesystem;graph;iostreams;locale;prg_exec_monitor;program_options;random;regex;serialization;system;thread;timer;unit_test_framework;wave;wserialization
    -- Boost version: 1.66.0
    -- Found the following Boost libraries:
    --   chrono
    --   date_time
    --   filesystem
    --   graph
    --   iostreams
    --   locale
    --   prg_exec_monitor
    --   program_options
    --   random
    --   regex
    --   serialization
    --   system
    --   thread
    --   timer
    --   unit_test_framework
    --   wave
    --   wserialization
    --   atomic
    -- find_package(Boost ...) complete
    -DART_HEX_VERSION=0x21101
    -DMESSAGEFACILITY_HEX_VERSION=0x20201
    -DCANVAS_HEX_VERSION=0x30301
    0: v3_05_00 || v3_05_00
    -- Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE) 
    -- Could NOT find LATEX (missing: LATEX_COMPILER) 
    -- CPACK_PACKAGE_VERSION is 3.05.00
    -- CPACK_PACKAGE_NAME and CPACK_SYSTEM_NAME are artdaq_demo slf7-x86_64-e15-s67-prof
    -- cetbuildtools_BINDIR = ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin
    -- full qual e15:s67:prof reduced to e15:s67
    -- Product is artdaq v3_05_00 e15:s67:prof
    -- Module path is ~/work/artdaqPrj/demo2/products/art/v2_11_01/Modules;~/work/artdaqPrj/demo2/products/canvas/v3_03_01/Modules;~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/Modules;~/work/artdaqPrj/demo2/products/artdaq_utilities/v1_04_11/Modules
    -- set_install_root: PACKAGE_TOP_DIRECTORY is ~/work/artdaqPrj/demo2/srcs/artdaq
    -- cet dot version: 3.05.00
    -- CET_REPORT: ~/work/artdaqPrj/demo2/products/cetbuildtools/v7_12_01/bin/cet_report
    -- Building for Linux slf7 x86_64
    -- Selected diagnostics option VIGILANT
    --    DEFINE (-D): NDEBUG
    -- compiler flags for directory  and below
    --    C++     FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -std=c++98 -Werror -pedantic -DRTI_UNIX -DRTI_LINUX -DRTI_64BIT -m64 -std=c++14 -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs -Woverloaded-virtual -Wnon-virtual-dtor -Wdelete-non-virtual-dtor
    --    C       FLAGS: -g -gdwarf-4 -O3 -fno-omit-frame-pointer -Werror -pedantic -DRTI_UNIX -DRTI_LINUX -DRTI_64BIT -m64 -Wall -Werror=return-type -Wextra -Wno-long-long -Winit-self -Wno-unused-local-typedefs
    -- Looking for Boost 1.66.0 COMPONENTS chrono;date_time;filesystem;graph;iostreams;locale;prg_exec_monitor;program_options;random;regex;serialization;system;thread;timer;unit_test_framework;wave;wserialization
    -- Boost version: 1.66.0
    -- Found the following Boost libraries:
    --   chrono
    --   date_time
    --   filesystem
    --   graph
    --   iostreams
    --   locale
    --   prg_exec_monitor
    --   program_options
    --   random
    --   regex
    --   serialization
    --   system
    --   thread
    --   timer
    --   unit_test_framework
    --   wave
    --   wserialization
    --   atomic
    -- find_package(Boost ...) complete
    -DART_HEX_VERSION=0x21101
    -DMESSAGEFACILITY_HEX_VERSION=0x20201
    "NDDSHOME" environment variable not defined; will ignore RTI-DDS code
    0: v3_05_00 || v3_05_00
    -- Could NOT find Doxygen (missing: DOXYGEN_EXECUTABLE) 
    -- Could NOT find LATEX (missing: LATEX_COMPILER) 
    -- CPACK_PACKAGE_VERSION is 3.05.00
    -- CPACK_PACKAGE_NAME and CPACK_SYSTEM_NAME are artdaq_demo slf7-x86_64-e15-s67-prof
    -- Configuring done
    -- Generating done
    -- Build files have been written to: ~/work/artdaqPrj/demo2/build_slf7.x86_64

    ------------------------------------
    INFO: Stage cmake successful.
    ------------------------------------


    ------------------------------------
    INFO: Stage build.
    ------------------------------------

    Scanning dependencies of target +artdaq_demo+fcl+toyDump.fcl
    Scanning dependencies of target artdaq-core-demo_BuildInfo
    Scanning dependencies of target artdaq-demo_BuildInfo
    Scanning dependencies of target artdaq_BuildInfo
    Scanning dependencies of target +artdaq_demo+fcl+wfViewer.fcl
    Scanning dependencies of target +artdaq_demo+fcl+asciiDump.fcl
    Scanning dependencies of target +artdaq_demo+fcl+NthEvent.fcl
    [  0%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/artdaq-demo/ArtModules/fcl/toyDump.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/toyDump.fcl
    Scanning dependencies of target +artdaq_demo+fcl+MisbehaviorTest.fcl
    [  0%] Building CXX object artdaq/artdaq/BuildInfo/CMakeFiles/artdaq_BuildInfo.dir/GetPackageBuildInfo.cc.o
    [  1%] Building CXX object artdaq_core_demo/artdaq-core-demo/BuildInfo/CMakeFiles/artdaq-core-demo_BuildInfo.dir/GetPackageBuildInfo.cc.o
    [  1%] Building CXX object artdaq_demo/artdaq-demo/BuildInfo/CMakeFiles/artdaq-demo_BuildInfo.dir/GetPackageBuildInfo.cc.o
    [  1%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/artdaq-demo/ArtModules/fcl/asciiDump.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/asciiDump.fcl
    [  1%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/artdaq-demo/ArtModules/fcl/wfViewer.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/wfViewer.fcl
    [  2%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/artdaq-demo/RoutingPolicies/fcl/NthEvent.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/NthEvent.fcl
    Scanning dependencies of target artdaq-core-demo_Overlays
    [  2%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/artdaq-demo/RoutingPolicies/fcl/MisbehaviorTest.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/MisbehaviorTest.fcl
    [  2%] Building CXX object artdaq_core_demo/artdaq-core-demo/Overlays/CMakeFiles/artdaq-core-demo_Overlays.dir/AsciiFragment.cc.o
    [  2%] Built target +artdaq_demo+fcl+toyDump.fcl
    [  2%] Built target +artdaq_demo+fcl+wfViewer.fcl
    [  2%] Built target +artdaq_demo+fcl+asciiDump.fcl
    [  2%] Built target +artdaq_demo+fcl+NthEvent.fcl
    [  3%] Building CXX object artdaq_core_demo/artdaq-core-demo/Overlays/CMakeFiles/artdaq-core-demo_Overlays.dir/FragmentType.cc.o
    [  3%] Built target +artdaq_demo+fcl+MisbehaviorTest.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_1Mx300000_binnull4.fcl
    Scanning dependencies of target +artdaq_demo+test+Generators+ToySimulator_t.d+ToySimulator_t.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_root3.fcl
    [  4%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_1Mx300000_binnull4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_1Mx300000_binnull4.fcl
    [  5%] Copying fcl/ToySimulator_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/test/Generators/ToySimulator_t.d/ToySimulator_t.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_root2.fcl
    [  5%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_root3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_root3.fcl
    [  6%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_root2.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_root2.fcl
    [  6%] Built target +artdaq_demo+fcl+test_1Mx300000_binnull4.fcl
    [  6%] Built target +artdaq_demo+test+Generators+ToySimulator_t.d+ToySimulator_t.fcl
    [  6%] Built target +artdaq_demo+fcl+test_10Mx30000_root3.fcl
    [  6%] Built target +artdaq_demo+fcl+test_10Mx30000_root2.fcl
    [  6%] Building CXX object artdaq_core_demo/artdaq-core-demo/Overlays/CMakeFiles/artdaq-core-demo_Overlays.dir/ToyFragment.cc.o
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_binnull3.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_bindirect3.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_binbuf4.fcl
    [  6%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_binnull3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_binnull3.fcl
    [  6%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_binbuf4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_binbuf4.fcl
    [  6%] Linking CXX shared library ../../lib/libartdaq_BuildInfo.so
    [  7%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_bindirect3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_bindirect3.fcl
    [  7%] Linking CXX shared library ../../lib/libartdaq-core-demo_BuildInfo.so
    Scanning dependencies of target artdaq-demo_ArtModules_NthEvent_module
    [  8%] Linking CXX shared library ../../lib/libartdaq-demo_BuildInfo.so
    [  8%] Built target +artdaq_demo+fcl+test_10Mx30000_binbuf4.fcl
    [  8%] Built target +artdaq_demo+fcl+test_10Mx30000_binnull3.fcl
    Scanning dependencies of target artdaq-demo_ArtModules_RootApplication_module
    [  8%] Built target +artdaq_demo+fcl+test_10Mx30000_bindirect3.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx300000_nodisk4.fcl
    [  8%] Building CXX object artdaq_core_demo/artdaq-core-demo/Overlays/CMakeFiles/artdaq-core-demo_Overlays.dir/UDPFragment.cc.o
    [  8%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_NthEvent_module.dir/NthEvent_module.cc.o
    Scanning dependencies of target +artdaq_demo+fcl+splitter.fcl
    [  9%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx300000_nodisk4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx300000_nodisk4.fcl
    [  9%] Built target artdaq_BuildInfo
    [ 10%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_RootApplication_module.dir/RootApplication_module.cc.o
    [ 10%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/splitter.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/splitter.fcl
    Scanning dependencies of target +artdaq_demo+fcl+readRoot.fcl
    [ 10%] Built target artdaq-demo_BuildInfo
    [ 10%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/readRoot.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/readRoot.fcl
    [ 10%] Built target +artdaq_demo+fcl+test_10Mx300000_nodisk4.fcl
    [ 10%] Built target artdaq-core-demo_BuildInfo
    Scanning dependencies of target manage2x2x2System.sh
    [ 10%] Built target +artdaq_demo+fcl+splitter.fcl
    [ 10%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manage2x2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manage2x2x2System.sh
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_root4.fcl
    Scanning dependencies of target +artdaq_demo+fcl+AsciiSimulator.fcl
    [ 10%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_root4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_root4.fcl
    [ 10%] Built target +artdaq_demo+fcl+readRoot.fcl
    Scanning dependencies of target generateAggregatorMain.rb
    [ 11%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/AsciiSimulator.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/AsciiSimulator.fcl
    [ 11%] Built target manage2x2x2System.sh
    Scanning dependencies of target generateFragmentReceiver.rb
    [ 11%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateAggregatorMain.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateAggregatorMain.rb
    [ 12%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateFragmentReceiver.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateFragmentReceiver.rb
    [ 12%] Built target +artdaq_demo+fcl+test_10Mx30000_root4.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_root3null.fcl
    Scanning dependencies of target artdaq_DAQdata
    [ 12%] Built target +artdaq_demo+fcl+AsciiSimulator.fcl
    [ 12%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_root3null.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_root3null.fcl
    Scanning dependencies of target start2x2x4System.sh
    [ 12%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/start2x2x4System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/start2x2x4System.sh
    [ 12%] Built target generateAggregatorMain.rb
    [ 12%] Built target +artdaq_demo+fcl+test_10Mx30000_root3null.fcl
    [ 12%] Built target generateFragmentReceiver.rb
    Scanning dependencies of target generateWFViewer.rb
    Scanning dependencies of target +artdaq_demo+fcl+shmem.fcl
    Scanning dependencies of target start2x2x2System.sh
    [ 13%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateWFViewer.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateWFViewer.rb
    [ 13%] Building CXX object artdaq/artdaq/DAQdata/CMakeFiles/artdaq_DAQdata.dir/Globals.cc.o
    [ 14%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/shmem.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/shmem.fcl
    [ 14%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/start2x2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/start2x2x2System.sh
    [ 14%] Built target start2x2x4System.sh
    Scanning dependencies of target +artdaq_demo+fcl+TransferInputMulticast.fcl
    [ 14%] Built target generateWFViewer.rb
    [ 14%] Built target +artdaq_demo+fcl+shmem.fcl
    [ 14%] Built target start2x2x2System.sh
    [ 14%] Building CXX object artdaq/artdaq/DAQdata/CMakeFiles/artdaq_DAQdata.dir/PortManager.cc.o
    Scanning dependencies of target generateAggregator.rb
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx3000000_nodisk3.fcl
    [ 14%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/TransferInputMulticast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/TransferInputMulticast.fcl
    [ 14%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateAggregator.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateAggregator.rb
    [ 14%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx3000000_nodisk3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx3000000_nodisk3.fcl
    Scanning dependencies of target read_fhicl
    [ 14%] Built target +artdaq_demo+fcl+TransferInputMulticast.fcl
    [ 14%] Built target generateAggregator.rb
    [ 14%] Built target +artdaq_demo+fcl+test_10Mx3000000_nodisk3.fcl
    [ 14%] Building CXX object artdaq/artdaq/DAQdata/CMakeFiles/artdaq_DAQdata.dir/TCPConnect.cc.o
    Scanning dependencies of target manage2x2x4System.sh
    Scanning dependencies of target generateEventBuilderMain.rb
    [ 15%] Building CXX object artdaq_demo/tools/CMakeFiles/read_fhicl.dir/readfhicl.cc.o
    [ 16%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manage2x2x4System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manage2x2x4System.sh
    [ 16%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateEventBuilderMain.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateEventBuilderMain.rb
    Scanning dependencies of target CreateNewFragmentGenerator.rb
    [ 16%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/CreateNewFragmentGenerator.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/CreateNewFragmentGenerator.rb
    [ 16%] Built target generateEventBuilderMain.rb
    [ 16%] Built target manage2x2x4System.sh
    Scanning dependencies of target DemoControl.rb
    Scanning dependencies of target demo_utilities.rb
    [ 16%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/DemoControl.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/DemoControl.rb
    [ 16%] Built target CreateNewFragmentGenerator.rb
    [ 16%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/demo_utilities.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/demo_utilities.rb
    Scanning dependencies of target +artdaq_demo+fcl+WFViewer.fcl
    Scanning dependencies of target startSystem.sh
    [ 17%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/WFViewer.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/WFViewer.fcl
    [ 17%] Built target DemoControl.rb
    [ 17%] Built target demo_utilities.rb
    [ 18%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/startSystem.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/startSystem.sh
    [ 18%] Building CXX object artdaq/artdaq/DAQdata/CMakeFiles/artdaq_DAQdata.dir/TCP_listen_fd.cc.o
    Scanning dependencies of target start2x2System.sh
    [ 18%] Built target +artdaq_demo+fcl+WFViewer.fcl
    [ 19%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/start2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/start2x2System.sh
    Scanning dependencies of target generateEventBuilder.rb
    Scanning dependencies of target setupDemoEnvironment.sh
    [ 19%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateEventBuilder.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateEventBuilder.rb
    [ 19%] Built target startSystem.sh
    [ 19%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/setupDemoEnvironment.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/setupDemoEnvironment.sh
    Scanning dependencies of target +artdaq_demo+fcl+TransferInputShmem.fcl
    [ 19%] Built target start2x2System.sh
    [ 20%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/TransferInputShmem.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/TransferInputShmem.fcl
    [ 20%] Built target generateEventBuilder.rb
    Scanning dependencies of target generateBoardReaderMain.rb
    [ 20%] Built target setupDemoEnvironment.sh
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_binnull4.fcl
    [ 20%] Built target +artdaq_demo+fcl+TransferInputShmem.fcl
    [ 21%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateBoardReaderMain.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateBoardReaderMain.rb
    Scanning dependencies of target +artdaq_demo+fcl+driver_test1.fcl
    [ 21%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_binnull4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_binnull4.fcl
    Scanning dependencies of target +artdaq_demo+fcl+driver.fcl
    [ 22%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver_test1.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver_test1.fcl
    [ 22%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver.fcl
    [ 22%] Built target generateBoardReaderMain.rb
    [ 22%] Built target +artdaq_demo+fcl+test_10Mx30000_binnull4.fcl
    Scanning dependencies of target generateRoutingMasterMain.rb
    Scanning dependencies of target manageSystem.sh
    [ 22%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/generateRoutingMasterMain.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/generateRoutingMasterMain.rb
    [ 23%] Linking CXX shared library ../../lib/libartdaq-core-demo_Overlays.so
    [ 23%] Built target +artdaq_demo+fcl+driver.fcl
    [ 23%] Built target +artdaq_demo+fcl+driver_test1.fcl
    [ 23%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manageSystem.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manageSystem.sh
    Scanning dependencies of target manage2x2x2x2System.sh
    Scanning dependencies of target xt_cmd.sh
    [ 23%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manage2x2x2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manage2x2x2x2System.sh
    [ 24%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/xt_cmd.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/xt_cmd.sh
    [ 24%] Built target generateRoutingMasterMain.rb
    [ 24%] Built target manageSystem.sh
    [ 24%] Built target artdaq-core-demo_Overlays
    Scanning dependencies of target manage2x2System.sh
    [ 24%] Built target manage2x2x2x2System.sh
    [ 24%] Built target xt_cmd.sh
    Scanning dependencies of target +artdaq_demo+fcl+UDPReceiver.fcl
    Scanning dependencies of target RunDriver.rb
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manage2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manage2x2System.sh
    Scanning dependencies of target +artdaq_demo+fcl+driver_test2.fcl
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/UDPReceiver.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/UDPReceiver.fcl
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/RunDriver.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/RunDriver.rb
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver_test2.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver_test2.fcl
    Scanning dependencies of target +artdaq_demo+fcl+multicast.fcl
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/multicast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/multicast.fcl
    [ 25%] Built target manage2x2System.sh
    [ 25%] Built target +artdaq_demo+fcl+driver_test2.fcl
    Scanning dependencies of target manageXxYSystem.sh
    [ 25%] Built target +artdaq_demo+fcl+UDPReceiver.fcl
    [ 25%] Built target RunDriver.rb
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/manageXxYSystem.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/manageXxYSystem.sh
    Scanning dependencies of target makeConfigs.rb
    [ 25%] Built target +artdaq_demo+fcl+multicast.fcl
    Scanning dependencies of target +artdaq_demo+fcl+test_10Mx30000_binbuf3.fcl
    Scanning dependencies of target multi_udp_send_artdaq.py
    Scanning dependencies of target run_demo.sh
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/makeConfigs.rb to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/makeConfigs.rb
    [ 25%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/test_10Mx30000_binbuf3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/test_10Mx30000_binbuf3.fcl
    [ 26%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/run_demo.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/run_demo.sh
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/multi_udp_send_artdaq.py to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/multi_udp_send_artdaq.py
    [ 27%] Built target manageXxYSystem.sh
    [ 27%] Built target +artdaq_demo+fcl+test_10Mx30000_binbuf3.fcl
    Scanning dependencies of target startXxYSystem.sh
    [ 27%] Built target makeConfigs.rb
    [ 27%] Built target run_demo.sh
    Scanning dependencies of target +artdaq_demo+fcl+DemoDriverNoDisk.fcl
    [ 27%] Built target multi_udp_send_artdaq.py
    Scanning dependencies of target +artdaq_demo+fcl+DemoDriverWithDisk.fcl
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/startXxYSystem.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/startXxYSystem.sh
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/DemoDriverNoDisk.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/DemoDriverNoDisk.fcl
    Scanning dependencies of target start2x2x2x2System.sh
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/DemoDriverWithDisk.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/DemoDriverWithDisk.fcl
    Scanning dependencies of target +artdaq_demo+fcl+ToySimulator.fcl
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/start2x2x2x2System.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/bin/start2x2x2x2System.sh
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/ToySimulator.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/ToySimulator.fcl
    [ 27%] Built target +artdaq_demo+fcl+DemoDriverNoDisk.fcl
    Scanning dependencies of target +artdaq_demo+fcl+driver_test1a.fcl
    [ 27%] Built target startXxYSystem.sh
    [ 27%] Built target +artdaq_demo+fcl+DemoDriverWithDisk.fcl
    [ 27%] Built target start2x2x2x2System.sh
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver_test1a.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver_test1a.fcl
    [ 27%] Built target +artdaq_demo+fcl+ToySimulator.fcl
    Scanning dependencies of target +artdaq_demo+fcl+driver_test3.fcl
    Scanning dependencies of target +artdaq_demo+fcl+TransferInputShmemWithDelay.fcl
    Scanning dependencies of target +artdaq_demo+fcl+driver_test4.fcl
    Scanning dependencies of target +artdaq+test+DAQrate+requestsender.d+requestsender.fcl
    [ 27%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/TransferInputShmemWithDelay.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/TransferInputShmemWithDelay.fcl
    [ 28%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver_test3.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver_test3.fcl
    [ 28%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq_demo/tools/fcl/driver_test4.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq_demo/fcl/driver_test4.fcl
    [ 28%] Built target +artdaq_demo+fcl+driver_test1a.fcl
    [ 29%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/DAQrate/requestsender.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/DAQrate/requestsender.d/requestsender.fcl
    Scanning dependencies of target +artdaq+test+ArtModules+daq_flow_t.d+daq_flow_t.fcl
    [ 29%] Built target +artdaq_demo+fcl+driver_test3.fcl
    [ 29%] Built target +artdaq_demo+fcl+driver_test4.fcl
    [ 29%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/ArtModules/daq_flow_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/ArtModules/daq_flow_t.d/daq_flow_t.fcl
    [ 29%] Built target +artdaq_demo+fcl+TransferInputShmemWithDelay.fcl
    Scanning dependencies of target +artdaq+test+ArtModules+reconfigure_t.d+daq_flow_t.fcl
    Scanning dependencies of target +artdaq+test+ArtModules+driver_t.d+driver_t.fcl
    [ 29%] Built target +artdaq+test+DAQrate+requestsender.d+requestsender.fcl
    Scanning dependencies of target +artdaq+test+ArtModules+read_files_t.d+read_files_t.fcl
    [ 30%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/ArtModules/driver_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/ArtModules/driver_t.d/driver_t.fcl
    [ 30%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/ArtModules/daq_flow_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/ArtModules/reconfigure_t.d/daq_flow_t.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_complex.d+transfer_driver_tcp_complex.fcl
    [ 30%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/ArtModules/read_files_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/ArtModules/read_files_t.d/read_files_t.fcl
    [ 31%] Copying fcl/transfer_driver_tcp_complex.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_complex.d/transfer_driver_tcp_complex.fcl
    [ 31%] Built target +artdaq+test+ArtModules+daq_flow_t.d+daq_flow_t.fcl
    [ 31%] Built target +artdaq+test+ArtModules+reconfigure_t.d+daq_flow_t.fcl
    [ 31%] Built target +artdaq+test+ArtModules+driver_t.d+driver_t.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_validate_t.d+transfer_driver_tcp_validate.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_nonblocking_t.d+transfer_driver_shmem_nonblocking.fcl
    [ 32%] Copying fcl/transfer_driver_tcp_validate.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_validate_t.d/transfer_driver_tcp_validate.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_nonblocking_t.d+transfer_driver_tcp_nonblocking.fcl
    [ 32%] Built target +artdaq+test+ArtModules+read_files_t.d+read_files_t.fcl
    [ 33%] Copying fcl/transfer_driver_shmem_nonblocking.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_nonblocking_t.d/transfer_driver_shmem_nonblocking.fcl
    [ 33%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_complex.d+transfer_driver_tcp_complex.fcl
    [ 33%] Copying fcl/transfer_driver_tcp_nonblocking.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_nonblocking_t.d/transfer_driver_tcp_nonblocking.fcl
    [ 33%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_validate_t.d+transfer_driver_tcp_validate.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_t.d+transfer_driver_tcp.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_t.d+transfer_driver_shmem.fcl
    Scanning dependencies of target runTransferTest.sh
    [ 33%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_nonblocking_t.d+transfer_driver_tcp_nonblocking.fcl
    [ 33%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_nonblocking_t.d+transfer_driver_shmem_nonblocking.fcl
    [ 33%] Copying fcl/transfer_driver_tcp.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_t.d/transfer_driver_tcp.fcl
    [ 33%] Copying fcl/transfer_driver_shmem.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_t.d/transfer_driver_shmem.fcl
    [ 33%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/test/TransferPlugins/runTransferTest.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/bin/runTransferTest.sh
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_empty_t.d+transfer_driver_tcp_empty.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_nonblocking_broadcast_t.d+transfer_driver_tcp_nonblocking_broadcast.fcl
    [ 33%] Copying fcl/transfer_driver_tcp_empty.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_empty_t.d/transfer_driver_tcp_empty.fcl
    [ 33%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_t.d+transfer_driver_tcp.fcl
    [ 34%] Copying fcl/transfer_driver_tcp_nonblocking_broadcast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_nonblocking_broadcast_t.d/transfer_driver_tcp_nonblocking_broadcast.fcl
    [ 34%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_t.d+transfer_driver_shmem.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_empty_t.d+transfer_driver_shmem_empty.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_validate_t.d+transfer_driver_shmem_validate.fcl
    [ 34%] Copying fcl/transfer_driver_shmem_empty.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_empty_t.d/transfer_driver_shmem_empty.fcl
    [ 34%] Built target runTransferTest.sh
    [ 34%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_empty_t.d+transfer_driver_tcp_empty.fcl
    [ 34%] Copying fcl/transfer_driver_shmem_validate.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_validate_t.d/transfer_driver_shmem_validate.fcl
    [ 34%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_nonblocking_broadcast_t.d+transfer_driver_tcp_nonblocking_broadcast.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_complex.d+transfer_driver_shmem_complex.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_nonblocking_broadcast_t.d+transfer_driver_shmem_nonblocking_broadcast.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_multi.d+transfer_driver_tcp_multi.fcl
    [ 34%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_empty_t.d+transfer_driver_shmem_empty.fcl
    [ 34%] Copying fcl/transfer_driver_shmem_nonblocking_broadcast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_nonblocking_broadcast_t.d/transfer_driver_shmem_nonblocking_broadcast.fcl
    [ 35%] Copying fcl/transfer_driver_shmem_complex.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_complex.d/transfer_driver_shmem_complex.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_validate_t.d+transfer_driver_shmem_validate.fcl
    [ 35%] Copying fcl/transfer_driver_tcp_multi.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_multi.d/transfer_driver_tcp_multi.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_tcp_broadcast_t.d+transfer_driver_tcp_broadcast.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_nonblocking_broadcast_t.d+transfer_driver_shmem_nonblocking_broadcast.fcl
    [ 35%] Copying fcl/transfer_driver_tcp_broadcast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_tcp_broadcast_t.d/transfer_driver_tcp_broadcast.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_complex.d+transfer_driver_shmem_complex.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_multi.d+transfer_driver_tcp_multi.fcl
    Scanning dependencies of target +artdaq+test+TransferPlugins+transfer_driver_shmem_broadcast_t.d+transfer_driver_shmem_broadcast.fcl
    [ 35%] Copying fcl/transfer_driver_shmem_broadcast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/TransferPlugins/transfer_driver_shmem_broadcast_t.d/transfer_driver_shmem_broadcast.fcl
    Scanning dependencies of target +artdaq+test+ExternalComms+commander_test_xmlrpc_t.d+xmlrpc_commander_test.fcl
    Scanning dependencies of target +artdaq+fcl+verboseRawEventDump.fcl
    [ 35%] Copying fcl/xmlrpc_commander_test.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/test/ExternalComms/commander_test_xmlrpc_t.d/xmlrpc_commander_test.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_tcp_broadcast_t.d+transfer_driver_tcp_broadcast.fcl
    [ 35%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/verboseRawEventDump.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/verboseRawEventDump.fcl
    [ 35%] Built target +artdaq+test+TransferPlugins+transfer_driver_shmem_broadcast_t.d+transfer_driver_shmem_broadcast.fcl
    [ 35%] Built target +artdaq+test+ExternalComms+commander_test_xmlrpc_t.d+xmlrpc_commander_test.fcl
    [ 35%] Built target +artdaq+fcl+verboseRawEventDump.fcl
    Scanning dependencies of target +artdaq+fcl+RandomDelayFilter.fcl
    [ 36%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/RandomDelayFilter.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/RandomDelayFilter.fcl
    [ 36%] Built target +artdaq+fcl+RandomDelayFilter.fcl
    Scanning dependencies of target +artdaq+fcl+printBuildInfo.fcl
    [ 36%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/printBuildInfo.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/printBuildInfo.fcl
    Scanning dependencies of target MetricManager_t
    Scanning dependencies of target artdaq_ArtModules_PrintBuildInfo_module
    [ 37%] Building CXX object artdaq/test/Plugins/CMakeFiles/MetricManager_t.dir/MetricManager_t.cc.o
    [ 37%] Built target +artdaq+fcl+printBuildInfo.fcl
    Scanning dependencies of target artdaq_ArtModules_EventDump_module
    Scanning dependencies of target artdaq_ArtModules_MissingDataCheck_module
    [ 37%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_PrintBuildInfo_module.dir/PrintBuildInfo_module.cc.o
    Scanning dependencies of target +artdaq+fcl+missingDataCheck.fcl
    [ 38%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/missingDataCheck.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/missingDataCheck.fcl
    [ 38%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_EventDump_module.dir/EventDump_module.cc.o
    [ 38%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_MissingDataCheck_module.dir/MissingDataCheck_module.cc.o
    [ 38%] Built target +artdaq+fcl+missingDataCheck.fcl
    Scanning dependencies of target +artdaq+fcl+rawEventDump.fcl
    [ 38%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/rawEventDump.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/rawEventDump.fcl
    [ 38%] Built target +artdaq+fcl+rawEventDump.fcl
    Scanning dependencies of target +artdaq+fcl+verboseMissingDataCheck.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ArtModules/fcl/verboseMissingDataCheck.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/verboseMissingDataCheck.fcl
    [ 39%] Built target +artdaq+fcl+verboseMissingDataCheck.fcl
    Scanning dependencies of target +artdaq+fcl+TransferInterface.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/TransferPlugins/fcl/TransferInterface.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/TransferInterface.fcl
    [ 39%] Built target +artdaq+fcl+TransferInterface.fcl
    Scanning dependencies of target +artdaq+fcl+CapacityTest.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/RoutingPolicies/fcl/CapacityTest.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/CapacityTest.fcl
    [ 39%] Built target +artdaq+fcl+CapacityTest.fcl
    Scanning dependencies of target +artdaq+fcl+RoundRobin.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/RoutingPolicies/fcl/RoundRobin.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/RoundRobin.fcl
    [ 39%] Built target +artdaq+fcl+RoundRobin.fcl
    Scanning dependencies of target +artdaq+fcl+RoutingMasterPolicy.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/RoutingPolicies/fcl/RoutingMasterPolicy.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/RoutingMasterPolicy.fcl
    [ 39%] Built target +artdaq+fcl+RoutingMasterPolicy.fcl
    Scanning dependencies of target +artdaq+fcl+NoOp.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/RoutingPolicies/fcl/NoOp.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/NoOp.fcl
    [ 39%] Linking CXX executable ../bin/read_fhicl
    [ 39%] Built target +artdaq+fcl+NoOp.fcl
    Scanning dependencies of target +artdaq+fcl+aggregator.fcl
    [ 39%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/aggregator.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/aggregator.fcl
    [ 39%] Built target +artdaq+fcl+aggregator.fcl
    [ 39%] Built target read_fhicl
    Scanning dependencies of target +artdaq+fcl+artdaq.fcl
    [ 40%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/artdaq.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/artdaq.fcl
    [ 40%] Built target +artdaq+fcl+artdaq.fcl
    Scanning dependencies of target +artdaq+fcl+test_fhicl.fcl
    [ 40%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/test_fhicl.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/test_fhicl.fcl
    [ 40%] Built target +artdaq+fcl+test_fhicl.fcl
    Scanning dependencies of target +artdaq+fcl+Multicast.fcl
    [ 40%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/Multicast.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/Multicast.fcl
    Scanning dependencies of target fhicl_test
    [ 40%] Built target +artdaq+fcl+Multicast.fcl
    Scanning dependencies of target +artdaq+fcl+Shmem.fcl
    [ 41%] Building CXX object artdaq/proto/CMakeFiles/fhicl_test.dir/fhicl_test.cc.o
    [ 42%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/Shmem.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/Shmem.fcl
    [ 42%] Built target +artdaq+fcl+Shmem.fcl
    Scanning dependencies of target +artdaq+fcl+dispatcher.fcl
    [ 42%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/dispatcher.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/dispatcher.fcl
    [ 42%] Built target +artdaq+fcl+dispatcher.fcl
    Scanning dependencies of target +artdaq+fcl+fileReader.fcl
    [ 42%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/proto/fcl/fileReader.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/fcl/fileReader.fcl
    [ 42%] Built target +artdaq+fcl+fileReader.fcl
    Scanning dependencies of target periodic_cmd_stats
    [ 42%] Building CXX object artdaq/tools/CMakeFiles/periodic_cmd_stats.dir/periodic_cmd_stats.cc.o
    Scanning dependencies of target setupMpichPlugin.sh
    [ 42%] Copying ~/work/artdaqPrj/demo2/srcs/artdaq/tools/setupMpichPlugin.sh to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/bin/setupMpichPlugin.sh
    [ 42%] Built target setupMpichPlugin.sh
    Scanning dependencies of target +artdaq+tools+genToArt_t.d+genToArt_t.fcl
    [ 42%] Copying fcl/genToArt_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/tools/genToArt_t.d/genToArt_t.fcl
    [ 42%] Built target +artdaq+tools+genToArt_t.d+genToArt_t.fcl
    Scanning dependencies of target +artdaq+tools+genToArt_outToBinaryFileOutput_t.d+genToArt_outToBinaryFileOutput_t.fcl
    [ 42%] Copying fcl/genToArt_outToBinaryFileOutput_t.fcl to ~/work/artdaqPrj/demo2/build_slf7.x86_64/artdaq/tools/genToArt_outToBinaryFileOutput_t.d/genToArt_outToBinaryFileOutput_t.fcl
    [ 42%] Built target +artdaq+tools+genToArt_outToBinaryFileOutput_t.d+genToArt_outToBinaryFileOutput_t.fcl
    [ 42%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_NthEvent_module.so
    Scanning dependencies of target artdaq-demo_ArtModules_CheckIntegrity_module
    [ 42%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_CheckIntegrity_module.dir/CheckIntegrity_module.cc.o
    [ 42%] Built target artdaq-demo_ArtModules_NthEvent_module
    [ 42%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_RootApplication_module.so
    [ 42%] Built target artdaq-demo_ArtModules_RootApplication_module
    Scanning dependencies of target artdaq-demo_ArtModules_ToyDump_module
    [ 42%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_ToyDump_module.dir/ToyDump_module.cc.o
    Scanning dependencies of target artdaq-demo_ArtModules_ASCIIDump_module
    [ 42%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_ASCIIDump_module.dir/ASCIIDump_module.cc.o
    Scanning dependencies of target artdaq-demo_ArtModules_WFViewer_module
    [ 43%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_WFViewer_module.dir/WFViewer_module.cc.o
    [ 43%] Linking CXX executable ../bin/periodic_cmd_stats
    [ 43%] Linking CXX shared library ../../lib/libartdaq_ArtModules_PrintBuildInfo_module.so
    [ 43%] Built target periodic_cmd_stats
    [ 43%] Built target artdaq_ArtModules_PrintBuildInfo_module
    [ 44%] Linking CXX shared library ../../lib/libartdaq_ArtModules_EventDump_module.so
    [ 44%] Built target artdaq_ArtModules_EventDump_module
    [ 44%] Linking CXX executable ../../bin/MetricManager_t
    [ 44%] Linking CXX shared library ../../lib/libartdaq_ArtModules_MissingDataCheck_module.so
    [ 44%] Linking CXX executable ../bin/fhicl_test
    [ 44%] Built target MetricManager_t
    [ 44%] Built target artdaq_ArtModules_MissingDataCheck_module
    [ 44%] Built target fhicl_test
    [ 45%] Linking CXX shared library ../../lib/libartdaq_DAQdata.so
    [ 45%] Built target artdaq_DAQdata
    Scanning dependencies of target artdaq-demo_ArtModules_ArtdaqDemoBuildInfo_module
    Scanning dependencies of target artdaq_ArtModules_ArtdaqBuildInfo_module
    [ 45%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_ArtdaqDemoBuildInfo_module.dir/ArtdaqDemoBuildInfo_module.cc.o
    Scanning dependencies of target artdaq_DAQdata_GenericFragmentSimulator_generator
    Scanning dependencies of target tracemf
    [ 46%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_ArtdaqBuildInfo_module.dir/ArtdaqBuildInfo_module.cc.o
    Scanning dependencies of target test_ArtModules_FragmentSniffer_module
    Scanning dependencies of target artdaq_RoutingPolicies
    [ 46%] Building CXX object artdaq/artdaq/DAQdata/CMakeFiles/artdaq_DAQdata_GenericFragmentSimulator_generator.dir/GenericFragmentSimulator_generator.cc.o
    Scanning dependencies of target artdaq_TransferPlugins
    [ 46%] Building CXX object artdaq/proto/CMakeFiles/tracemf.dir/tracemf.cc.o
    Scanning dependencies of target artdaq-demo_Generators_ToyHardwareInterface
    [ 46%] Building CXX object artdaq/test/ArtModules/CMakeFiles/test_ArtModules_FragmentSniffer_module.dir/FragmentSniffer_module.cc.o
    [ 46%] Building CXX object artdaq/artdaq/RoutingPolicies/CMakeFiles/artdaq_RoutingPolicies.dir/RoutingMasterPolicy.cc.o
    [ 47%] Building CXX object artdaq_demo/artdaq-demo/Generators/ToyHardwareInterface/CMakeFiles/artdaq-demo_Generators_ToyHardwareInterface.dir/ToyHardwareInterface.cc.o
    [ 47%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins.dir/MakeTransferPlugin.cc.o
    [ 47%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_CheckIntegrity_module.so
    [ 47%] Built target artdaq-demo_ArtModules_CheckIntegrity_module
    [ 47%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins.dir/Null_transfer.cc.o
    [ 47%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_ASCIIDump_module.so
    [ 47%] Built target artdaq-demo_ArtModules_ASCIIDump_module
    [ 48%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins.dir/TransferInterface.cc.o
    [ 48%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_ToyDump_module.so
    [ 48%] Built target artdaq-demo_ArtModules_ToyDump_module
    [ 48%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins.dir/detail/Timeout.cc.o
    [ 48%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_WFViewer_module.so
    [ 48%] Built target artdaq-demo_ArtModules_WFViewer_module
    [ 49%] Building CXX object artdaq/artdaq/RoutingPolicies/CMakeFiles/artdaq_RoutingPolicies.dir/makeRoutingMasterPolicy.cc.o
    [ 50%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_ArtdaqDemoBuildInfo_module.so
    [ 50%] Built target artdaq-demo_ArtModules_ArtdaqDemoBuildInfo_module
    [ 50%] Linking CXX shared library ../../lib/libartdaq_ArtModules_ArtdaqBuildInfo_module.so
    [ 50%] Linking CXX executable ../bin/tracemf
    [ 50%] Built target artdaq_ArtModules_ArtdaqBuildInfo_module
    [ 50%] Built target tracemf
    [ 50%] Linking CXX shared library ../../../lib/libartdaq-demo_Generators_ToyHardwareInterface.so
    [ 50%] Built target artdaq-demo_Generators_ToyHardwareInterface
    [ 50%] Linking CXX shared library ../../lib/libartdaq_DAQdata_GenericFragmentSimulator_generator.so
    [ 50%] Built target artdaq_DAQdata_GenericFragmentSimulator_generator
    Scanning dependencies of target GenericFragmentSimulator_t
    [ 50%] Building CXX object artdaq/test/DAQdata/CMakeFiles/GenericFragmentSimulator_t.dir/GenericFragmentSimulator_t.cc.o
    [ 51%] Linking CXX shared library ../../lib/libtest_ArtModules_FragmentSniffer_module.so
    [ 51%] Built target test_ArtModules_FragmentSniffer_module
    [ 51%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins.so
    [ 51%] Built target artdaq_TransferPlugins
    Scanning dependencies of target artdaq_TransferPlugins_TCPSocket_transfer
    [ 51%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins_TCPSocket_transfer.dir/TCPSocket_transfer.cc.o
    Scanning dependencies of target artdaq_TransferPlugins_Null_transfer
    Scanning dependencies of target artdaq_TransferPlugins_Shmem_transfer
    Scanning dependencies of target artdaq_TransferPlugins_Multicast_transfer
    [ 51%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins_Null_transfer.dir/Null_transfer.cc.o
    [ 51%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins_Shmem_transfer.dir/Shmem_transfer.cc.o
    [ 51%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins_Multicast_transfer.dir/Multicast_transfer.cc.o
    Scanning dependencies of target transfer_plugin_receiver
    Scanning dependencies of target transfer_plugin_sender
    [ 51%] Linking CXX shared library ../../lib/libartdaq_RoutingPolicies.so
    Scanning dependencies of target artdaq_DAQrate
    [ 51%] Building CXX object artdaq/proto/CMakeFiles/transfer_plugin_receiver.dir/transfer_plugin_receiver.cc.o
    [ 51%] Building CXX object artdaq/proto/CMakeFiles/transfer_plugin_sender.dir/transfer_plugin_sender.cc.o
    [ 51%] Built target artdaq_RoutingPolicies
    [ 52%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/DataReceiverManager.cc.o
    Scanning dependencies of target artdaq-demo_RoutingPolicies_NthEvent_policy
    Scanning dependencies of target NthEvent_policy_t
    [ 52%] Building CXX object artdaq_demo/artdaq-demo/RoutingPolicies/CMakeFiles/artdaq-demo_RoutingPolicies_NthEvent_policy.dir/NthEvent_policy.cc.o
    [ 52%] Building CXX object artdaq_demo/test/RoutingPolicies/CMakeFiles/NthEvent_policy_t.dir/NthEvent_policy_t.cc.o
    Scanning dependencies of target artdaq-demo_RoutingPolicies_MisbehaviorTest_policy
    Scanning dependencies of target CapacityTest_policy_t
    [ 53%] Building CXX object artdaq_demo/artdaq-demo/RoutingPolicies/CMakeFiles/artdaq-demo_RoutingPolicies_MisbehaviorTest_policy.dir/MisbehaviorTest_policy.cc.o
    [ 53%] Building CXX object artdaq/test/RoutingPolicies/CMakeFiles/CapacityTest_policy_t.dir/CapacityTest_policy_t.cc.o
    [ 53%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins_Null_transfer.so
    [ 53%] Built target artdaq_TransferPlugins_Null_transfer
    [ 53%] Linking CXX executable ../../bin/GenericFragmentSimulator_t
    Scanning dependencies of target RoundRobin_policy_t
    [ 53%] Building CXX object artdaq/test/RoutingPolicies/CMakeFiles/RoundRobin_policy_t.dir/RoundRobin_policy_t.cc.o
    [ 53%] Built target GenericFragmentSimulator_t
    [ 53%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/DataSenderManager.cc.o
    [ 54%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins_Shmem_transfer.so
    [ 54%] Linking CXX executable ../../bin/NthEvent_policy_t
    [ 54%] Linking CXX shared library ../../lib/libartdaq-demo_RoutingPolicies_MisbehaviorTest_policy.so
    [ 54%] Linking CXX shared library ../../lib/libartdaq-demo_RoutingPolicies_NthEvent_policy.so
    [ 54%] Built target artdaq_TransferPlugins_Shmem_transfer
    [ 55%] Linking CXX executable ../bin/transfer_plugin_receiver
    [ 55%] Linking CXX executable ../bin/transfer_plugin_sender
    [ 55%] Built target NthEvent_policy_t
    [ 55%] Built target artdaq-demo_RoutingPolicies_MisbehaviorTest_policy
    [ 55%] Built target artdaq-demo_RoutingPolicies_NthEvent_policy
    [ 55%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/FragmentReceiverManager.cc.o
    [ 55%] Linking CXX executable ../../bin/CapacityTest_policy_t
    [ 55%] Built target transfer_plugin_receiver
    [ 56%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/RequestReceiver.cc.o
    [ 56%] Built target transfer_plugin_sender
    Scanning dependencies of target NoOp_policy_t
    [ 56%] Building CXX object artdaq/test/RoutingPolicies/CMakeFiles/NoOp_policy_t.dir/NoOp_policy_t.cc.o
    Scanning dependencies of target artdaq_RoutingPolicies_RoundRobin_policy
    [ 56%] Built target CapacityTest_policy_t
    Scanning dependencies of target artdaq_RoutingPolicies_NoOp_policy
    [ 56%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/RequestSender.cc.o
    [ 56%] Building CXX object artdaq/artdaq/RoutingPolicies/CMakeFiles/artdaq_RoutingPolicies_RoundRobin_policy.dir/RoundRobin_policy.cc.o
    [ 57%] Building CXX object artdaq/artdaq/RoutingPolicies/CMakeFiles/artdaq_RoutingPolicies_NoOp_policy.dir/NoOp_policy.cc.o
    Scanning dependencies of target artdaq_RoutingPolicies_CapacityTest_policy
    [ 57%] Building CXX object artdaq/artdaq/RoutingPolicies/CMakeFiles/artdaq_RoutingPolicies_CapacityTest_policy.dir/CapacityTest_policy.cc.o
    [ 58%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins_Multicast_transfer.so
    [ 58%] Built target artdaq_TransferPlugins_Multicast_transfer
    [ 58%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/SharedMemoryEventManager.cc.o
    [ 58%] Linking CXX executable ../../bin/RoundRobin_policy_t
    [ 58%] Built target RoundRobin_policy_t
    [ 59%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/StatisticsHelper.cc.o
    [ 59%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins_TCPSocket_transfer.so
    [ 59%] Built target artdaq_TransferPlugins_TCPSocket_transfer
    Scanning dependencies of target artdaq_TransferPlugins_Autodetect_transfer
    [ 60%] Building CXX object artdaq/artdaq/TransferPlugins/CMakeFiles/artdaq_TransferPlugins_Autodetect_transfer.dir/Autodetect_transfer.cc.o
    [ 60%] Linking CXX shared library ../../lib/libartdaq_RoutingPolicies_NoOp_policy.so
    [ 60%] Built target artdaq_RoutingPolicies_NoOp_policy
    [ 60%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/TransferTest.cc.o
    [ 61%] Linking CXX executable ../../bin/NoOp_policy_t
    [ 61%] Built target NoOp_policy_t
    [ 61%] Building CXX object artdaq/artdaq/DAQrate/CMakeFiles/artdaq_DAQrate.dir/infoFilename.cc.o
    [ 62%] Linking CXX shared library ../../lib/libartdaq_RoutingPolicies_RoundRobin_policy.so
    [ 62%] Built target artdaq_RoutingPolicies_RoundRobin_policy
    [ 62%] Linking CXX shared library ../../lib/libartdaq_RoutingPolicies_CapacityTest_policy.so
    [ 62%] Built target artdaq_RoutingPolicies_CapacityTest_policy
    [ 62%] Linking CXX shared library ../../lib/libartdaq_TransferPlugins_Autodetect_transfer.so
    [ 62%] Built target artdaq_TransferPlugins_Autodetect_transfer
    [ 63%] Linking CXX shared library ../../lib/libartdaq_DAQrate.so
    [ 63%] Built target artdaq_DAQrate
    Scanning dependencies of target FragCounter_t
    [ 64%] Building CXX object artdaq/test/DAQrate/CMakeFiles/FragCounter_t.dir/FragCounter_t.cc.o
    Scanning dependencies of target artdaq-demo_TransferPlugins_NthEvent_transfer
    [ 65%] Building CXX object artdaq_demo/artdaq-demo/TransferPlugins/CMakeFiles/artdaq-demo_TransferPlugins_NthEvent_transfer.dir/NthEvent_transfer.cc.o
    Scanning dependencies of target RequestSender_t
    Scanning dependencies of target transfer_driver
    Scanning dependencies of target daq_flow_t
    Scanning dependencies of target PrintSharedMemory
    Scanning dependencies of target artdaq_ArtModules_NetMonTransportService_service
    Scanning dependencies of target SharedMemoryEventManager_t
    Scanning dependencies of target reconfigure_t
    [ 65%] Building CXX object artdaq/test/DAQrate/CMakeFiles/RequestSender_t.dir/RequestSender_t.cc.o
    Scanning dependencies of target DataReceiverManager_t
    Scanning dependencies of target artdaq_Generators
    [ 66%] Building CXX object artdaq/proto/CMakeFiles/PrintSharedMemory.dir/PrintSharedMemory.cc.o
    [ 67%] Building CXX object artdaq/test/TransferPlugins/CMakeFiles/transfer_driver.dir/transfer_driver.cc.o
    [ 67%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_NetMonTransportService_service.dir/NetMonTransportService_service.cc.o
    [ 67%] Building CXX object artdaq/test/ArtModules/CMakeFiles/daq_flow_t.dir/daq_flow_t.cc.o
    [ 68%] Building CXX object artdaq/test/DAQrate/CMakeFiles/SharedMemoryEventManager_t.dir/SharedMemoryEventManager_t.cc.o
    [ 68%] Building CXX object artdaq/test/ArtModules/CMakeFiles/reconfigure_t.dir/reconfigure_t.cc.o
    [ 69%] Building CXX object artdaq/test/DAQrate/CMakeFiles/DataReceiverManager_t.dir/DataReceiverManager_t.cc.o
    [ 69%] Building CXX object artdaq/artdaq/Generators/CMakeFiles/artdaq_Generators.dir/CommandableFragmentGenerator.cc.o
    [ 70%] Building CXX object artdaq/artdaq/Generators/CMakeFiles/artdaq_Generators.dir/CompositeDriver_generator.cc.o
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual void artdaq::CommandableFragmentGenerator::pauseNoMutex()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:481:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::pauseNoMutex()
     #pragma message "Using default implementation of CommandableFragmentGenerator::pauseNoMutex()"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual void artdaq::CommandableFragmentGenerator::pause()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:486:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::pause()
     #pragma message "Using default implementation of CommandableFragmentGenerator::pause()"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual void artdaq::CommandableFragmentGenerator::resume()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:491:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::resume()
     #pragma message "Using default implementation of CommandableFragmentGenerator::resume()"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual std::__cxx11::string artdaq::CommandableFragmentGenerator::report()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:496:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::report()
     #pragma message "Using default implementation of CommandableFragmentGenerator::report()"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual std::__cxx11::string artdaq::CommandableFragmentGenerator::reportSpecific(const string&)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:502:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::reportSpecific(std::string)
     #pragma message "Using default implementation of CommandableFragmentGenerator::reportSpecific(std::string)"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual bool artdaq::CommandableFragmentGenerator::checkHWStatus_()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:508:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::checkHWStatus_()
     #pragma message "Using default implementation of CommandableFragmentGenerator::checkHWStatus_()"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc: In member function 'virtual bool artdaq::CommandableFragmentGenerator::metaCommand(const string&, const string&)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/Generators/CommandableFragmentGenerator.cc:514:17: note: #pragma message: Using default implementation of CommandableFragmentGenerator::metaCommand(std::string, std::string)
     #pragma message "Using default implementation of CommandableFragmentGenerator::metaCommand(std::string, std::string)"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    [ 70%] Linking CXX executable ../../bin/FragCounter_t
    [ 70%] Built target FragCounter_t
    [ 70%] Building CXX object artdaq/artdaq/Generators/CMakeFiles/artdaq_Generators.dir/makeCommandableFragmentGenerator.cc.o
    [ 70%] Linking CXX executable ../../bin/transfer_driver
    [ 70%] Built target transfer_driver
    [ 70%] Linking CXX shared library ../../lib/libartdaq-demo_TransferPlugins_NthEvent_transfer.so
    [ 70%] Built target artdaq-demo_TransferPlugins_NthEvent_transfer
    [ 70%] Linking CXX executable ../bin/PrintSharedMemory
    [ 70%] Built target PrintSharedMemory
    [ 70%] Linking CXX executable ../../bin/DataReceiverManager_t
    [ 70%] Built target DataReceiverManager_t
    [ 70%] Linking CXX executable ../../bin/SharedMemoryEventManager_t
    [ 70%] Built target SharedMemoryEventManager_t
    [ 71%] Linking CXX executable ../../bin/RequestSender_t
    [ 71%] Built target RequestSender_t
    [ 72%] Linking CXX shared library ../../lib/libartdaq_ArtModules_NetMonTransportService_service.so
    [ 72%] Built target artdaq_ArtModules_NetMonTransportService_service
    [ 72%] Linking CXX shared library ../../lib/libartdaq_Generators.so
    [ 72%] Built target artdaq_Generators
    [ 72%] Generating Commandable_sm.h, Commandable_sm.cpp, Commandable_sm.dot
    Scanning dependencies of target artdaq-demo_Generators_ToySimulator_generator
    Scanning dependencies of target CommandableFragmentGenerator_t
    [ 72%] Building CXX object artdaq_demo/artdaq-demo/Generators/CMakeFiles/artdaq-demo_Generators_ToySimulator_generator.dir/ToySimulator_generator.cc.o
    Scanning dependencies of target genToArt
    Scanning dependencies of target artdaq-demo_Generators_AsciiSimulator_generator
    Scanning dependencies of target artdaq-demo_Generators_UDPReceiver_generator
    Scanning dependencies of target artdaq_Generators_CompositeDriver_generator
    [ 73%] Building CXX object artdaq/test/Generators/CMakeFiles/CommandableFragmentGenerator_t.dir/CommandableFragmentGenerator_t.cc.o
    [ 73%] Building CXX object artdaq/tools/CMakeFiles/genToArt.dir/genToArt.cc.o
    [ 73%] Building CXX object artdaq_demo/artdaq-demo/Generators/CMakeFiles/artdaq-demo_Generators_AsciiSimulator_generator.dir/AsciiSimulator_generator.cc.o
    [ 73%] Building CXX object artdaq_demo/artdaq-demo/Generators/CMakeFiles/artdaq-demo_Generators_UDPReceiver_generator.dir/UDPReceiver_generator.cc.o
    [ 74%] Building CXX object artdaq/artdaq/Generators/CMakeFiles/artdaq_Generators_CompositeDriver_generator.dir/CompositeDriver_generator.cc.o
    Scanning dependencies of target artdaq_Application
    [ 74%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/Commandable_sm.cpp.o
    [ 75%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/Commandable.cc.o
    [ 75%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/BoardReaderApp.cc.o
    [ 75%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/BoardReaderCore.cc.o
    [ 75%] Linking CXX executable ../../bin/daq_flow_t
    [ 75%] Built target daq_flow_t
    [ 76%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/EventBuilderCore.cc.o
    [ 76%] Linking CXX executable ../../bin/reconfigure_t
    [ 76%] Built target reconfigure_t
    [ 76%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/EventBuilderApp.cc.o
    [ 76%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/DataLoggerApp.cc.o
    [ 77%] Linking CXX shared library ../../lib/libartdaq-demo_Generators_ToySimulator_generator.so
    [ 77%] Built target artdaq-demo_Generators_ToySimulator_generator
    [ 78%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/DataLoggerCore.cc.o
    [ 78%] Linking CXX shared library ../../lib/libartdaq-demo_Generators_AsciiSimulator_generator.so
    [ 78%] Built target artdaq-demo_Generators_AsciiSimulator_generator
    [ 78%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/DataReceiverCore.cc.o
    [ 78%] Linking CXX shared library ../../lib/libartdaq-demo_Generators_UDPReceiver_generator.so
    [ 78%] Built target artdaq-demo_Generators_UDPReceiver_generator
    [ 78%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/DispatcherApp.cc.o
    [ 78%] Linking CXX shared library ../../lib/libartdaq_Generators_CompositeDriver_generator.so
    [ 78%] Built target artdaq_Generators_CompositeDriver_generator
    [ 78%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/DispatcherCore.cc.o
    [ 79%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/RoutingMasterApp.cc.o
    [ 79%] Building CXX object artdaq/artdaq/Application/CMakeFiles/artdaq_Application.dir/RoutingMasterCore.cc.o
    [ 80%] Linking CXX executable ../bin/genToArt
    [ 80%] Linking CXX executable ../../bin/CommandableFragmentGenerator_t
    [ 80%] Built target CommandableFragmentGenerator_t
    [ 80%] Built target genToArt
    [ 80%] Linking CXX shared library ../../lib/libartdaq_Application.so
    [ 80%] Built target artdaq_Application
    Scanning dependencies of target requestReceiver
    Scanning dependencies of target requestSender
    Scanning dependencies of target artdaq_ExternalComms
    Scanning dependencies of target artdaqDriver
    [ 81%] Building CXX object artdaq/proto/CMakeFiles/requestReceiver.dir/requestReceiver.cc.o
    [ 81%] Building CXX object artdaq/proto/CMakeFiles/requestSender.dir/requestSender.cc.o
    [ 81%] Building CXX object artdaq/artdaq/ExternalComms/CMakeFiles/artdaq_ExternalComms.dir/CommanderInterface.cc.o
    [ 81%] Building CXX object artdaq/artdaq/ExternalComms/CMakeFiles/artdaq_ExternalComms.dir/MakeCommanderPlugin.cc.o
    [ 81%] Building CXX object artdaq/proto/CMakeFiles/artdaqDriver.dir/driver.cc.o
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_init(fhicl::ParameterSet, uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:9:17: note: #pragma message: Using default implementation of send_init!
     #pragma message "Using default implementation of send_init!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_soft_init(fhicl::ParameterSet, uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:15:17: note: #pragma message: Using default implementation of send_soft_init!
     #pragma message "Using default implementation of send_soft_init!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_reinit(fhicl::ParameterSet, uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:21:17: note: #pragma message: Using default implementation of send_reinit!
     #pragma message "Using default implementation of send_reinit!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_start(art::RunID, uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:27:17: note: #pragma message: Using default implementation of send_start!
     #pragma message "Using default implementation of send_start!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_pause(uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:33:17: note: #pragma message: Using default implementation of send_pause!
     #pragma message "Using default implementation of send_pause!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_resume(uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:39:17: note: #pragma message: Using default implementation of send_resume!
     #pragma message "Using default implementation of send_resume!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_stop(uint64_t, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:45:17: note: #pragma message: Using default implementation of send_stop!
     #pragma message "Using default implementation of send_stop!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_shutdown(uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:51:17: note: #pragma message: Using default implementation of send_shutdown!
     #pragma message "Using default implementation of send_shutdown!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_status()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:57:17: note: #pragma message: Using default implementation of send_status!
     #pragma message "Using default implementation of send_status!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_report(std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:63:17: note: #pragma message: Using default implementation of send_report!
     #pragma message "Using default implementation of send_report!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_legal_commands()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:69:17: note: #pragma message: Using default implementation of send_legal_commands!
     #pragma message "Using default implementation of send_legal_commands!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_register_monitor(std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:75:17: note: #pragma message: Using default implementation of send_register_monitor!
     #pragma message "Using default implementation of send_register_monitor!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_unregister_monitor(std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:81:17: note: #pragma message: Using default implementation of send_unregister_monitor!
     #pragma message "Using default implementation of send_unregister_monitor!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_trace_get(std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:87:17: note: #pragma message: Using default implementation of send_trace_get!
     #pragma message "Using default implementation of send_trace_get!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_trace_set(std::__cxx11::string, std::__cxx11::string, uint64_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:93:17: note: #pragma message: Using default implementation of send_trace_set!
     #pragma message "Using default implementation of send_trace_set!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_meta_command(std::__cxx11::string, std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:99:17: note: #pragma message: Using default implementation of send_meta_command!
     #pragma message "Using default implementation of send_meta_command!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::send_rollover_subrun(uint64_t, uint32_t)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:105:17: note: #pragma message: Using default implementation of send_rollover_subrun!
     #pragma message "Using default implementation of send_rollover_subrun!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::add_config_archive_entry(std::__cxx11::string, std::__cxx11::string)':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:111:17: note: #pragma message: Using default implementation of add_config_archive_entry!
     #pragma message "Using default implementation of add_config_archive_entry!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc: In member function 'virtual std::__cxx11::string artdaq::CommanderInterface::clear_config_archive()':
    ~/work/artdaqPrj/demo2/srcs/artdaq/artdaq/ExternalComms/CommanderInterface.cc:117:17: note: #pragma message: Using default implementation of clear_config_archive!
     #pragma message "Using default implementation of clear_config_archive!"
                     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    [ 81%] Linking CXX shared library ../../lib/libartdaq_ExternalComms.so
    [ 81%] Built target artdaq_ExternalComms
    Scanning dependencies of target artdaq_ExternalComms_xmlrpc_commander
    Scanning dependencies of target artdaq_ArtModules
    Scanning dependencies of target dispatcher
    Scanning dependencies of target commander_test
    Scanning dependencies of target routing_master
    [ 82%] Building CXX object artdaq/artdaq/ExternalComms/CMakeFiles/artdaq_ExternalComms_xmlrpc_commander.dir/xmlrpc_commander.cc.o
    [ 82%] Building CXX object artdaq/test/ExternalComms/CMakeFiles/commander_test.dir/commander_test.cc.o
    [ 82%] Building CXX object artdaq/proto/CMakeFiles/dispatcher.dir/dispatcher.cc.o
    Scanning dependencies of target eventbuilder
    Scanning dependencies of target artdaq
    [ 83%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules.dir/NetMonWrapper.cc.o
    Scanning dependencies of target datalogger
    Scanning dependencies of target artdaq_ArtModules_RootDAQOutput
    [ 84%] Building CXX object artdaq/proto/CMakeFiles/routing_master.dir/routing_master.cc.o
    [ 84%] Building CXX object artdaq/proto/CMakeFiles/eventbuilder.dir/eventbuilder.cc.o
    [ 84%] Building CXX object artdaq/proto/CMakeFiles/artdaq.dir/artdaq.cc.o
    [ 85%] Building CXX object artdaq/proto/CMakeFiles/datalogger.dir/datalogger.cc.o
    [ 85%] Building CXX object artdaq/artdaq/ArtModules/RootDAQOutput/CMakeFiles/artdaq_ArtModules_RootDAQOutput.dir/RootDAQOutFile.cc.o
    [ 85%] Linking CXX executable ../bin/requestReceiver
    [ 85%] Built target requestReceiver
    Scanning dependencies of target routingReceiver
    [ 85%] Building CXX object artdaq/proto/CMakeFiles/routingReceiver.dir/routingReceiver.cc.o
    [ 86%] Linking CXX executable ../bin/requestSender
    [ 86%] Built target requestSender
    Scanning dependencies of target boardreader
    [ 87%] Building CXX object artdaq/proto/CMakeFiles/boardreader.dir/boardreader.cc.o
    [ 87%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules.dir/detail/TransferWrapper.cc.o
    [ 88%] Linking CXX executable ../../bin/commander_test
    [ 88%] Built target commander_test
    [ 88%] Linking CXX shared library ../../lib/libartdaq_ExternalComms_xmlrpc_commander.so
    Scanning dependencies of target StateResponder
    [ 88%] Building CXX object artdaq/tools/CMakeFiles/StateResponder.dir/StateResponder.cc.o
    [ 88%] Built target artdaq_ExternalComms_xmlrpc_commander
    [ 89%] Linking CXX executable ../bin/artdaqDriver
    [ 89%] Built target artdaqDriver
    [ 90%] Linking CXX executable ../bin/dispatcher
    [ 90%] Built target dispatcher
    [ 90%] Linking CXX executable ../bin/datalogger
    [ 90%] Linking CXX executable ../bin/eventbuilder
    [ 90%] Built target datalogger
    [ 90%] Built target eventbuilder
    [ 90%] Linking CXX executable ../bin/artdaq
    [ 90%] Linking CXX executable ../bin/routing_master
    [ 90%] Linking CXX shared library ../../../lib/libartdaq_ArtModules_RootDAQOutput.so
    [ 90%] Built target routing_master
    [ 90%] Built target artdaq
    [ 90%] Built target artdaq_ArtModules_RootDAQOutput
    [ 90%] Linking CXX shared library ../../lib/libartdaq_ArtModules.so
    [ 90%] Built target artdaq_ArtModules
    Scanning dependencies of target artdaq_ArtModules_RandomDelayFilter_module
    Scanning dependencies of target artdaq_ArtModules_RootNetOutput_module
    Scanning dependencies of target artdaq_ArtModules_TransferInput_source
    Scanning dependencies of target artdaq_ArtModules_NetMonInput_source
    Scanning dependencies of target artdaq_ArtModules_TransferOutput_module
    Scanning dependencies of target artdaq_ArtModules_BinaryNetOutput_module
    Scanning dependencies of target artdaq-demo_ArtModules_DemoInput_source
    Scanning dependencies of target artdaq-demo_ArtModules_EventReporterOutput_module
    Scanning dependencies of target artdaq_ArtModules_BinaryFileOutput_module
    [ 91%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_RandomDelayFilter_module.dir/RandomDelayFilter_module.cc.o
    [ 92%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_TransferInput_source.dir/TransferInput_source.cc.o
    [ 92%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_RootNetOutput_module.dir/RootNetOutput_module.cc.o
    [ 93%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_NetMonInput_source.dir/NetMonInput_source.cc.o
    [ 93%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_TransferOutput_module.dir/TransferOutput_module.cc.o
    [ 93%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_BinaryNetOutput_module.dir/BinaryNetOutput_module.cc.o
    [ 93%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_EventReporterOutput_module.dir/EventReporterOutput_module.cc.o
    [ 94%] Building CXX object artdaq_demo/artdaq-demo/ArtModules/CMakeFiles/artdaq-demo_ArtModules_DemoInput_source.dir/DemoInput_source.cc.o
    [ 94%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_BinaryFileOutput_module.dir/BinaryFileOutput_module.cc.o
    [ 94%] Linking CXX executable ../bin/routingReceiver
    [ 94%] Linking CXX executable ../bin/boardreader
    [ 94%] Built target routingReceiver
    [ 94%] Built target boardreader
    [ 95%] Linking CXX executable ../bin/StateResponder
    [ 95%] Built target StateResponder
    Scanning dependencies of target artdaq_ArtModules_RawInput_source
    [ 95%] Building CXX object artdaq/artdaq/ArtModules/CMakeFiles/artdaq_ArtModules_RawInput_source.dir/RawInput_source.cc.o
    Scanning dependencies of target artdaq_ArtModules_RootDAQOutput_RootDAQOut_module
    [ 95%] Building CXX object artdaq/artdaq/ArtModules/RootDAQOutput/CMakeFiles/artdaq_ArtModules_RootDAQOutput_RootDAQOut_module.dir/RootDAQOut_module.cc.o
    [ 96%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_EventReporterOutput_module.so
    [ 96%] Linking CXX shared library ../../lib/libartdaq_ArtModules_RandomDelayFilter_module.so
    [ 96%] Built target artdaq-demo_ArtModules_EventReporterOutput_module
    [ 96%] Built target artdaq_ArtModules_RandomDelayFilter_module
    [ 97%] Linking CXX shared library ../../lib/libartdaq_ArtModules_BinaryFileOutput_module.so
    [ 97%] Built target artdaq_ArtModules_BinaryFileOutput_module
    [ 97%] Linking CXX shared library ../../lib/libartdaq_ArtModules_BinaryNetOutput_module.so
    [ 97%] Built target artdaq_ArtModules_BinaryNetOutput_module
    [ 97%] Linking CXX shared library ../../lib/libartdaq-demo_ArtModules_DemoInput_source.so
    [ 97%] Built target artdaq-demo_ArtModules_DemoInput_source
    [ 98%] Linking CXX shared library ../../lib/libartdaq_ArtModules_TransferOutput_module.so
    [ 98%] Built target artdaq_ArtModules_TransferOutput_module
    [ 98%] Linking CXX shared library ../../lib/libartdaq_ArtModules_RootNetOutput_module.so
    [ 99%] Linking CXX shared library ../../lib/libartdaq_ArtModules_RawInput_source.so
    [ 99%] Built target artdaq_ArtModules_RootNetOutput_module
    [ 99%] Built target artdaq_ArtModules_RawInput_source
    [ 99%] Linking CXX shared library ../../lib/libartdaq_ArtModules_TransferInput_source.so
    [ 99%] Built target artdaq_ArtModules_TransferInput_source
    [ 99%] Linking CXX shared library ../../lib/libartdaq_ArtModules_NetMonInput_source.so
    [ 99%] Built target artdaq_ArtModules_NetMonInput_source
    [100%] Linking CXX shared library ../../../lib/libartdaq_ArtModules_RootDAQOutput_RootDAQOut_module.so
    [100%] Built target artdaq_ArtModules_RootDAQOutput_RootDAQOut_module
    1386.32user 101.08system 2:50.73elapsed 871%CPU (0avgtext+0avgdata 1123560maxresident)k
    24054inputs+1996248outputs (161major+23468597minor)pagefaults 0swaps

    ------------------------------------
    INFO: Stage build successful.
    ------------------------------------

    artdaq-demo has been installed correctly. Please see: 
    https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/wiki/Running_a_sample_artdaq-demo_system
    for instructions on how to run, or re-run this script with the --run-demo option

    Will now install DAQInterface as described at https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface...
    Cloning into 'artdaq-utilities-daqinterface'...
    ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface
    Checking out version v3_05_00 of artdaq_daqinterface
    Note: checking out 'v3_05_00'.

    You are in 'detached HEAD' state. You can look around, make experimental
    changes and commit them, and you can discard any commits you make in this
    state without impacting any branches by performing another checkout.

    If you want to create a new branch to retain commits you create, you may
    do so (now or later) by using -b with the checkout command again. Example:

      git checkout -b <new-branch-name>

    HEAD is now at b093643... Merge branch 'release/v3_05_00'
    Build start time: Thu Jul 25 12:55:26 CDT 2019
    Build end time:   Thu Jul 25 13:02:12 CDT 2019
    --2019-07-25_13:02:12--
    $

  
}}

## run demo

    ./run_demo.sh

{{collapse(Output from terminal where just_do_it.sh ran…)

    executing .profile
    .profile: changing TERM="xterm-256color" to vt100
    bash: PATH no dups
    UNALIASING (after /etc/bashrc) ls is aliased to `ls --color=auto'
    UNALIASING (after /etc/bashrc) l. is aliased to `ls -d .* --color=auto'
    UNALIASING (after /etc/bashrc) vi is aliased to `vim'
    source mock_ups_setup.sh
    export DAQINTERFACE_USER_SOURCEFILE=~/work/artdaqPrj/demo2/DAQInterface/user_sourcefile_example
    source $ARTDAQ_DAQINTERFACE_DIR/source_me
    Using ups-installed DAQInterface, version "1.0"
    * The command was successful
    * To launch, just type "DAQInterface &" (excluding quotes, ampersand optional)
    * Output will be logged in /tmp/daqinterface_ron/DAQInterface_partition<N>.log, where <N> 
      is the partition the DAQInterface instance is on
    * Help is available at https://cdcvs.fnal.gov/redmine/projects/artdaq-utilities/wiki/Artdaq-daqinterface

    if [[ -n $DAQINTERFACE_MESSAGEFACILITY_FHICL ]]; then msgfacfile=$DAQINTERFACE_MESSAGEFACILITY_FHICL ; else msgfacfile=MessageFacility.fcl ; fi
    if [[ -e $msgfacfile ]]; then sed -r -i  "s/(host\s*:\s*)\"\S+\"/\1\""$HOSTNAME"\"/g" $msgfacfile ; fi
    just_do_it.sh -v  ~/work/artdaqPrj/demo2/DAQInterface/boot.txt 200
    Configuration: demo, Components: component01 component02, Remaining Args: 2
    Checking that the DAQ is in the "stopped" state...success
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/setdaqcomps.sh component01 component02
    Result:

    Nil
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/send_transition.sh boot ~/work/artdaqPrj/demo2/DAQInterface/boot.txt
    xmlrpc http://localhost:10000/RPC2 state_change daqint booting 'struct/{boot_filename:s/~/work/artdaqPrj/demo2/DAQInterface/boot.txt}'
    Result:

    Nil
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/send_transition.sh config demo
    xmlrpc http://localhost:10000/RPC2 state_change daqint configuring 'struct/{config:array/(s/demo)}'
    Result:

    Nil
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/send_transition.sh start
    xmlrpc http://localhost:10000/RPC2 state_change daqint starting 'struct/{run_number:i/1}'
    Result:

    Nil
    Will acquire data for 200 seconds
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/send_transition.sh stop
    xmlrpc http://localhost:10000/RPC2 state_change daqint stopping 'struct/{ignored_variable:i/999}'
    Result:

    Nil
    + ~/work/artdaqPrj/demo2/artdaq-utilities-daqinterface/bin/send_transition.sh terminate
    xmlrpc http://localhost:10000/RPC2 state_change daqint terminating 'struct/{ignored_variable:i/999}'
    Result:

    Nil

    Contents of ~/work/artdaqPrj/demo2/run_records/1 :
    total 56
    -rw-rw-r--. 1 ron g023 1510 Jul 25 13:05 settings.txt
    -rw-rw-r--. 1 ron g023  219 Jul 25 13:05 ranks.txt
    -rw-rw-r--. 1 ron g023  943 Jul 25 13:05 known_boardreaders_list.txt
    -rw-rw-r--. 1 ron g023 2346 Jul 25 13:05 setup.txt
    -rw-rw-r--. 1 ron g023 2743 Jul 25 13:05 component02.fcl
    -rw-rw-r--. 1 ron g023 2742 Jul 25 13:05 component01.fcl
    -rw-rw-r--. 1 ron g023  415 Jul 25 13:05 boot.txt
    -rw-rw-r--. 1 ron g023 3437 Jul 25 13:05 EventBuilder2.fcl
    -rw-rw-r--. 1 ron g023 3437 Jul 25 13:05 EventBuilder1.fcl
    -rw-rw-r--. 1 ron g023 1750 Jul 25 13:05 Dispatcher1.fcl
    -rw-rw-r--. 1 ron g023 3662 Jul 25 13:05 DataLogger1.fcl
    -rw-rw-r--. 1 ron g023 2963 Jul 25 13:05 TransferInputShmem.fcl
    -rw-rw-r--. 1 ron g023 2947 Jul 25 13:05 TransferInputShmem2.fcl
    -rw-rw-r--. 1 ron g023 1698 Jul 25 13:09 metadata.txt


    Sourced ~/work/artdaqPrj/demo2/run_records/1/setup.txt
    NOTE: erasing any output to stderr from config_dumper; as long
    as config_dumper works correctly this won't affect the results of the
    test
    Data in ~/work/artdaqPrj/demo2/daqdata//artdaqdemo_r000001_sr01_20190725T180549_1_dl1.root and ~/work/artdaqPrj/demo2/run_records/1 agree

    just_do_it.sh completed; script was up for 235 seconds
    --2019-07-25_13:09:24--
    $ 

  
}}

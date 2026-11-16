## Step 2: Build Renesas RZ Linux BSP Plus source code

This step explains how to build Linux environment with Renesas RZ Linux BSP Plus source code.

!!! note
    In the following instructions, text in angle brackets should be replaced
    with a character string that depends on your environment.

    The brackets `<` and `>` are unnecessary in the text.


1.  Install the required packages

    Install some packages into your Linux PC, which are necessary in the following steps.

    ```bash
    sudo apt-get update
    sudo apt install build-essential chrpath cpio debianutils diffstat file gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo unzip wget xz-utils zstd bmap-tools

    ```
    {: .dollar }

2.  Set up your `#!bash git` environment

    Set up your `#!bash git` environment if you have never done it.

    ```bash
    git config --global user.email "<Your email address>"
    git config --global user.name "<Your user name>"
    ```
    {: .dollar }

    !!! note
        For more information, refer to [Yocto Project Quick Build](https://docs.yoctoproject.org/3.1.26/brief-yoctoprojectqs/brief-yoctoprojectqs.html){: target=_blank }.

3.  Set environment variables

    Set the following environment variables.

    === "RZ/G2L"

        ```bash
        export WORK=<A directory path for building>
        export BOARD=smarc-rzg2l
        ```
        {: .dollar }

    === "RZ/G2LC"

        ```bash
        export WORK=<A directory path for building>
        export BOARD=smarc-rzg2lc
        ```
        {: .dollar }

    === "RZ/G2UL"

        ```bash
        export WORK=<A directory path for building>
        export BOARD=smarc-rzg2ul
        ```
        {: .dollar }

    === "RZ/G3S"

        ```bash
        export WORK=<A directory path for building>
        export BOARD=smarc-rzg3s
        ```
        {: .dollar }
    
    === "RZ/G3L, RZ/G3SE"

        ```bash
        export WORK=<A directory path for building>
        export BOARD=smarc-rzg3l
        ```
        {: .dollar }

4.  Clone Yocto recipe package

    Create a working directory, and clone Yocto recipe package.

    ```bash
    mkdir ${WORK}
    cd ${WORK}
    ```
    {: .dollar }

    === "RZ/G2L"

        ```bash
        git clone https://git.yoctoproject.org/git/poky
        cd poky
        git checkout -b tmp ae2d52758fc2fcb0ed996aa234430464ebf4b310
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.yoctoproject.org/meta-arm
        cd meta-arm
        git checkout -b tmp 8e0f8af90fefb03f08cd2228cde7a89902a6b37c
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.openembedded.org/meta-openembedded
        cd meta-openembedded
        git checkout -b tmp c29a18fa39ede952f3f6108ec007c1906e2d9a0d
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://github.com/renesas-rz/meta-renesas
        cd meta-renesas
        git checkout -b tmp BSP-PLUS-K6.12-V2.0
        cd ${WORK}
        ```
        {: .dollar }

    === "RZ/G2LC"

        ```bash
        git clone https://git.yoctoproject.org/git/poky
        cd poky
        git checkout -b tmp ae2d52758fc2fcb0ed996aa234430464ebf4b310
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.yoctoproject.org/meta-arm
        cd meta-arm
        git checkout -b tmp 8e0f8af90fefb03f08cd2228cde7a89902a6b37c
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.openembedded.org/meta-openembedded
        cd meta-openembedded
        git checkout -b tmp c29a18fa39ede952f3f6108ec007c1906e2d9a0d
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://github.com/renesas-rz/meta-renesas
        cd meta-renesas
        git checkout -b tmp BSP-PLUS-K6.12-V2.0
        cd ${WORK}
        ```
        {: .dollar }

    === "RZ/G2UL"

        ```bash
        git clone https://git.yoctoproject.org/git/poky
        cd poky
        git checkout -b tmp ae2d52758fc2fcb0ed996aa234430464ebf4b310
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.yoctoproject.org/meta-arm
        cd meta-arm
        git checkout -b tmp 8e0f8af90fefb03f08cd2228cde7a89902a6b37c
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.openembedded.org/meta-openembedded
        cd meta-openembedded
        git checkout -b tmp c29a18fa39ede952f3f6108ec007c1906e2d9a0d
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://github.com/renesas-rz/meta-renesas
        cd meta-renesas
        git checkout -b tmp BSP-PLUS-K6.12-V2.0
        cd ${WORK}
        ```
        {: .dollar }

    === "RZ/G3S"

        ```bash
        git clone https://git.yoctoproject.org/git/poky
        cd poky
        git checkout -b tmp ae2d52758fc2fcb0ed996aa234430464ebf4b310
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.yoctoproject.org/meta-arm
        cd meta-arm
        git checkout -b tmp 8e0f8af90fefb03f08cd2228cde7a89902a6b37c
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.openembedded.org/meta-openembedded
        cd meta-openembedded
        git checkout -b tmp c29a18fa39ede952f3f6108ec007c1906e2d9a0d
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://github.com/renesas-rz/meta-renesas
        cd meta-renesas
        git checkout -b tmp BSP-PLUS-K6.12-V2.0
        cd ${WORK}
        ```
        {: .dollar }

    === "RZ/G3L, RZ/G3SE"

        ```bash
        git clone https://git.yoctoproject.org/git/poky
        cd poky
        git checkout -b tmp 7e8674996b0164b07e56bc066d0fba790e627061
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.yoctoproject.org/meta-arm
        cd meta-arm
        git checkout -b tmp 8e0f8af90fefb03f08cd2228cde7a89902a6b37c
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://git.openembedded.org/meta-openembedded
        cd meta-openembedded
        git checkout -b tmp 89a01c3d9ad1f8fce6aeb4dd0e694cfa28d42099
        cd ${WORK}
        ```
        {: .dollar }

        ```bash
        git clone https://github.com/renesas-rz/meta-renesas
        cd meta-renesas
        git checkout -b tmp RZG3L-BSP-1.0.0
        cd ${WORK}
        ```
        {: .dollar }

5.  Enable Graphics and Video Codec

    The Graphics package and the video codec package can be used at the same time, or just one of the packages can be used individually.

    !!! note
        You need to download Graphics and Video Codec packages for this step.

        See [Step 1: Obtain Renesas RZ Linux BSP Plus source code](#step-1-obtain-renesas-rz-linux-bsp-plus-source-code).

    === "RZ/G2L"

        Graphics package is **RTK0EF0045Z14001ZJ-*.zip**.

        Video Codec package is **RTK0EF0045Z16002ZJ_*.zip**.

        - Graphics package

            !!! note
                If you want to enable the Graphics on RZ/G2L when building `#!bash core-image-weston`,
                please copy the Graphics package to working directory and run the commands below.

                If you prefer to use the OSS implementation instead of the Graphics package, please refer to the [Panfrost](../appendix/index.md#panfrost) section in the Appendix page.

                If you build `#!bash core-image-minimal`, please ignore this step.

            After copying the Graphics package, please extract the package as below.

            ```bash
            cd ${WORK}
            unzip ./RTK0EF0045Z14001ZJ-*.zip
            tar zxvf ./RTK0EF0045Z14001ZJ-*/meta-rz-features_graphics_*.tar.gz
            ```
            {: .dollar }

        - Video Codec package

            After copying the Video Codec package, please extract the package as below.

            ```bash
            cd ${WORK}
            unzip ./RTK0EF0045Z16002ZJ_*.zip
            tar zxvf ./RTK0EF0045Z16002ZJ_*/meta-rz-features_codec_*.tar.gz
            ```
            {: .dollar }

    === "RZ/G2LC"

        Graphics package is **RTK0EF0045Z14001ZJ-*.zip**.

        - Graphics package

            !!! note
                If you want to enable the Graphics on RZ/G2LC when building `#!bash core-image-weston`,
                please copy the Graphics package to working directory and run the commands below.

                If you build `#!bash core-image-minimal`, please ignore this step.

            After copying the Graphics package, please extract the package as below.

            ```bash
            cd ${WORK}
            unzip ./RTK0EF0045Z14001ZJ-*.zip
            tar zxvf ./RTK0EF0045Z14001ZJ-*/meta-rz-features_graphics_*.tar.gz
            ```
            {: .dollar }

        !!! note

            RZ/G2LC does not support Video Codecs package.

    === "RZ/G2UL"

        !!! note

            RZ/G2UL does not support Graphics and Video Codecs packages.

            Please skip this step.

    === "RZ/G3S"

        !!! note

            RZ/G3S does not support Graphics and Video Codecs packages.

            Please skip this step.

    === "RZ/G3L, RZ/G3SE"
  
        !!! Note
            Graphics and Codec functions are not supported on RZ/G3SE. If you are using RZ/G3SE, skip this section and continue with the following section.

        Graphics package is **RTK0EF0045Z14001ZJ-*.zip**.

        Video Codec package is **RTK0EF0045Z16002ZJ-*.zip**.

        - Graphics package

            !!! note
                if you want to enable the graphics on rzg3l when building `#!bash core-image-weston`,
                please copy the graphics package to working directory and run the commands below.

                if you build `#!bash core-image-minimal`, please ignore this step.

            After copying the graphics package, please extract the package as below.

            ```bash
            cd ${WORK}
            unzip ./RTK0EF0045Z14001ZJ-*.zip
            tar zxvf ./RTK0EF0045Z14001ZJ-*/meta-rz-features-*.tar.gz
            ```
            {: .dollar }

        - Video Codec package

            After copying the video codec package, please extract the package as below.

            ```bash
            cd ${WORK}
            unzip ./RTK0EF0045Z16002ZJ-*.zip
            unzip ./RTK0EF0045Z16002ZJ-*/RTK0EF0239Z00001ZJ-*.zip
            tar zxvf ./RTK0EF0045Z16002ZJ-*/meta-rz-features_codec-*.tar.gz
            tar zxvf ./meta-rz-features_codec-*_prebuilt.tar.gz
            ```
            {: .dollar }

6.  Initialize build environment

    Run an environment setup script as follows.
    
    === "RZ/G2L"

        ```bash
        cd ${WORK}
        TEMPLATECONF=${PWD}/meta-renesas/meta-rz-distro/conf/templates/rz-bsp-plus-conf/ source poky/oe-init-build-env build
        ```
        {: .dollar }

    === "RZ/G2LC"

        ```bash
        cd ${WORK}
        TEMPLATECONF=${PWD}/meta-renesas/meta-rz-distro/conf/templates/rz-bsp-plus-conf/ source poky/oe-init-build-env build
        ```
        {: .dollar }

    === "RZ/G2UL"

        ```bash
        cd ${WORK}
        TEMPLATECONF=${PWD}/meta-renesas/meta-rz-distro/conf/templates/rz-bsp-plus-conf/ source poky/oe-init-build-env build
        ```
        {: .dollar }

    === "RZ/G3S"

        ```bash
        cd ${WORK}
        TEMPLATECONF=${PWD}/meta-renesas/meta-rz-distro/conf/templates/rz-bsp-plus-conf/ source poky/oe-init-build-env build
        ```
        {: .dollar }

    === "RZ/G3L, RZ/G3SE"

        ```bash
        cd ${WORK}
        TEMPLATECONF=${PWD}/meta-renesas/meta-rz-distro/conf/templates/bsp-plus-conf/ source poky/oe-init-build-env build
        ```
        {: .dollar }

7.  Add layers

    Add necessary Yocto `#!bash meta-layers` layer as follows.

    === "RZ/G2L"

        * Graphics: Please run the command below if you need the Graphics library.

            ```bash
            cd ${WORK}/build
            bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
            ```
            {: .dollar }

        * Video Codec: Please run the command below if you need the video codec library.

            ```bash
            cd ${WORK}/build
            bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
            ```
            {: .dollar }

    === "RZ/G2LC"

        * Graphics: Please run the command below if you need the Graphics library.

            ```bash
            cd ${WORK}/build
            bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
            ```
            {: .dollar }

        !!! note

            RZ/G2LC does not support Video Codecs package.

    === "RZ/G2UL"

        !!! note

            RZ/G2UL does not support Graphics and Video Codecs packages.

            Please skip this step.

    === "RZ/G3S"

        !!! note

            RZ/G3S does not support Graphics and Video Codecs packages.

            Please skip this step.

    === "RZ/G3L, RZ/G3SE"
        !!! Note
            Graphics and Codec functions are not supported on RZ/G3SE. If you are using RZ/G3SE, skip this section and continue with the following section.


        * Graphics: Please run the command below if you need the Graphics library.

            ```bash
            cd ${WORK}/build
            bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
            ```
            {: .dollar }

        * Video Codec: Please run the command below if you need the video codec library.

            ```bash
            cd ${WORK}/build
            bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
            ```
            {: .dollar }

8.  Enable the command for writing a boot image to eMMC

    === "RZ/G2L"

        If you need to create the filesystem for the block devices on the evaluation board,
        please add `#!bash mke2fs` command sets to root filesystem by local.conf.

        !!! danger "Caution"
            If eMMC boot is required, this step is mandatory.

        ```bash
        cd ${WORK}/build
        echo 'IMAGE_INSTALL:append = " e2fsprogs-mke2fs"'>> conf/local.conf
        ```
        {: .dollar }

    === "RZ/G2LC"

        If you need to create the filesystem for the block devices on the evaluation board,
        please add `#!bash mke2fs` command sets to root filesystem by local.conf.

        !!! danger "Caution"
            If eMMC boot is required, this step is mandatory.

        ```bash
        cd ${WORK}/build
        echo 'IMAGE_INSTALL:append = " e2fsprogs-mke2fs"'>> conf/local.conf
        ```
        {: .dollar }

    === "RZ/G2UL"

        If you need to create the filesystem for the block devices on the evaluation board,
        please add `#!bash mke2fs` command sets to root filesystem by local.conf.

        !!! danger "Caution"
            If eMMC boot is required, this step is mandatory.

        ```bash
        cd ${WORK}/build
        echo 'IMAGE_INSTALL:append = " e2fsprogs-mke2fs"'>> conf/local.conf
        ```
        {: .dollar }

    === "RZ/G3S"

        If you need to create the filesystem for the block devices on the evaluation board,
        please add `#!bash mke2fs` command sets to root filesystem by local.conf.

        !!! danger "Caution"
            If eMMC boot is required, this step is mandatory.

        ```bash
        cd ${WORK}/build
        echo 'IMAGE_INSTALL:append = " e2fsprogs-mke2fs"'>> conf/local.conf
        ```
        {: .dollar }

    === "RZ/G3L, RZ/G3SE"

        If you need to create the filesystem for the block devices on the evaluation board,
        please add `#!bash bmaptool` command sets to root filesystem by local.conf.

        !!! danger "Caution"
            If eMMC boot is required, this step is mandatory.

        ```bash
        cd ${WORK}/build
        echo 'IMAGE_INSTALL:append = " bmaptool"'>> conf/local.conf
        ```
        {: .dollar }

9.  Build images

    Run `#!bash bitbake` command to build images.

    === "RZ/G2L"

        ```bash
        cd ${WORK}/build
        MACHINE=${BOARD} bitbake <image name>
        ```
        {: .dollar }

        !!! note
            Available build options (`#!bash <image name>`) are:

            * `#!bash core-image-minimal`
            * `#!bash core-image-weston`

        !!! note
            After building images, you can find them in the following directories.

            * Images: `#!bash ${WORK}/build/tmp/deploy/images/${BOARD}/`

            !!! content-wrapper no-indent table-no-sort table-no-hover ""

                +--------+------------------+---------------------------------------------------------------+
                | Device | Category         | File name                                                     |
                +========+==================+===============================================================+
                | RZ/G2L | Linux kernel     | `#!bash Image-smarc-rzg2l.bin`                                |
                |        +------------------+---------------------------------------------------------------+
                |        | Device tree file | `#!bash r9a07g044l2-smarc.dtb`                                |
                |        +------------------+---------------------------------------------------------------+
                |        | Root filesystem  | `#!bash <image name>-smarc-rzg2l.rootfs.tar.bz2`              |
                |        +------------------+---------------------------------------------------------------+
                |        | Boot loader      | * `#!bash bl2_bp_esd-smarc-rzg2l_pmic.bin`                    |
                |        |                  | * `#!bash bl2_bp_mmc-smarc-rzg2l_pmic.srec`                   |
                |        |                  | * `#!bash bl2_bp_spi-smarc-rzg2l_pmic.srec`                   |
                |        |                  | * `#!bash fip-smarc-rzg2l_pmic.srec`                          |
                |        +------------------+---------------------------------------------------------------+
                |        | Flash Writer     | `#!bash Flash_Writer_SCIF_RZG2L_SMARC_PMIC_DDR4_2GB_1PCS.mot` |
                |        +------------------+---------------------------------------------------------------+
                |        | SD image (wic)   | * `#!bash <image name>-smarc-rzg2l.rootfs.wic.gz`             |
                |        |                  | * `#!bash <image name>-smarc-rzg2l.rootfs.wic.bmap`           |
                +--------+------------------+---------------------------------------------------------------+

        !!! note
            If you need to create an SDK toolchain, run `#!bash bitbake`
            command as follows.

            ```bash
            cd ${WORK}/build
            MACHINE=${BOARD} bitbake <image name> -c populate_sdk
            ```
            {: .dollar }

            After building SDK toolchain, you can find them in the following directory.
            ```bash
            ${WORK}/build/tmp/deploy/sdk/
            ```
            {: .dollar }

    === "RZ/G2LC"

        ```bash
        cd ${WORK}/build
        MACHINE=${BOARD} bitbake <image name>
        ```
        {: .dollar }

        !!! note
            Available build options (`#!bash <image name>`) are:

            * `#!bash core-image-minimal`
            * `#!bash core-image-weston`

        !!! note
            After building images, you can find them in the following directories.

            * Images: `#!bash ${WORK}/build/tmp/deploy/images/${BOARD}/`

            !!! content-wrapper no-indent table-no-sort table-no-hover ""

                +---------+------------------+---------------------------------------------------------------+
                | Device  | Category         | File name                                                     |
                +=========+==================+===============================================================+
                | RZ/G2LC | Linux kernel     | `#!bash Image-smarc-rzg2lc.bin`                               |
                |         +------------------+---------------------------------------------------------------+
                |         | Device tree file | `#!bash r9a07g044c2-smarc.dtb`                                |
                |         +------------------+---------------------------------------------------------------+
                |         | Root filesystem  | `#!bash <image name>-smarc-rzg2lc.rootfs.tar.bz2`             |
                |         +------------------+---------------------------------------------------------------+
                |         | Boot loader      | * `#!bash bl2_bp_esd-smarc-rzg2lc.bin`                        |
                |         |                  | * `#!bash bl2_bp_mmc-smarc-rzg2lc.srec`                       |
                |         |                  | * `#!bash bl2_bp_spi-smarc-rzg2lc.srec`                       |
                |         |                  | * `#!bash fip-smarc-rzg2lc.srec`                              |
                |         +------------------+---------------------------------------------------------------+
                |         | Flash Writer     | `#!bash Flash_Writer_SCIF_RZG2LC_SMARC_DDR4_1GB_1PCS.mot`     |
                |         +------------------+---------------------------------------------------------------+
                |         | SD image (wic)   | * `#!bash <image name>-smarc-rzg2lc.rootfs.wic.gz`            |
                |         |                  | * `#!bash <image name>-smarc-rzg2lc.rootfs.wic.bmap`          |
                +---------+------------------+---------------------------------------------------------------+

        !!! note
            If you need to create an SDK toolchain, run `#!bash bitbake`
            command as follows.

            ```bash
            cd ${WORK}/build
            MACHINE=${BOARD} bitbake <image name> -c populate_sdk
            ```
            {: .dollar }

            After building SDK toolchain, you can find them in the following directory.
            ```bash
            ${WORK}/build/tmp/deploy/sdk/
            ```
            {: .dollar }

    === "RZ/G2UL"

        ```bash
        cd ${WORK}/build
        MACHINE=${BOARD} bitbake core-image-minimal
        ```
        {: .dollar }

        !!! note
            After building images, you can find them in the following directories.

            * Images: `#!bash ${WORK}/build/tmp/deploy/images/${BOARD}/`

            !!! content-wrapper no-indent table-no-sort table-no-hover ""

                +---------+------------------+---------------------------------------------------------------+
                | Device  | Category         | File name                                                     |
                +=========+==================+===============================================================+
                | RZ/G2UL | Linux kernel     | `#!bash Image-smarc-rzg2ul.bin`                               |
                |         +------------------+---------------------------------------------------------------+
                |         | Device tree file | `#!bash r9a07g043u11-smarc.dtb`                               |
                |         +------------------+---------------------------------------------------------------+
                |         | Root filesystem  | `#!bash <image name>-smarc-rzg2ul.rootfs.tar.bz2`             |
                |         +------------------+---------------------------------------------------------------+
                |         | Boot loader      | * `#!bash bl2_bp_esd-smarc-rzg2ul.bin`                        |
                |         |                  | * `#!bash bl2_bp_mmc-smarc-rzg2ul.srec`                       |
                |         |                  | * `#!bash bl2_bp_spi-smarc-rzg2ul.srec`                       |
                |         |                  | * `#!bash fip-smarc-rzg2ul.srec`                              |
                |         +------------------+---------------------------------------------------------------+
                |         | Flash Writer     | `#!bash Flash_Writer_SCIF_RZG2UL_SMARC_DDR4_1GB_1PCS.mot`     |
                |         +------------------+---------------------------------------------------------------+
                |         | SD image (wic)   | * `#!bash <image name>-smarc-rzg2ul.rootfs.wic.gz`            |
                |         |                  | * `#!bash <image name>-smarc-rzg2ul.rootfs.wic.bmap`          |
                +---------+------------------+---------------------------------------------------------------+

        !!! note
            If you need to create an SDK toolchain, run `#!bash bitbake`
            command as follows.

            ```bash
            cd ${WORK}/build
            MACHINE=${BOARD} bitbake <image name> -c populate_sdk
            ```
            {: .dollar }

            After building SDK toolchain, you can find them in the following directory.
            ```bash
            ${WORK}/build/tmp/deploy/sdk/
            ```
            {: .dollar }

    === "RZ/G3S"

        ```bash
        cd ${WORK}/build
        MACHINE=${BOARD} bitbake core-image-minimal
        ```
        {: .dollar }

        !!! note
            After building images, you can find them in the following directories.

            * Images: `#!bash ${WORK}/build/tmp/deploy/images/${BOARD}/`

            !!! content-wrapper no-indent table-no-sort table-no-hover ""

                +--------+------------------+---------------------------------------------------------------+
                | Device | Category         | File name                                                     |
                +========+==================+===============================================================+
                | RZ/G3S | Linux kernel     | `#!bash Image-smarc-rzg3s.bin`                                |
                |        +------------------+---------------------------------------------------------------+
                |        | Device tree file | `#!bash r9a08g045s33-smarc.dtb`                               |
                |        +------------------+---------------------------------------------------------------+
                |        | Root filesystem  | `#!bash <image name>-smarc-rzg3s.rootfs.tar.bz2`              |
                |        +------------------+---------------------------------------------------------------+
                |        | Boot loader      | * `#!bash bl2_bp_esd-smarc-rzg3s.bin`                         |
                |        |                  | * `#!bash bl2_bp_mmc-smarc-rzg3s.srec`                        |
                |        |                  | * `#!bash bl2_bp_spi-smarc-rzg3s.srec`                        |
                |        |                  | * `#!bash fip-smarc-rzg3s.srec`                               |
                |        +------------------+---------------------------------------------------------------+
                |        | Flash Writer     | `#!bash FlashWriter-smarc-rzg3s.mot`                          |
                |        +------------------+---------------------------------------------------------------+
                |        | SD image (wic)   | * `#!bash <image name>-smarc-rzg3s.rootfs.wic.gz`             |
                |        |                  | * `#!bash <image name>-smarc-rzg3s.rootfs.wic.bmap`           |
                +--------+------------------+---------------------------------------------------------------+

        !!! note
            If you need to create an SDK toolchain, run `#!bash bitbake`
            command as follows.

            ```bash
            cd ${WORK}/build
            MACHINE=${BOARD} bitbake <image name> -c populate_sdk
            ```
            {: .dollar }

            After building SDK toolchain, you can find them in the following directory.
            ```bash
            ${WORK}/build/tmp/deploy/sdk/
            ```
            {: .dollar }

    === "RZ/G3L, RZ/G3SE"

        ```bash
        cd ${WORK}/build
        MACHINE=${BOARD} bitbake <image name>
        ```
        {: .dollar }

        !!! note
            Available build options (`#!bash <image name>`) are:

            * `#!bash core-image-minimal`
            * `#!bash core-image-weston`

        !!! note
            After building images, you can find them in the following directories.

            * Images: `#!bash ${WORK}/build/tmp/deploy/images/${BOARD}/`

            !!! content-wrapper no-indent table-no-sort table-no-hover ""

                +--------+------------------+---------------------------------------------------------------+
                | Device | Category         | File name                                                     |
                +========+==================+===============================================================+
                | RZ/G3L | Linux kernel     | `#!bash Image-smarc-rzg3l.bin`                                |
                |        +------------------+---------------------------------------------------------------+
                |        | Device tree file | `#!bash r9a08g046l48-smarc.dtb`                               |
                |        +------------------+---------------------------------------------------------------+
                |        | Root filesystem  | `#!bash <image name>-smarc-rzg3l.rootfs.tar.bz2`              |
                |        +------------------+---------------------------------------------------------------+
                |        | Boot loader      | * `#!bash bl2_bp_esd-smarc-rzg3l.bin`                         |
                |        |                  | * `#!bash bl2_bp_mmc-smarc-rzg3l.srec`                        |
                |        |                  | * `#!bash bl2_bp_spi-smarc-rzg3l.srec`                        |
                |        |                  | * `#!bash fip-smarc-rzg3l.srec`                               |
                |        +------------------+---------------------------------------------------------------+
                |        | Flash Writer     | `#!bash Flash_Writer_SCIF_RZG3L_SMARC_LPDDR4.mot`             |
                |        +------------------+---------------------------------------------------------------+
                |        | SD image (wic)   | * `#!bash <image name>-smarc-rzg3l.rootfs.wic.gz`             |
                |        |                  | * `#!bash <image name>-smarc-rzg3l.rootfs.wic.bmap`           |
                +--------+------------------+---------------------------------------------------------------+

        !!! note
            If you need to create an SDK toolchain, run `#!bash bitbake`
            command as follows.

            ```bash
            cd ${WORK}/build
            MACHINE=${BOARD} bitbake <image name> -c populate_sdk
            ```
            {: .dollar }

            After building SDK toolchain, you can find them in the following directory.
            ```bash
            ${WORK}/build/tmp/deploy/sdk/
            ```
            {: .dollar }
        
        !!! note
            The RZ/G3L EVK is equipped with a MIPI DSI sub-board, the default display output setting of the Kernel is configured for MIPI DSI.<br>
            If you want to change the display output interface, please refer to the "LCDC Software Manual"*"LINK URL* for configuration instructions.

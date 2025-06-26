## 1. Set up a build host environment

1.1 Recommended Hardware for the host

- Intel Core-i7 Processor (>= 4 cores)
- at least 16GB of Memory
- at least 500GB Disk sapce
- Ubuntu 20.04 LTS 64-bit version for Yocto Project Build
- High-speed network connectivity

1.2 Essential host Packages are required to be installed on your host 

```sh
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev pylint xterm zstd liblz4-tool curl git python-is-python3
```
1.3 Install the kas setup tool.

```sh
$ sudo -H pip3 install kas

```
## 2. Fetch the source from the git location as below

2.1 Create a working directory. we're creating "COM-HPC-ALT".

```sh
$ mkdir COM-HPC-ALT
$ cd COM-HPC-ALT
```

2.2 Checkout the repository for AVA platform
```sh
$ git clone https://github.com/ADLINK/meta-adlink-ampere.git -b scarthgap
$ cd COM-HPC-ALT
```

2.2 Build via Kas
```sh
$ kas build ava_flasher.yml
```
2.3 Image is generated as adlink-image-validation-*.wic.gz in <build_dir>/tmp/deploy/image/ava/.```

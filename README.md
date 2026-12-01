# Linux Drivers Exam

This repository contains the exams about Linux driver development.

## Process

1. Fork this repository into your GitHub account.
1. Clone your repository onto your PC.
1. Create a new branch named "answers/\<your name\>".
1. Fill in the "candidate.md" file with your name and the current date.
1. Add and commit the change.
1. Select the directory indicated by the examiner.
1. Answer the questions as requested in the "exam.md" file.
1. Commit after answering each question at least.
1. Push your branch to your GitHub repository. You can do this several times during the exam (it is safer).

## Installation

**The candidate's PC must run any Linux distribution with the Docker tools installed.**

### Install the toolchain

Download the toolchain [archive](https://github.com/mchalain/br_training/releases/download/training-2026/arm-buildroot-linux-gnueabihf_sdk-buildroot.tar.gz).

```shell
wget https://github.com/mchalain/br_training/releases/download/training-2026/arm-buildroot-linux-gnueabihf_sdk-buildroot.tar.gz
```

Untar the archive in this directory.

```shell
tar -xf ./arm-buildroot-linux-gnueabihf_sdk-buildroot.tar.gz
```

Move into the exam directory.

```shell
cd exam<the selected exam>
```

Download the [Docker script](https://github.com/mchalain/br_training/releases/download/training-2026/docker.sh)

```shell
wget https://github.com/mchalain/br_training/releases/download/training-2026/docker.sh
chmod a+x docker.sh
```

Open a second terminal in the same directory, and start the Docker container.

```shell
./docker.sh ./arm-buildroot-linux-gnueabihf_sdk-buildroot
```

You should have 2 terminals: one with direct access to the files, and the other with the tools configured to build your answer.

Do not use any other toolchain, otherwise your answers will be wrong. I can check the toolchain from your answers.

### Prepare your Raspberry Pi

Download the [Raspberry Pi image](https://github.com/mchalain/br_training/releases/download/training-2026/training_rpi3.img).

```shell
wget https://github.com/mchalain/br_training/releases/download/training-2026/training_rpi3.img
```

Insert a µSD card into your PC, check the device name, and unmount any existing partitions.

```shell
sudo dmesg
mount
umount /media/user/bootfs
umount /media/user/rootfs
```

Flash the new image onto the µSD card.

```shell
sudo dd if=./training_rpi3.img of=<the device path> bs=1M
```

Insert the µSD card into the Raspberry Pi, then plug in the network cable and the power cable.

The Raspberry Pi image is built for this exam; any other image may not work with the toolchain.

## Connecting to the Raspberry Pi

The user on the OS image is "root" and the password is "training".

### SSH connection

The DHCP server should be configured to assign a specific address to your board, based on its MAC address.

```shell
ssh root@192.168.140.170
```

### Serial (TTL) connection

You must know how to connect the TTL-to-USB converter to the Raspberry Pi. On the PC, a new USB device must appear as "/dev/ttyUSB0" or "/dev/ttyACM0".

Install the serial terminal tool.

```shell
sudo apt install minicom
```

Open the terminal on the USB device.

```shell
sudo minicom -D /dev/ttyUSB0
```

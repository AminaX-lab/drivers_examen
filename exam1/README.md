# Exam 1

The command to build into the container is :

```shell
make -C /opt/toolchain SRCDIR=$PWD
```

You must provide all *\*.c Kbuild* files for each project.

## The image startup

Connect to the Raspberry Pi, and copy the output of the following command from the Raspberry Pi.

```shell
dmesg -c
```

Write the copied text into the "answer1.log" file, add this file to your repository and commit it.

Several solutions are available: with the cursor, a redirection to a file, and a transfer from the Raspberry Pi to the PC.

## First driver

Write a simple driver named mydriver that prints a "Hello world" string when it is loaded. Copy the driver to the Raspberry Pi.

On the Raspberry Pi, run the following commands.

```shell
insmod ./mydriver.ko
rmmod mydriver
dmesg -c
readelf -s comment ./mydriver.ko
```

Copy the result into the "answer2.log" file, add this file to your repository and commit it.

Add your source files and commit them.

## Second driver

Write a driver that creates an entry in the device system. The inode must write the "Hello world" string to the terminal. Copy the driver to the Raspberry Pi.

On the Raspberry Pi, run the following commands.

```shell
insmod ./mydriver.ko
cat /dev/mydriver
rmmod mydriver
dmesg -c
```

Copy the result into the "answer3.log" file, add this file to your repository and commit it.

Add your source files and commit them.

## Third driver

Write a driver that uses a device tree overlay to create an entry in the device system. The name of the device must be set in the device tree overlay. Copy the driver to the Raspberry Pi.

Write a device tree overlay to create a "mydevice1" device entry, and a second one to create "mydevice2". Copy the files to the Raspberry Pi.

```shell
dtoverlay ./mydevice1.dtbo
insmod ./mydriver1.ko
cat /dev/mydevice1
dmesg -c
dtoverlay ./mydevice2.dtbo
cat /dev/mydevice2
dmesg -c
rmmod mydriver1
```

Copy the result into the "answer4.log" file, add this file to your repository and commit it.

Add your source files and commit them.

## Temperature sensor

For your company you must use a temperature sensor into a cabinet, and control the ambiant.

The Raspberry Pi is connected to a [LPS25H sensor](https://www.st.com/resource/en/datasheet/lps25h.pdf).

Write the driver to manage the temperature. You must use an external application to split sensor driver and the future fan controler.

Return the Raspberry Pi to the examiner with the driver installed.

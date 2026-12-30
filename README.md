# Build Your Own USB Keyboard -- An Introduction to USB Standards

## Introduction

This Github Repository is geared towards teaching you USB standards, and then implementing it to create a keyboard. From here you should have the necessary knowledge to create many basic USB HID (We'll get into what that means later) devices. This tutorial requires you to have a good grasp of python basics, but does not require prior knowledge of USB standards. The project will be separated into 3 "levels," the levels are separated by the materials at your disposal. The specific matreials are listed in the "Required Materials" section.


## Required Materials

All levels: Raspberry Pi Pico (1 or 2)

Level 1: N/A

Level 2: Wires, Buttons, Diodes, Breadboard

Level 3: Everything in level 2 except replace a breadboard with a perfboard


## All levels

This section will give you a code baseline, along with the neccesary knowledge of USB Standards to understand everything detailed in this project. First off, we will use MicroPython for the pi pico, let's go ahead and set that up before we get in the nitty-gritty of the standards

## Setting up micropython

### TO-DO

## USB Standards Pt. 1

First off, this is probably the heftiest of all sections as the USB 3.0 Standards Manual is 650 pages. Don't let this scare you off as we do not need close to as many of these pages. We only require information on what data to send through our USB port. First off, every USB device is different. The U in USB stands for Universal after all. The question is, how do we make the same computer port allow devices ranging from mice, to phone chargers. The answer to that question is descriptors. When a USB device is first plugged into a computer, it sends the computer its descriptors. The descriptors lay out everything about the USB device. This is where we tell the computer that our keyboard is, well, a keyboard. 

### USB Decriptors

There are many different kinds of descriptors. Each descriptor is a list of parameters which are normally visuallized as hexadecimal numbers (For example: 0x1B or 0xFF). I would suggest pulling up a table or decimal to hexadecimal conversion calculator whether you know how the hex numbering system works or not. The first descriptor that is on every single USB device is called the device descriptor. The device descriptor lays out the main broad strokes of of the USB device, and then each different descriptor gets more and more specific.

Each descriptor will be shown using a table, as it is the simplest way to learn each parameter used. Each table is a more beginner friendly version of the tables listed on the [Beyondlogic](https://www.beyondlogic.org/usbnutshell/usb5.shtml) website

| Parameter Name | Size  (Bytes) | Description |
| -------------- | ------------- | ----------- |
| bLength        | 1             | This is the size of the descriptor, in bytes. Usually 18 bytes |
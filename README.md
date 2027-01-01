# Build Your Own USB Keyboard -- An Introduction to USB Standards UNFINISHED

## Introduction

This Github Repository is geared towards teaching you USB standards, and then implementing it to create a keyboard. From here you should have the necessary knowledge to create many basic USB HID (We'll get into what that means later) devices. This tutorial requires you to have a good grasp of python basics, but does not require prior knowledge of USB standards. The project will be separated into 3 "levels," the levels are separated by the materials at your disposal. The specific matreials are listed in the "Required Materials" section.

## Required Materials

All levels: Raspberry Pi Pico (Any kind)

Level 1: N/A

Level 2: Wires, Buttons, Diodes, Breadboard

Level 3: Everything in level 2 except replace a breadboard with a perfboard

## All levels

This section will give you a code baseline, along with the neccesary knowledge of USB Standards to understand everything detailed in this project. First off, we will use MicroPython for the pi pico, let's go ahead and set that up before we get in the nitty-gritty of the standards

## Setting up micropython

With you pi pico, hold the white "BOOTSEL" button on the board and plug it up. The board should appear as a drive on your computer. Visit the [Micropython website](https://micropython.org/download/RPI_PICO/) and download the latest .uf2 file from the site. You can now click and drag the .uf2 file into the pico's storage drive. Congratulations, you now have micropython!

Although there are multiple ways to edit micropython code, I would suggest using the micropico extension on VS Code. If this does not work for you, you can do your own research on a text editor that more suits your needs.

If using micropico on VS Code, on a new folder use the keybind Ctrl + Shift + P. From here type in "Micropico: Initialize Micropico Project." This will give you all the neccesary files to start coding your own keyboard. We only need to make one change. That is to create a "boot.py" file if it is not found, and delete the "main.py" file if it was created during initialized. This allows us to set up everything for the USB device before it even fully boots up, leading to a smoother intialization.

Keep you editor open as we will be adding/editing code throughout the process.

## USB Standards Pt. 1

First off, this is probably the heftiest of all sections as the USB 3.0 Standards Manual is 650 pages. Don't let this scare you off as we do not need close to as many of these pages. We only require information on what data to send through our USB port. First off, every USB device is different. The U in USB stands for Universal after all. The question is, how do we make the same computer port allow devices ranging from mice, to phone chargers. The answer to that question is descriptors. When a USB device is first plugged into a computer, it sends the computer its descriptors. The descriptors lay out everything about the USB device. This is where we tell the computer that our keyboard is, well, a keyboard.

### Device Decriptor

There are many different kinds of descriptors. Each descriptor is a list of parameters which are normally visuallized as hexadecimal numbers (For example: 0x1B or 0xFF). I would suggest pulling up a table or decimal to hexadecimal conversion calculator whether you know how the hex numbering system works or not. The first descriptor that is on every single USB device is called the device descriptor. The device descriptor lays out the main broad strokes of of the USB device, and then each different descriptor gets more and more specific.

Each descriptor will be shown using a table, as it is the simplest way to learn each parameter used. Each table is a more beginner friendly version of the tables listed on the [Beyondlogic](https://www.beyondlogic.org/usbnutshell/usb5.shtml) website.

#### Device Descriptor Table

Do not try and memorize or fully understand these tables yet, as they start to make more sense when we put them into code. It is recommended to use these tables as a reference when writing your own descriptors.

| Parameter Name     | Size  (Bytes) | Description                                                                                                                         |
| --------------     | ------------- | -----------                                                                                                                         |
| bLength            | 1             | The size of the descriptor, in bytes. Always 18 bytes or 0x12                                                                       |
| bDescriptorType    | 1             | This tells the computer what kind of descriptor this is, a device descriptor is represented with "0x01"                             |
| bcdUSB             | 2             | The USB Specification number. In our case 2.00                                                                                      |
| bDeviceClass*      | 1             | The class of the USB device                                                                                                         |
| bDeviceSubClass    | 1             | The subclass of the USB device.                                                                                                     |
| bDeviceProtocol    | 1             | The protocol code of the USB device, it is paired with the class and subclass.                                                      |
| bMaxPacketSize     | 1             | Max packet size for endpoint zero. We will discuss what this is in greater detail later. The valid sizes are 8, 16, 32, 64          |
| idVendor           | 2             | This is the ID of the company that created the device. For example, Sony has the Vendor ID of "0x4C 0x05"                           |
| idProduct          | 2             | This is the ID of the product set by the company who created it. For example, a PS3 controller has the ID of "0x68 0x02"            |
| bcdDevice          | 2             | This is the release number of the device. It represents the highest version of USB it supports. For example USB 2.00 or "0x00 0x02" |
| iManufacturer      | 1             | This is the index of the Manufacturer in the String Descriptor. We will further discuss this descriptor later                       |
| iProduct           | 1             | This is the index of the Product name in the String Descriptor. We will further discuss this descriptor later                       |
| iSerialNumber      | 1             | This is the index of the Serial Number in the String Descriptor. We will further discuss this descriptor later                      |
| bNumConfigurations | 1             | Number of possible configurations.                                                                                                  |

*If you are curious of all classes able to be defined in this descriptor, visit [this page](https://www.usb.org/defined-class-codes) on the USB.org website. All Valid classes in this descriptor are listed as "Device" or "Both" in the "Descriptor Usage" column.

#### Device Descriptor Code

As the device descriptor is a string of bytes, we will use an array, then type cast it to a bytes object. Let's go down the list of all paramters for the device descriptor and see what we will need to enter for each one.

<ins>bLength:</ins> As stated in the table, this is always set to 0x12.

<ins>bDescriptorType:</ins> As stated in the table, this is set to 0x01.

<ins>bcdUsb:</ins> This parameter is two bytes long. The numbers after the decimal go first, and the number before goes after. So, to make 2.00, we will write 0x00 and 0x02.

<ins>bDeviceClass:</ins> The class we need is actually specified in a later descriptor. So, we can just use 0x00 for this descriptor.

<ins>bDeviceSubClass:</ins> As we have no class set for this descriptor, we will also set the subclass to 0x00

<ins>bDeviceProtocol:</ins> As the protocol is paired with the class and subclass, we will also set this to 0x00

<ins>bMaxPacketSize:</ins> While we will learn what endpoint zero is later. This just defines that if a packet is too large in that endpoint, we will split it up into multiple. This isn't super important for what we need, so we just can use 0x40.

<ins>idVendor:</ins>

<ins>idProduct:</ins>

<ins>bcdDevice:</ins> This parameter is two bytes long. We can just state that the keyboard can use up to USB 2.00, so we will write 0x00 and 0x02.

<ins>iManufacturer:</ins> While we have not gotten to this descriptor, it is generally a descriptor of names. This paramter says what index in the descriptor the manufacturer name is. Let's not make this complicated and just start at 0x00.

<ins>iProduct:</ins> This is the same as iManufacturer except it is the index of the product name. Let's just keep counting up from here and write 0x01.

<ins>iSerialNumber:</ins> This is the same as the last 2, except it is the index of a serial number. Let's keep counting and use 0x02.

<ins>bNumConfiguration:</ins> This is the number of configurations a USB device has. Sometimes a device will work differently when plugged in. For example, in some devices it can be powered by the USB port, but in others it prefers using its batteries. Our keyboard will work the same no matter what it is plugged into so we can use 0x01.

The final variable should look like this.

```python
_desc_dev = bytes(
    [
        0x12,  # bLength
        0x01,  # bDescriptorType: Device
        0x00,
        0x02,  # USB version: 2.00
        0x00,  # bDeviceClass: vendor
        0x00,  # bDeviceSubClass
        0x00,  # bDeviceProtocol
        0x40,  # bMaxPacketSize
        VID & 0xFF,
        VID >> 8 & 0xFF,  # VID
        PID & 0xFF,
        PID >> 8 & 0xFF,  # PID
        0x00,
        0x01,  # bcdDevice: 1.00
        0x00,  # iManufacturer
        0x01,  # iProduct
        0x02,  # iSerialNumber
        0x01,  # bNumConfigurations: 1
    ]
)
```

Normally we would be able to move onto the next descriptor, but it requires some more background information which will be detailed in the next section.

### Endpoints

Endpoints will take a little bit of effort to understand. Endpoints are specifc, logical points when can send our data through. Essentially, we can setup multiple endpoints and they all send data or take data their own unique way. There are four kinds of endpoints. Although we will only use 2, it is important we know all of them for future devices. The four types and a brief summary for each one is listed below.

#### Endpoint/Transfer Types

You may see me use "endpoint" and "transfer" interchangably in this section. This is because we define each type of endpoint by how they transfer data. So for example, Control Endpoint (Which we will get into soon) transfers data using a control transfer. Due to the complexity of the endpoints, each explanation will be an oversimplification of everything that really goes on during a transfer. Just enough information to get us by for this project. After finishing your keyboard (or before if you're feeling spicy) I would suggest reading over the "Endpoint Types" page on the beyond logic website [here](https://www.beyondlogic.org/usbnutshell/usb5.shtml) .

##### Control Endpoint / Endpoint Zero

Remember earlier in the device descriptor table where I had mentioned an endpoint zero? This is what it is. Every USB device is required to have an endpoint zero, and it is always a control endpoint. Endpoint zero is used for setup when the USB device is first plugged into the computer. The computer will ask for the device's descriptors, and the computer will the setup the device from there. For example, if the USB device is a mouse, the computer will then intialize the device as a mouse on the computer-side. The computer will then listen to the mouse, and move accordingly. But how exactly does it send that data through? This is where we learn how a control transfer actually sends data.

A control transfer is the most complex of all transfers because it comes in three stages: the setup stage, the data stage, and the status stage. An crude oversimplification of the setup stage is that it accomplishes two main goals. The computer sends a setup packet which states the kind of request the transfer is, and the last packet is sent from the USB device. The last packet states whether the USB got all information needed from the previous packets. TO-DO: MAKE THIS MAKE MORE SENSE

The next stage, the data stage is actually optional. Included in one of the packets sent in the setup stage is data stating how much data is being sent. If the amount of data exceeds the maximum packet size set in the previous device descriptor, this will be sent in multiple packets. The sending device can send what's called a NAK packet, this means that there is no data to send, but everything is working.

The final stage is the status stage. The receiving device can send one of three packets: An ACK packet, which states everything went smoothly and the device is ready to continue, A STALL packet which states an error has occured, or a NAK packet, which states that the device is still processing and to check back in later.

##### Interrupt Endpoint

The easiest way to explain an interrupt transfer, is that it is URGENT. Interrupt transfers are what keyboards use to state that a key has been pressed/released. What makes interrupt transfers important is that they can occur when needed. The computer will poll, or look for one every so often, but it does not require a response everytime. This allows the keyboard to only tell the computer the state of the keys (pressed or not pressed) when it changes, instead of 50 times a second. It's simply more efficient.

When the computer polls the data for an interrupt endpoint, if there is data to send, the USB device will send it. If data is sent successfully, the computer will send an ACK packet stating everything worked. If no data was sent, the the computer responds with a NAK packet. If an error occured, a STALL is sent.

##### Isochronous Endpoint

TO-DO

##### Bulk Endpoint

TO-DO

##### Endpoints Summary

There are multiple endpoints used for sending different kinds of data. When it comes to remembering what ACK, NAK, and STALL mean, always remember: ACK is a successful transfer, NAK is usually no data or something is unfinished, and STALL is an error.

### Interfaces

Think of an interface as a group of endpoints. Many USB devices can actually work like multiple USB devices. For example, a device could act as a mouse, and a keyboard. This would require two interfaces. Each interface would have their own group of endpoints. One with the endpoints a mouse would use, and one with endpoints a keyboard would use. Think of each interface as what device the computer thinks the USB device is. Our keyboard will have one interface which defines it as a keyboard. Each interface has its own descriptor which details what kind of device it is, along with its endpoints. We will learn more about the descriptors soon.

### HID (Human Interface Devices)

Let's start with the easiest topic to wrap your head around. An HID device, otherwise known as a Human Interface Device. These are USB devices that gives the computer data based on what you, the user, do. For example, mice tell the computer to move the cursor when you move the physical mouse. Keyboards tell the computer to put letters in the search bar when you type. The HID specification document can be found [here](https://usb.org/sites/default/files/hid1_11.pdf) .

HID devices also have their own descriptor (yes this is getting redundant). We will go over this later.

### Configuration Descriptor

The final parameter in the device descriptor is the number of configurations. You need to write as many configuration descriptors as there are configurations. For example, if the number of configurations is set to 0x02 or 2, then we need 2 separate configuration descriptors. A more beginner friendly table is laid out below similar to the device descriptor.

#### Configuration Hierarchy

Think of the descriptors like a tree. The device descriptor is the tree trunk. The tree then splits off into branches. Each branch is a configuration descriptor. Each branch has twigs that branch off of that and so on. If you hear mention of a configuration hierarchy, that means the configuration descriptor, as well as all descriptors that succeed it, or "twigs that branch off of the configuration descriptor branch." THE DEVICE DESCRIPTOR IS NOT INCLUDED IN THE CONFIGURATION HIERARCHY. This is because the configuration hierarchy is almost like every full configuration, it includes the main configuration descriptor, as well as all of the endpoint descriptors, etc, that is encompasses.

#### Configuration Descriptor Table

TO-DO MAKE SURE THESE ARE TRUE WHEN MY PI STOPS ACTING UP

| Parameter Name      | Size  (Bytes) | Description                                                                                                                       |
| --------------      | ------------- | -----------                                                                                                                       |
| bLength             | 1             | The size of the descriptor, in bytes. Always 9 bytes or 0x09                                                                      |
| bDescriptorType     | 1             | This tells the computer what kind of descriptor this is, a configuration descriptor is represented with "0x02"                    |
| wTotalLength        | 2             | Size of configuration hierarchy. Not all hierarchies have the same descriptors so this is not one specific number like "bLength"  |
| bNumInterfaces      | 1             | This is the number of interfaces. Each interface has it's own descriptor which we will define separately                          |
| bConfigurationValue | 1             | Whatever number you set, is the number the computer will use to select this configuration. This can be anything from 0x00 to 0xFF |
| iConfiguration      | 1             | This is the index of the configuration description in the String Descriptor. We will further discuss this descriptor later        |
| bmAttributes*       | 1             | This sets the many power settings of the USB device, this will be explained further under the table                               |
| bMaxPower           | 1             | This is the max amount of power the device drains in mA. This is in increments of 2 to a max of 500. For example, 0x08 is 16 mA   |

*Think of the number you enter in the bmAttributes paramter as a byte. bits 0 - 4 are set to 0 as they are reserved. Bit 5 defines if remote wakeup is enabled. Bit 6 defines if the device is self powered. Bit 7 is a legacy setting for USB 1 and is now always set to 1.

Remote wakeup allows the device to wake up the computer when it is suspended.

### Interface Descriptor

The interface descriptor is the next descriptor in the configuration hierarchy. The amount of interface descriptors is decided by the "bNumInterfaces" parameter in the configuration descriptor. The interface descriptor is shown below.

#### Interface Descriptor Table

| Parameter Name      | Size  (Bytes) | Description                                                                                                                         |
| --------------      | ------------- | -----------                                                                                                                         |
| bLength             | 1             | The size of the descriptor, in bytes. Always 9 bytes or 0x09                                                                        |
| bDescriptorType     | 1             | This tells the computer what kind of descriptor this is, an interface descriptor is represented with "0x04"                         |
| bInterfaceNumber    | 1             | This is number of the interface. The first interface is 0x01, the next is 0x02 and so on                                            |
| bAlternateSetting*  | 1             | This specifies an alternate setting/interface. See below for the possible settings.                                                 |
| bDescriptorType     | 1             | This tells the computer what kind of descriptor this is, an interface descriptor is represented with "0x04"                         |
| bNumEndpoint        | 1             | This is the amount of endpoints in the interface                                                                                    |
| bInterfaceClass     | 1             | The class of the USB device, we will use "0x03" as this is the HID device class as shown in the class codes page on the USB website |
| bInterfaceSubClass  | 1             | The subclass of the USB device, we will use "0x00" as the only subclass for HID devices is unneeded for a keyboard.                 |
| bInterfaceProtocol  | 1             | The protocol code of the USB device, the protocol code for a keyboard is 0x01.                                                      |
| iInterface          | 1             | This is the index of the Serial Number in the String Descriptor. We will further discuss this descriptor later                      |

*If you have two descriptors but only need one at a time, you can use the bAlternateSetting parameter. Think of it like changing the settings. A computer can change the descriptor needed as it sees fit. For a keyboard, we have no need for this setting so we always set it to 0x00.

### HID Descriptor

The HID descriptor is only used if the HID class is selected in the interface descriptor. The table is shown below.

#### HID Descriptor Table

As the descriptor is class specific, it is actually not shown on the beyondlogic website. The HID descriptor can be found on page 22 of the HID specifications linked in the "HID (Human Interface Devices)" section

| Parameter Name      | Size  (Bytes) | Description                                                                                                                         |
| --------------      | ------------- | -----------                                                                                                                         |
| bLength             | 1             | The size of the descriptor, in bytes. In our case 9 bytes or 0x09                                                                   |
| bDescriptorType     | 1             | This tells the computer what kind of descriptor this is, an HID descriptor is represented with "0x21"                               |
| BcdHID              | 2             | The HID Specification number. In our case 1.11                                                                                      |
| bCountryCode        | 1             | The country code of the device.                                                                                                     |
| bNumDescriptors     | 1             | The number of report descriptors, we will get into these soon                                                                       |
| bDescriptorType*    | 1             | The kind of descriptor that the "bNumDescriptors" parameter is referencing                                                          |
| wDescriptorLength   | 2             | The length of the report descriptor that the "bNumDescriptors" parameter is referencing                                             |
| BcdHID              | 2             | The HID Specification number. In our case 1.11                                                                                      |

*The bDescriptorType value is a number representing what kind of descriptor. The table stating what number represents what descriptor is on page 49 of the HID specifications.

The HID descriptor has two more optional parameters that we do not use. If you would like to learn more, the optional parameters are found on page 22 of the HID specifications. Remember, if you add more parameters, you will need to change the bLength parameter to match the change in size.

#### HID Descriptor Code

TO-DO

### HID Report Descriptor

Before we get into the descriptor table itself, it is important to learn what the report descriptor even is. At it's core, it describes to the computer what data is being sent, and how to read it. For example, if there is a keypad that has numbers 1-8, then the keypad should only send one byte in the data portion of each transfer. Each bit of the byte is a different number. For example, bit 1 is the number 1, bit 2 is the number 2. If the user presses down on the number 1, the first bit would become 1 instead of 0. The computer would see this, and because of the report descriptor, know that means the number 1 has been pressed. Well what if the keypad has 0-9? Well it can't send partial bytes, so it would have to send two bytes. Let's say the first byte still has the same 1-8, the byte 2 would have its first bit be the number 0, while its second be the number 9. The report descriptor would then state that the last 6 bits do not have any data so do not try to read data from them.

Report descriptors are a little more difficult to write as they use what's called HID usage tables. The document detailing all usage tables can be found on the USB website [here](https://usb.org/document-library/hid-usage-tables-17) . As always, this is just for reference and should not be memorized. The usage tables consist of usage pages, which are groups of "usages". If you would like the find the left ctrl key, you would look inside the "Keyboard/Keypad Page," and then look for the "Keyboard LeftControl" usage.

This can be very time consuming and one mishap could break the entire descriptor. This is why we use a tool called Waratah which stands for "What A Really Awesome Tool for Authoring HIDs." The download for Waratah can be found at [this](https://github.com/microsoft/hidtools/releases) Github repo by Microsoft. Waratah takes a little to get used to as it uses a "TOML-like hierarchal language".

To use Waratah, you need to provide it a .wara file. Let's go ahead and make one. In your text editor make a new file and name it "report.wara". When defining an HID device in Waratah, we use an "applicationCollection". The "applicationCollection" is what's called a section. All sections group different things together, whether that be usage pages or usages themselves. All sections are stated with double brackets, or [[]]. So let's start our file with this:

```wara
[[applicationCollection]]
```

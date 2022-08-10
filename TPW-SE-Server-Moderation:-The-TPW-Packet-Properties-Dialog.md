# SIM Theme Park Packet Properties
This is an advanced dialog -- it can be used for troubleshooting, debugging, development, and research.

# Walkthrough

![image](https://user-images.githubusercontent.com/16988651/183790018-cf0d1a42-2d55-4e21-92d0-e875f9bfcbc1.png)

The dialog has many functions, all of which are laid out for you in a left -> right fashion.
It is highly recommended to play around with all of the functions to gain an understanding of their various use-cases. 

## Navigation Pane
The navigation pane can be found on the left-side. 

### Header Data
Header Data contains information about the Header of a TPW Packet file. The Header always contains the `MSGCODE, Param1, Param2, LENGTH, Param3, PacketIndex`. For more information, please visit the respective page in the Wiki. 

Those fields can be found labelled for you in this page. 

Towards the bottom, you will find `System Information`. This information pertains to the information TPW-SE is able to gain about the packet. 
The default value is as follows:

> `Netcode = TPW,BOSS` - This is because Theme Park World's netcode is likely code-named BOSS internally, judging by the allusions to it in packets.        

> `TPWUX Version = v0.3` - This is the version number of the Command Center you're using.

> `TPWAPI Version = v0.3C` - This is the version number of the TPW-SE API you're using.

> `TPWAPI Server = Quazar.TPW-SE` - All versions of TPW-SE use a version of Quazar, which is a net code designed by me. This value should never change.

### Body Data
Is blank.

### Import/Export
This allows you to import a **Template** or Export the packet to a .dat (dump) or a .tpwpacket file which contains both the dump and the template info (*.tpwtemplate) embedded.

## Hex Editor
The Hex Editor is in the middle.

It can be used to SELECT regions of the data contained in the packet for use in TPW Packet Templates. Otherwise, the data is immutable. 

## Data Preview
Data preview can be found on the right-side. 

### Data Format
You can change the format of the Packet contents on-the-fly. This is useful for investigating what certain bytes mean by translating them into `ASCII, Unicode, Raw Bytes as Decimals, Raw Bytes as Hexadecimals`

You can view these changes in the space provided below this section.

This section additionally will reflect the sections defined in the TPW Packet Template you're using.

## Templater (and TPW Packet Templates)
This section is used to create and modify a TPW Packet Template.

### What is a TPW Template?
It allows you to mark (effectively COMMENT) regions of the packet that you have found to be important. You can select a start and end index in the Hex Editor, mark the type of the data: `BYTE, WORD, DWORD, Byte Array, ASCII Text, Unicode Text`, give it a color, Name, and Description.

This allows others to then apply your template, to gain access to the knowledge you have on that particular packet. 

### Saving Templates
Is achieved through the Import/Export tab in the Navigation pane. 

**File Type is: *.tpwtemplate*

### Loading Templates
Is achieved through the Import/Export tab in the Navigation pane. 

**File Type is: *.tpwtemplate*

The Labels Tab reflects the information provided in the Template. It otherwise will be blank.

### Help Tab
![image](https://user-images.githubusercontent.com/16988651/183791888-4fb2470c-3f6a-4152-8291-54e63b04015c.png)
_General information about templates._
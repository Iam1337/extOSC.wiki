OSC console displays a list of all transmitted and received packets.

The console window is divided into two parts. 

## Left Panel
The left panel displays the list of received and sent packets, and its options. Also you can use right click on item in list.
### Options
* **Clear** - clear packet list.
* **Received** - show or hide received packets.
* **Transmitted** - show or hide transmitted packets.
* **Filter** - the field for sorting packages by the address.
* **Track Last** - sets focus on the newest package in the list.
### Filter
Filter sorting base on OSCUtilities.CompareAddresses method, that mean what you can use masks like:
* _*_ - Show all packets.
* _/example/*_ - Show all packets what started on _"/example/"_.
* _/example/*/int_ - Show all packets what started on _"/example/"_ and complete on _"/int"_, like: _"/example/1/int"_, _"/example/2/int"_, _"/example/hello/int"_.

## Right Panel
The right panel displays information about the selected packet.
### Options
* **Open in debug** - open selected message in [OSC Debug](/Iam1337/extOSC/wiki/OSC-Debug).
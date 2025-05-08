Changelog

[05/08/2025] Version 1.6.1(5.3, 5.4, 5.5)
* UDP broadcast transmission is now available
* Fixed an issue where TCPClient could not reconnect in Mac environments
* Enhanced tests resulting in improved stability

[04/08/2025] Version 1.6.0(5.3, 5.4, 5.5)
+ Linux Environment Support
+ JSON Serialization Improvements
+ Unreal Engine 5.5 Compatibility

[10/29/2020] Version 1.5.1: (4.25)
+ Fixed the situation where the size of 1024x1024byte or more cannot be received when TCP / IP communication is performed with the Data division rule set to "Header + Body".
+ Dropped support for version 4.22, 4.23, 4.24

[01/22/2020] Version 1.5.0: (4.22, 4.23, 4.24)
+ Added function so that property name can be changed when serializing UObject with Json
+ Added option to save class name when serializing Object to Json
+ Dropped support for version 4.21

[10/13/2019] Version 1.4.0: (4.21, 4.22, 4.23)
+ Implemented the function to acquire the IP Address of the sender (TCP/IP Server, UDP Receiver)
+ Dropped support for version 4.20

[10/01/2019] Version 1.3.1: (4.23)
+ Fixed a crash that occurred at startup

[09/09/2019] Version 1.3.0: (4.23)
+ Compatible with version 4.23

[07/31/2019] Version 1.3.0: (4.20, 4.21, 4.22)
+ Compatible with android, ios and mac
+ Bug fix that UDPReceiver may freeze at the end

[06/23/2019] Version 1.2.1: (4.20, 4.21, 4.22)
+ Fixed a bug that crashes when UDPReceiver fails to initialize

[06/10/2019] Version 1.2.0: (4.20, 4.21, 4.22)
+ Fixed a bug that can not receive UDP using PacketRuleNodivision
+ Added support for automatic connection after disconnection in tcp client 

[05/08/2019] Version 1.1.1:(4.20, 4.21, 4.22)
+ Fixed the phenomenon that dust adheres to the end of the string when 0x00 is not at the end of the buffer when converting to string

[04/27/2019] Version 1.10: (4.20, 4.21, 4.22)
+ Implemented the function to send only to the specified connection destination
+ Dropped support for version 4.19

[04/09/2019] Version 1.00: (4.19, 4.20, 4.21, 4.22)
+ Implemented support for version 4.22

[02/10/2019] Version 1.00:(4.19, 4.20, 4.21)
+ Initial release
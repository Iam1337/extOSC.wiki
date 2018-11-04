This example shows how simple it is to send or receive a message via extOSC using a code.

**Send OSCMessage:**<br>
```c#
// Creating a transmitter.
var transmitter = gameObject.AddComponent<OSCTransmitter>();

// Set remote host address.
transmitter.RemoteHost = "127.0.0.1";    

// Set remote port;
transmitter.RemotePort = 7001;         
```

**Send OSCMessage:**<br>
```c#
// Create OSCMessage with required address.
var message = new OSCMessage(Address);

// Populate values.
message.AddValue(OSCValue.String("Hello, world!"));
message.AddValue(OSCValue.Float(1337f));

// Send message.
Transmitter.Send(message);    
```
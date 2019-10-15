You can easily change the packet splitting rule.

![gallery 3](https://user-images.githubusercontent.com/8191970/52522485-4fc6fb80-2cc9-11e9-866d-a92c09657be8.png)

```cpp
// FixedSize
deliverer->Start(UProtocolFactory::CreateProtocolUdpSocketReceiver(9099),
                 UPacketRuleFactory::CreatePacketRuleFixedLength(1024));

// Header(BodySize) + Body
deliverer->Start(UProtocolFactory::CreateProtocolUdpSocketReceiver(9099),
                 UPacketRuleFactory::CreatePacketRuleSizeBody(4, ECNBufferEndian::Big));

// Split by terminal symbol
deliverer->Start(UProtocolFactory::CreateProtocolUdpSocketReceiver(9099),
                 UPacketRuleFactory::CreatePacketRuleTerminate({ 0x00 }));

// Nodivision
deliverer->Start(UProtocolFactory::CreateProtocolUdpSocketReceiver(9099),
                 UPacketRuleFactory::CreatePacketRuleNodivision());
```

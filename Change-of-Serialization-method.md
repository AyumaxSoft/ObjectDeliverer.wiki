Using DeliveryBox enables sending and receiving of non-binary data (character strings and objects).

![gallery 4](https://user-images.githubusercontent.com/8191970/52522486-52295580-2cc9-11e9-9218-d633e68b922f.png)

```cpp
// UTF-8 string
auto deliverybox = UDeliveryBoxFactory::CreateUtf8StringDeliveryBox();
deliverybox->Received.AddDynamic(this, &UMyClass::OnReceiveString);
deliverer->Start(UProtocolFactory::CreateProtocolTcpIpServer(9099),
                 UPacketRuleFactory::CreatePacketRuleSizeBody(),
                 deliverybox);

deliverybox->Send(TEXT("ABCDEFG"));

void UMyClass::OnReceiveString(FString ReceivedString)
{
    // received data string
}
```

```cpp
// Object(Json)
auto deliverybox = UDeliveryBoxFactory::CreateObjectDeliveryBoxUsingJson(SampleObject::StaticClass());
deliverybox->Received.AddDynamic(this, &UMyClass::OnReceiveObject);
deliverer->Start(UProtocolFactory::CreateProtocolTcpIpServer(9099),
                 UPacketRuleFactory::CreatePacketRuleSizeBody(),
                 deliverybox);

auto obj = NewObject<SampleObject>();
deliverybox->Send(obj);

void UMyClass::OnReceiveObject(UObject* ReceivedObject)
{
    // received data object
    USampleObject* obj = Cast<USampleObject>(ReceivedObject);
}
```

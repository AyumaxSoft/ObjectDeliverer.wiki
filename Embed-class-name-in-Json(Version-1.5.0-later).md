In Version 1.5.0 or later, the Json serialization format of UObject can be selected from the following two types.

* Do not include the class name (conventional format)

```json
{
    "Prop": 1
}
```

* Include class name

```json
{
    "Type": "SampleClassName",
    "Body":
    {
        "Prop": 1
    }
}
```

By including the class name in json, multiple types can be serialized and deserialized in one DeliveryBox.
Even if you have an object as a property of the type of the base class, the information will not be lost.

But the class name is saved for each object, so the number of characters (data size) of json increases.
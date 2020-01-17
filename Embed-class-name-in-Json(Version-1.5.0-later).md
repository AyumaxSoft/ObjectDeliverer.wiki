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

# Do not include the class name (conventional format)

![boxStatic](https://user-images.githubusercontent.com/8191970/72620108-0162b800-3982-11ea-9a6d-8d23c783903f.png)

Create a Delivery Box using `Create Object Delivery Box Using Json`.



# Include class name

![boxDynamic](https://user-images.githubusercontent.com/8191970/72620107-0162b800-3982-11ea-8d80-10f8d6aadbda.png)

# Custom format (switch for each class)

![boxCustom](https://user-images.githubusercontent.com/8191970/72620109-0162b800-3982-11ea-9207-460328dd480f.png)
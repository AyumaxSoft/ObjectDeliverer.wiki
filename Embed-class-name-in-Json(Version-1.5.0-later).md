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

# Select serialization method

I will explain in the case of serialization of the blueprint below

![ODConvertPropertyName3](https://user-images.githubusercontent.com/8191970/72807406-ad661500-3c9a-11ea-8270-25bedc70b1f1.png)

+ The class name of this blueprint is `CustomObject1`
+ Has a property named Prop2 for `Integer`
+ Has a property named ObjProp of type `CustomPropObjA`
+ ObjProp contains an instance of `CustomPropObjB`
+ `CustomPropObjB` inherits from` CustomPropObjA`
+ Has a property named ObjProp2 of type `CustomPropObjC`

![ObjA](https://user-images.githubusercontent.com/8191970/72807838-94aa2f00-3c9b-11ea-9cf6-09bd326662a4.png)
![ObjB](https://user-images.githubusercontent.com/8191970/72807839-94aa2f00-3c9b-11ea-8d78-608dac468e23.png)
![ObjC](https://user-images.githubusercontent.com/8191970/72807840-9542c580-3c9b-11ea-95f7-fb8eccf842bb.png)



## Do not include the class name (conventional format)

Create a Delivery Box using `Create Object Delivery Box Using Json`.

![boxStatic](https://user-images.githubusercontent.com/8191970/72620108-0162b800-3982-11ea-9a6d-8d23c783903f.png)

Serialized to the following json text

```json
{
    "Prop2": 1,
    "ObjProp":
    {
        "ValueB": 2,
        "ValueA": 3
    },
    "ObjProp2":
    {
        "ValueC": "abc"
    }
}
```

+ Class names are not saved
+ When deserializing, it is necessary to specify the target class (CustomObject1)
+ ObjProp is restored as `CustomPropObjA` type, so ValueB implemented in` CustomPropObjB` is not restored

## Include class name

Create a Delivery Box using `Create Dynamic Object Delivery Box Using Json`.

![boxDynamic](https://user-images.githubusercontent.com/8191970/72620107-0162b800-3982-11ea-8d80-10f8d6aadbda.png)


Serialized to the following json text

```json
{
    "Type": "CustomObject1_C_0",
    "Body":
    {
        "Prop2": 1,
        "ObjProp":
        {
            "Type": "CustomPropObjB_C_0",
            "Body":
            {
                "ValueB": 2,
                "ValueA": 3
            }
        },
        "ObjProp2":
        {
            "Type": "CustomPropObjC_C_0",
            "Body":
            {
                "ValueC": "abc"
            }
        }
    }
}
```
+ Class names are saved
+ No need to specify target class (CustomObject1) when deserializing
+ ObjProp is restored as "CustomPropObjB" type, so ValueB implemented in "CustomPropObjB" is also restored

## Custom format (switch for each class)

![boxCustom](https://user-images.githubusercontent.com/8191970/72620109-0162b800-3982-11ea-9207-460328dd480f.png)
You can change the property name when UObject is serialized to Json by the following procedure.

The following is an example of serializing UObject (CustomObject1) in the image.

![ODConvertPropertyName3](https://user-images.githubusercontent.com/8191970/72532018-fcd0cd80-38b5-11ea-9d82-c7829a6eeda5.png)

Usually, the property name of UObject (Prop2, ObjProp, ObjProp2) becomes the property name of Json as it is as follows.

```json
{
    "Prop2": 1,
    "ObjProp":
    {
        "ValueB": 0,
        "ValueA": 0
    },
    "ObjProp2":
    {
        "ValueC": "abc"
    }
}
```

To change the property name of Json, implement the `IODConvertPropertyName` interface on the UObject (CustomObject1) to be serialized.

![ODConvertPropertyName](https://user-images.githubusercontent.com/8191970/72532020-fcd0cd80-38b5-11ea-8476-e37a89362ffd.png)


Implement the ConvertUPropertyName method as follows:
You can assign any Json property name to the UObject property name.

If you return an empty string, the property name of UObject will be used as is.

![ODConvertPropertyName2](https://user-images.githubusercontent.com/8191970/72532017-fc383700-38b5-11ea-9dc0-b73581393e35.png)

When the above example is applied, the following Json is output.

```json
{
    "IntProperty": 1,
    "ObjectPropertyA":
    {
        "ValueB": 0,
        "ValueA": 0
    },
    "ObjectPropertyB":
    {
        "ValueC": "abc"
    }
}
```
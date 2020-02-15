# IncludeOD
Sample to include and use ObjectDeliverer's C ++ file

https://github.com/ayumax/IncludeOD

## Settings for using plugins
Describe the setting to use the plugin in the uplugin file (It will be automatically described if you turn on the check to use in Editor)

+ IncludeOD.uproject
```json
{
	"FileVersion": 3,
	"EngineAssociation": "4.24",
	"Category": "",
	"Description": "",
	"Modules": [
		{
			"Name": "IncludeOD",
			"Type": "Runtime",
			"LoadingPhase": "Default",
			"AdditionalDependencies": [
				"CoreUObject"
			]
		}
	],
	"Plugins": [
		{
			"Name": "ObjectDeliverer",
			"Enabled": true,
			"MarketplaceURL": "com.epicgames.launcher://ue/marketplace/content/c2612cff517c48bca7dd080299d97ca8"
		}
	]
}
```


## Settings for using Module
Add settings to use ObjectDeliverer module to Build.cs file
(In the example below, Json and JsonUtilities are also added)

+ IncludeOD.Build.cs
```cs
public class IncludeOD : ModuleRules
{
	public IncludeOD(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
		PublicDependencyModuleNames.AddRange(new string[]
		{
			"Core", 
			"CoreUObject", 
			"Engine",
			"InputCore",
			"Json",
			"JsonUtilities",
			"ObjectDeliverer"
		});

		PrivateDependencyModuleNames.AddRange(new string[] {  });
	}
}
```

## Refer to and use ObjectDeliverer code in your C ++ code
To use the ObjectDeliverer C ++ class by including it, include the relative path from the public directory of "ObjectDeliverer Plugin".

+ StringObjectConverer.cpp

```cpp
#include "StringObjectConverer.h"

// Include the relative path from Public Directory of "ObjectDeliverer Plugin"
#include "../Private/Utils/JsonSerializer/ODJsonDeserializer.h"
#include "../Private/Utils/JsonSerializer/ODJsonSerializer.h"

UObject* UStringObjectConverer::String2UObject(FString string, UClass* classType)
{
	TSharedRef<TJsonReader<TCHAR>> JsonReader = TJsonReaderFactory<TCHAR>::Create(string);
	TSharedPtr<FJsonObject> JsonObject = MakeShareable(new FJsonObject());

	if (!FJsonSerializer::Deserialize(JsonReader, JsonObject) && JsonObject.IsValid()) return nullptr;

	UODJsonDeserializer* Deserializer = NewObject<UODJsonDeserializer>();
	UObject* createdObj = Deserializer->JsonObjectToUObject(JsonObject, classType);

	return createdObj;
}

FString UStringObjectConverer::UObject2String(UObject* packet)
{
	UODJsonSerializer* Serializer = NewObject<UODJsonSerializer>();
	auto jsonObject = Serializer->CreateJsonObject(packet);

	FString OutputString;
	TSharedRef<TJsonWriter<>> Writer = TJsonWriterFactory<>::Create(&OutputString);
	FJsonSerializer::Serialize(jsonObject.ToSharedRef(), Writer);

	return OutputString;
}
```


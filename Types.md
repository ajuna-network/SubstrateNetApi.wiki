# Types

Types in the substrate net API are grouped into base types, enum types, and struct types, currently, no other type category exists.

All types inherit in the end from [IType](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/IType.cs) interface. For information on how to add types for an extension, please look in the extension [readme](https://github.com/JetonNetwork/SubstrateNetApiExt).

## Custom Type

Adding a custom type consist of two steps.

* 1. Step
Add the custom type as class inheriting from [IType](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/IType.cs), or using one of the following abstract classes:

- [BaseType](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/BaseType.cs)
  BaseType is for basic implementation of a type that represents one value, like a [Hash](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/Base/Hash.cs) or a [U8](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/Base/U8.cs).
- [StructType](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/StructType.cs)
  StructType is for complex types composed of other Types, for example [AccountInfo](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/Struct/AccountInfo.cs)
- [EnumType](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/EnumType.cs)
  EnumType is for enums like [DispatchClass](https://github.com/dotmog/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/Enum/DispatchClass.cs).

* 2. Step
Register your class as a GenericTypeConverter<yourclassname> to the client.

```csharp
var WEBSOCKETURL = "wss://xyz.node.com"; // or local node ws://127.0.0.1:9944
using var client = new SubstrateClient(new Uri(WEBSOCKETURL));
client.RegisterTypeConverter(new GenericTypeConverter<MogwaiStruct>()); // custom types
client.RegisterTypeConverter(new GenericTypeConverter<MogwaiBios>());  // custom types
await client.ConnectAsync(cancellationToken);
```

## Base Types

Base types inherit [BaseType](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/BaseType.cs) and have a C# primitive or class as generic type added.

```csharp
    public class U32 : BaseType<uint>
```

## Enum Types

Adding simple enum types is simply done by inheriting from EnumType<T>, and is handled by adding the specific enum type.

```csharp
    public enum GameEventType
    {
        Default,
        Hatch
    }
```

If the enum has variants that involve parameters, you can choose to implement it as a structure or inheriting the ExtEnumType.

In the tests there is an application for both, check [here](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApiTest/TypeConverters/TypeEncodingTest.cs).

## Struct Types

Struct types inherit the StructType class and are considered as a full implementation of each field.

```csharp
    public class DispatchInfo : StructType
```
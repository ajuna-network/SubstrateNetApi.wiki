# Types

Types in the substrate net api are grouped into base types, enum types and struct types, currently no other type category exists.

All types inherit in the end from [IType](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/IType.cs) interface. For informations how to add types for an extension, please look in the extension [readme](https://github.com/JetonNetwork/SubstrateNetApiExt).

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
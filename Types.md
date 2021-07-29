# Types

Types in the substrate net api are grouped into base types, enum types and struct types, currently no other type category exists.

All types inherit in the end from [IType](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/IType.cs) interface.

## Base Types

Base types inherit [BaseType](https://github.com/JetonNetwork/SubstrateNetApi/blob/origin/SubstrateNetApi/Model/Types/BaseType.cs) and have a C# primitive or class as generic type added.

```csharp
    public class U32 : BaseType<uint>
```
# C# tidbits
## using Google.Protobuf.WellKnownTypes
- parsing a variable into googles protobuf Value object
```csharp
Value value = Value.ForString(fieldObject.GetProperty("value").GetString())
```
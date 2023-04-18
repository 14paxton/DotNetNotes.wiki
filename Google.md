# [Google.Protobuf.WellKnownTypes](https://protobuf.dev/reference/protobuf/google.protobuf/#value)
## [API Docs](https://protobuf.dev/reference/csharp/api-docs/)
## [GIT Protocol Buffers](https://github.com/protocolbuffers/protobuf/blob/main/README.md)
## [Protobuf Reference](https://cloud.google.com/dotnet/docs/reference/help/protobuf)
## [Namespace Google.Protobuf.WellKnownTypes (3.15.8)](https://cloud.google.com/dotnet/docs/reference/Google.Protobuf/latest/Google.Protobuf.WellKnownTypes)
- parsing a variable into googles protobuf Value object
```csharp
string key   = fieldObject.GetProperty("name").GetString()?.Trim().ToLower().Replace(oldValue: " ", newValue: "-");
                            Value  value = Value.ForString(fieldObject.GetProperty("value").GetString());

                            if(!string.IsNullOrEmpty(key)) {
                                response.SessionInfo.Parameters.Add(key: key, value: value);
                            }
```

- deserialize into object
```csharp
// this works
var testMessage = <some method to create TestMessage object using the generated TestMessage class>
var tmBytes = testMessage.ToByteArray();
var deserializedTestMessage = TestMessage.Parser.ParseFrom(tmBytes);

 // this works - json below
 JsonFormatter jsf = new JsonFormatter(new JsonFormatter.Settings(true));
 string jsonString = jsf.Format(testMessage);
 ```
```csharp
     WebhookRequest deserializedTestMessageFromJson = JsonParser.Default.Parse <WebhookRequest>(json.ToString());
```
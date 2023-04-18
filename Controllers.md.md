# Core
## [create controllers](https://learn.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-7.0)

### [controller return actions](https://learn.microsoft.com/en-us/aspnet/core/web-api/action-return-types?view=aspnetcore-7.0)

# ASP
## [WebAPI](https://learn.microsoft.com/en-us/aspnet/web-api/)

# Serialize/Deserialize
```csharp
ValueTask<WebhookRequest> t  = JsonSerializer.DeserializeAsync<WebhookRequest>(httpRequest.Body);
WebhookRequest uu = t.Result;
```

```csharp
 TextReader      reader   = new StreamReader(httpRequest.Body);
 string          text     = await reader.ReadToEndAsync();
JsonElement     json     = JsonSerializer.Deserialize <JsonElement>(text);
JsonElement json2 = JsonConvert.DeserializeObject<JsonElement>(text, new JsonSerializerSettings());
string json3 = JsonConvert.SerializeObject(json, typeof(String), new JsonSerializerSettings());
```

```csharp
WebhookRequest webhookRequest = new WebhookRequest(json.Deserialize <WebhookRequest>());
```
```csharp
webhookRequest = (WebhookRequest) JsonConvert.DeserializeObject <object>(JsonConvert.DeserializeObject(text, typeof(object)).ToString(), new JsonSerializerSettings());
```
```csharp
WebhookRequest webhookRequest1 = JsonConvert.DeserializeObject <WebhookRequest>(text);
JsonConvert.PopulateObject( JsonConvert.ToString(json),  webhookRequest);
```
```csharp
string         h   =                JsonConvert.ToString(text);

```
```csharp
WebhookRequest pp  = JsonSerializer.Deserialize <WebhookRequest>(text);

```
```csharp
WebhookRequest            pp2 = json.Deserialize <WebhookRequest>();

```
```csharp
 object            pp3 = JsonSerializer.Deserialize(text, typeof(WebhookRequest));

```
```csharp
  object            pp4 = json.Deserialize( typeof(WebhookRequest));

```
```csharp
 object         w   = JsonConvert.DeserializeObject(value: text, type: typeof(WebhookRequest));

```
```csharp
 object         i   = json.Deserialize( typeof(WebhookRequest));

```
```csharp
object         kk  = json.Deserialize(typeof(WebhookRequest));
```
```csharp
WebhookRequest webhookRequest = new WebhookRequest
JsonConvert.PopulateObject(value: text, target: webhookRequest);
```
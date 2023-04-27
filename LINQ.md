# Quick Snips

## use in foreach

```csharp
foreach (DetectIntentResponse jsonPayload in
				         from row in rawData
				         select JsonConvert.DeserializeObject<JsonElement>(row.JsonPayload, enumConverter)
				         into json2
				         let parserSettings = JsonParser.Settings.Default.WithIgnoreUnknownFields(true)
				         let jParser = new JsonParser(parserSettings)
				         select jParser.Parse<DetectIntentResponse>(json2.GetString()))
				{ 
                                   [code]
                                
                                  }
```
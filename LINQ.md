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

## modify list

```csharp
loggingServiceV2Client.ListLogEntriesAsync(resourceNames: query.ResourceNames, filter: query.Filter, orderBy: query.OrderBy)
                        .ToListAsync()
                        .Result
                        .AsParallel()
                        .Select(selector: RawData.CreateInstance)
                        .ToList()
                        .GetRange(index: 1, count: 10);
```

```csharp
 List<RawData> c = loggingServiceV2Client.ListLogEntries(resourceNames: query.ResourceNames, filter: query.Filter, orderBy: query.OrderBy)
                        .AsParallel()
                        .Select(selector: RawData.CreateInstance)
                        .ToList();
```

```csharp
var c = loggingServiceV2Client
                    .ListLogEntries(resourceNames: query.ResourceNames, filter: query.Filter, orderBy: query.OrderBy)
                    .AsParallel()
                    .Select(selector: entry => RawData.CreateInstance(timestamp: entry.ReceiveTimestamp, severity: entry.Severity, type: entry?.Resource?.Type, logName: entry.LogName, textPayload: entry?.TextPayload, protoPayload: entry?.ProtoPayload, jsonPayload: entry?.JsonPayload))
                    .ToList();
```




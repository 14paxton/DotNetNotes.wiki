# Client Libraries

# [API ExplorerV3](https://developers.google.com/apis-explorer/#p/dialogflow/v3/)

## [.Net client Library](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Dialogflow.Cx.V3/latest)

***

## [REST API Client Library](https://developers.google.com/api-client-library/dotnet/apis)

### DialogFlowCXV3

#### WebhookRequest

- instantiate with api library

```csharp
GoogleCloudDialogflowCxV3WebhookResponse response = new GoogleCloudDialogflowCxV3WebhookResponse
                {
                    FulfillmentResponse = new GoogleCloudDialogflowCxV3WebhookResponseFulfillmentResponse
                        {
                            Messages = new List <GoogleCloudDialogflowCxV3ResponseMessage>()
                        },
                    SessionInfo = new GoogleCloudDialogflowCxV3SessionInfo
                        {
                            Parameters = new Dictionary <string, object>()
                        }
                };
```

- instantiate with c# client library

```csharp
WebhookResponse response = new WebhookResponse
        {
            FulfillmentResponse = new WebhookResponse.Types.FulfillmentResponse()
        };
```

##### JSON Example

```json
{
  "detectIntentResponseId": "ffd03c89-b8c3-4d43-99ac-a31f5cc3e761",
  "pageInfo": {
    "currentPage": "projects/vcu-virtual-assistant-bot/locations/global/agents/8ec51540-2933-43d6-aad5-355545059bfe/flows/00000000-0000-0000-0000-000000000000/pages/START_PAGE",
    "displayName": "Start Page"
  },
  "sessionInfo": {
    "session": "projects/vcu-virtual-assistant-bot/locations/global/agents/8ec51540-2933-43d6-aad5-355545059bfe/sessions/ffd700-fa3-4dc-d35-231249af3",
    "parameters": { "name": "rusty" }
  },
  "fulfillmentInfo": { "tag": "comm100-customfields" },
  "triggerEvent": "initiate-bot-event",
  "languageCode": "en"
}
```

###### JSON With types for Protobuf

```json
{
  "detectIntentResponseId": "e8379fe3-5090-44be-8df4-a064b5ebb3dc",
  "intentInfo": {
    "lastMatchedIntent": "projects/vcu-virtual-assistant-bot/locations/global/agents/8ec51540-2933-43d6-aad5-355545059bfe/intents/00000000-0000-0000-0000-000000000000",
    "displayName": "Default Welcome Intent",
    "confidence": 1.0
  },
  "pageInfo": {
    "currentPage": "projects/vcu-virtual-assistant-bot/locations/global/agents/8ec51540-2933-43d6-aad5-355545059bfe/flows/00000000-0000-0000-0000-000000000000/pages/START_PAGE",
    "displayName": "Start Page"
  },
  "sessionInfo": {
    "session": "projects/vcu-virtual-assistant-bot/locations/global/agents/8ec51540-2933-43d6-aad5-355545059bfe/sessions/40e94b-779-70d-a9f-3e08ab3fe",
    "parameters": {
      "@type": "type.googleapis.com/google.protobuf.Struct",
      "name": {
        "@type": "type.googleapis.com/google.protobuf.Value",
        "StringValue": "rusty"
      }
    }
  },
  "fulfillmentInfo": { "tag": "comm100-customfields" },
  "messages": [
    {
      "text": {
        "text": ["Greetings! How can I assist?"],
        "redactedText": ["Greetings! How can I assist?"]
      },
      "responseType": "HANDLER_PROMPT",
      "source": "VIRTUAL_AGENT"
    }
  ],
  "text": "hello",
  "languageCode": "en"
}

```

***

#### WebhookResponse

##### JSON Example

```json
{
   "fulfillmentResponse": {
       "mergeBehavior": null,
       "messages": [],
       "ETag": null
   },
   "pageInfo": null,
   "payload": null,
   "sessionInfo": {
       "parameters": {
           "security-code": "69420"
       },
       "session": null,
       "ETag": null
   },
   "targetFlow": null,
   "targetPage": null,
   "ETag": null
}
```

***

# [Google.Protobuf.WellKnownTypes](https://protobuf.dev/reference/protobuf/google.protobuf/#value)

___

## - [API Docs](https://protobuf.dev/reference/csharp/api-docs/)

## - [GIT Protocol Buffers](https://github.com/protocolbuffers/protobuf/blob/main/README.md)

## - [Protobuf Reference](https://cloud.google.com/dotnet/docs/reference/help/protobuf)

## - [Namespace Google.Protobuf.WellKnownTypes (3.15.8)](https://cloud.google.com/dotnet/docs/reference/Google.Protobuf/latest/Google.Protobuf.WellKnownTypes)

- parsing a variable into googles protobuf Value object

     ```csharp
        string key = fieldObject
                          .GetProperty("name")
                          .GetString()?.Trim().ToLower()
                          .Replace(oldValue: " ", newValue: "-");

         Value  value = Value.ForString(fieldObject.GetProperty("value").GetString());

        if(!string.IsNullOrEmpty(key)) {
          response.SessionInfo.Parameters.Add(key: key, value: value);
        }
     ```

- deserialize into object

  - [JsonFormatter](https://cloud.google.com/dotnet/docs/reference/Google.Protobuf/latest/Google.Protobuf.JsonFormatter)
  
    ```csharp
       using Google.Protobuf.JsonFormatter;

      JsonFormatter formatter = new JsonFormatter(new JsonFormatter.Settings(true));
       string jsonString = formatter.Format(testMessage);
    ```

  - [JsonParser](https://cloud.google.com/dotnet/docs/reference/Google.Protobuf/latest/Google.Protobuf.JsonParser)

    ```csharp
        using Google.Protobuf.JsonParser;

            JsonParser.Settings parserSettings = JsonParser.Settings.Default.WithIgnoreUnknownFields(true);
            JsonParser jParser = new JsonParser(parserSettings);
            WebhookRequest webhookRequest = jParser.Parse<WebhookRequest>(text);
    ```

# Agents.Integrations

## Overview

### Available Operations

* [Create](#create) - Create an agent integration
* [List](#list) - List agent integrations
* [Update](#update) - Update an agent integration
* [Delete](#delete) - Delete an agent integration
* [CallPlatformAPI](#callplatformapi) - Call the platform's API through an agent integration
* [SubscribeToThread](#subscribetothread) - Make the agent follow a thread

## Create

Create a link between an agent (by identifier) and an integration (by integration **identifier**, not the internal _id).

### Example Usage

<!-- UsageSnippet language="go" operationID="AgentIntegrationsController_addAgentIntegration" method="post" path="/v1/agents/{identifier}/integrations" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"github.com/novuhq/novu-go/v3/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.Create(ctx, "<value>", "<value>", components.AddAgentIntegrationRequestDto{}, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.AgentIntegrationResponseDto != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `identifier`                                                                                         | `string`                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `novuAnalyticsSource`                                                                                | `string`                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `addAgentIntegrationRequestDto`                                                                      | [components.AddAgentIntegrationRequestDto](../../models/components/addagentintegrationrequestdto.md) | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `idempotencyKey`                                                                                     | `*string`                                                                                            | :heavy_minus_sign:                                                                                   | A header for idempotency purposes                                                                    |
| `opts`                                                                                               | [][operations.Option](../../models/operations/option.md)                                             | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*operations.AgentIntegrationsControllerAddAgentIntegrationResponse](../../models/operations/agentintegrationscontrolleraddagentintegrationresponse.md), error**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| apierrors.ErrorDto                | 414                               | application/json                  |
| apierrors.ErrorDto                | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| apierrors.ValidationErrorDto      | 422                               | application/json                  |
| apierrors.ErrorDto                | 500                               | application/json                  |
| apierrors.APIError                | 4XX, 5XX                          | \*/\*                             |

## List

Retrieve integration links for an agent identified by its external identifier. Supports cursor pagination via **after**, **before**, **limit**, **orderBy**, and **orderDirection**.

### Example Usage

<!-- UsageSnippet language="go" operationID="AgentIntegrationsController_listAgentIntegrations" method="get" path="/v1/agents/{identifier}/integrations" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"github.com/novuhq/novu-go/v3/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.List(ctx, operations.AgentIntegrationsControllerListAgentIntegrationsRequest{
        Identifier: "<value>",
        Limit: v3.Pointer[float64](10.0),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ListAgentIntegrationsResponseDto != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                                                    | :heavy_check_mark:                                                                                                                                       | The context to use for the request.                                                                                                                      |
| `request`                                                                                                                                                | [operations.AgentIntegrationsControllerListAgentIntegrationsRequest](../../models/operations/agentintegrationscontrollerlistagentintegrationsrequest.md) | :heavy_check_mark:                                                                                                                                       | The request object to use for the request.                                                                                                               |
| `opts`                                                                                                                                                   | [][operations.Option](../../models/operations/option.md)                                                                                                 | :heavy_minus_sign:                                                                                                                                       | The options for this request.                                                                                                                            |

### Response

**[*operations.AgentIntegrationsControllerListAgentIntegrationsResponse](../../models/operations/agentintegrationscontrollerlistagentintegrationsresponse.md), error**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| apierrors.ErrorDto                | 414                               | application/json                  |
| apierrors.ErrorDto                | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| apierrors.ValidationErrorDto      | 422                               | application/json                  |
| apierrors.ErrorDto                | 500                               | application/json                  |
| apierrors.APIError                | 4XX, 5XX                          | \*/\*                             |

## Update

Update which integration a link points to (by integration **identifier**, not the internal _id), and which platform events Novu forwards to the agent bridge as `onPlatformEvent`.

### Example Usage

<!-- UsageSnippet language="go" operationID="AgentIntegrationsController_updateAgentIntegration" method="patch" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"github.com/novuhq/novu-go/v3/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.Update(ctx, "<value>", "<id>", components.UpdateAgentIntegrationRequestDto{
        PlatformEvents: &components.AgentIntegrationPlatformEventsDto{
            Forward: []string{
                "link_shared",
            },
        },
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.AgentIntegrationResponseDto != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                  | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                      | :heavy_check_mark:                                                                                         | The context to use for the request.                                                                        |
| `identifier`                                                                                               | `string`                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `agentIntegrationID`                                                                                       | `string`                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `updateAgentIntegrationRequestDto`                                                                         | [components.UpdateAgentIntegrationRequestDto](../../models/components/updateagentintegrationrequestdto.md) | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `idempotencyKey`                                                                                           | `*string`                                                                                                  | :heavy_minus_sign:                                                                                         | A header for idempotency purposes                                                                          |
| `opts`                                                                                                     | [][operations.Option](../../models/operations/option.md)                                                   | :heavy_minus_sign:                                                                                         | The options for this request.                                                                              |

### Response

**[*operations.AgentIntegrationsControllerUpdateAgentIntegrationResponse](../../models/operations/agentintegrationscontrollerupdateagentintegrationresponse.md), error**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| apierrors.ErrorDto                | 414                               | application/json                  |
| apierrors.ErrorDto                | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| apierrors.ValidationErrorDto      | 422                               | application/json                  |
| apierrors.ErrorDto                | 500                               | application/json                  |
| apierrors.APIError                | 4XX, 5XX                          | \*/\*                             |

## Delete

Delete a specific agent-integration link by its document id.

### Example Usage

<!-- UsageSnippet language="go" operationID="AgentIntegrationsController_removeAgentIntegration" method="delete" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.Delete(ctx, "<value>", "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `ctx`                                                    | [context.Context](https://pkg.go.dev/context#Context)    | :heavy_check_mark:                                       | The context to use for the request.                      |
| `identifier`                                             | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `agentIntegrationID`                                     | `string`                                                 | :heavy_check_mark:                                       | N/A                                                      |
| `idempotencyKey`                                         | `*string`                                                | :heavy_minus_sign:                                       | A header for idempotency purposes                        |
| `opts`                                                   | [][operations.Option](../../models/operations/option.md) | :heavy_minus_sign:                                       | The options for this request.                            |

### Response

**[*operations.AgentIntegrationsControllerRemoveAgentIntegrationResponse](../../models/operations/agentintegrationscontrollerremoveagentintegrationresponse.md), error**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| apierrors.ErrorDto                | 414                               | application/json                  |
| apierrors.ErrorDto                | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| apierrors.ValidationErrorDto      | 422                               | application/json                  |
| apierrors.ErrorDto                | 500                               | application/json                  |
| apierrors.APIError                | 4XX, 5XX                          | \*/\*                             |

## CallPlatformAPI

Calls the chat platform's own API (e.g. Slack `chat.unfurl`) with the credentials Novu holds for the integration. The platform's status and body come back unchanged. Available for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="go" operationID="PlatformApiController_callPlatformApi" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/platform-api" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"github.com/novuhq/novu-go/v3/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.CallPlatformAPI(ctx, "<value>", "<value>", components.PlatformAPIProxyRequestDto{
        Method: components.MethodPost,
        Path: "/chat.unfurl",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.PlatformAPIProxyResponseDto != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `identifier`                                                                                   | `string`                                                                                       | :heavy_check_mark:                                                                             | Agent identifier.                                                                              |
| `integrationIdentifier`                                                                        | `string`                                                                                       | :heavy_check_mark:                                                                             | Integration identifier.                                                                        |
| `platformAPIProxyRequestDto`                                                                   | [components.PlatformAPIProxyRequestDto](../../models/components/platformapiproxyrequestdto.md) | :heavy_check_mark:                                                                             | N/A                                                                                            |
| `idempotencyKey`                                                                               | `*string`                                                                                      | :heavy_minus_sign:                                                                             | A header for idempotency purposes                                                              |
| `opts`                                                                                         | [][operations.Option](../../models/operations/option.md)                                       | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*operations.PlatformAPIControllerCallPlatformAPIResponse](../../models/operations/platformapicontrollercallplatformapiresponse.md), error**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| apierrors.ErrorDto                     | 414                                    | application/json                       |
| apierrors.ErrorDto                     | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| apierrors.ValidationErrorDto           | 422                                    | application/json                       |
| apierrors.ErrorDto                     | 500                                    | application/json                       |
| apierrors.APIError                     | 4XX, 5XX                               | \*/\*                                  |

## SubscribeToThread

Starts a conversation from a channel message that did not mention the agent. The message goes to `onMessage`, and so does every later message in its thread, whatever the reply policy. Subscribing to the same message again does nothing. Slack only, for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="go" operationID="ThreadSubscriptionsController_subscribeToThread" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/thread-subscriptions" -->
```go
package main

import(
	"context"
	"github.com/novuhq/novu-go/v3"
	"github.com/novuhq/novu-go/v3/models/components"
	"log"
)

func main() {
    ctx := context.Background()

    s := v3.New(
        v3.WithSecurity("YOUR_SECRET_KEY_HERE"),
    )

    res, err := s.Agents.Integrations.SubscribeToThread(ctx, "<value>", "<value>", components.SubscribeToThreadRequestDto{
        ChannelID: "C0123456789",
        MessageID: "1735290000.000100",
    }, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.SubscribeToThreadResponseDto != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                        | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                            | :heavy_check_mark:                                                                               | The context to use for the request.                                                              |
| `identifier`                                                                                     | `string`                                                                                         | :heavy_check_mark:                                                                               | Agent identifier.                                                                                |
| `integrationIdentifier`                                                                          | `string`                                                                                         | :heavy_check_mark:                                                                               | Integration identifier.                                                                          |
| `subscribeToThreadRequestDto`                                                                    | [components.SubscribeToThreadRequestDto](../../models/components/subscribetothreadrequestdto.md) | :heavy_check_mark:                                                                               | N/A                                                                                              |
| `idempotencyKey`                                                                                 | `*string`                                                                                        | :heavy_minus_sign:                                                                               | A header for idempotency purposes                                                                |
| `opts`                                                                                           | [][operations.Option](../../models/operations/option.md)                                         | :heavy_minus_sign:                                                                               | The options for this request.                                                                    |

### Response

**[*operations.ThreadSubscriptionsControllerSubscribeToThreadResponse](../../models/operations/threadsubscriptionscontrollersubscribetothreadresponse.md), error**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| apierrors.ErrorDto                     | 414                                    | application/json                       |
| apierrors.ErrorDto                     | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| apierrors.ValidationErrorDto           | 422                                    | application/json                       |
| apierrors.ErrorDto                     | 500                                    | application/json                       |
| apierrors.APIError                     | 4XX, 5XX                               | \*/\*                                  |
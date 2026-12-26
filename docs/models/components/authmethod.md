# AuthMethod

Twilio: `apiKey` authenticates with `apiKey` (API Key SID) and `secretKey` (API Key Secret) on behalf of `accountSid`. When omitted, `token` (Auth Token) is used. Amazon SES: `smtp` sends through SES SMTP with `user` and `password` (SMTP credentials) at `host`, or at the region's SES SMTP endpoint. When omitted, `apiKey` and `secretKey` (IAM access key) are used.

## Example Usage

```go
import (
	"github.com/novuhq/novu-go/v3/models/components"
)

value := components.AuthMethodAPIKey
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `AuthMethodAPIKey` | apiKey             |
| `AuthMethodSMTP`   | smtp               |
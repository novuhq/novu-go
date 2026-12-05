# ConnectionMode

Filter by connection owner. `subscriber` returns only subscriber-owned connections (only that subscriber's when `subscriberId` is set). `shared` returns only shared (workspace-level) connections. When omitted, returns all connections, or only the subscriber's own when `subscriberId` is set.

## Example Usage

```go
import (
	"github.com/novuhq/novu-go/v3/models/operations"
)

value := operations.ConnectionModeSubscriber
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `ConnectionModeSubscriber` | subscriber                 |
| `ConnectionModeShared`     | shared                     |
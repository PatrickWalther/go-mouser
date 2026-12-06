# go-mouser

[![Go Reference](https://pkg.go.dev/badge/github.com/PatrickWalther/go-mouser.svg)](https://pkg.go.dev/github.com/PatrickWalther/go-mouser)
[![Go Report Card](https://goreportcard.com/badge/github.com/PatrickWalther/go-mouser)](https://goreportcard.com/report/github.com/PatrickWalther/go-mouser)
[![Tests](https://github.com/PatrickWalther/go-mouser/actions/workflows/test.yml/badge.svg)](https://github.com/PatrickWalther/go-mouser/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Zero-dependency Go client for the [Mouser Electronics](https://www.mouser.com) API covering all 24 endpoints (Go 1.22+). Thread-safe, with built-in caching, rate limiting, and retries.

## Installation

```bash
go get github.com/PatrickWalther/go-mouser
```

## Quick Start

Obtain an API key from [Mouser API Hub](https://www.mouser.com/api-hub/) and set `MOUSER_API_KEY`.

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	"github.com/PatrickWalther/go-mouser"
)

func main() {
	client, err := mouser.NewClient(os.Getenv("MOUSER_API_KEY"))
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	ctx := context.Background()

	res, err := client.Search.KeywordSearch(ctx, mouser.SearchOptions{
		Keyword:      "STM32F4",
		Records:      10,
		SearchOption: mouser.SearchOptionInStock,
	})
	if err != nil {
		log.Fatal(err)
	}
	for _, part := range res.Parts {
		fmt.Printf("%s - %s (%s)\n", part.ManufacturerPartNumber, part.Description, part.Availability)
	}
}
```

## API Coverage

All 24 Mouser API endpoints plus pagination/lookup helpers are grouped into 4 services:

| Service | Methods |
|---|---|
| `client.Search` | `KeywordSearch`, `PartNumberSearch`, `KeywordAndManufacturerSearch`, `PartNumberAndManufacturerSearch`, `ManufacturerList`, `PartDetails`, `PartDetailsWithManufacturer`, `All`, `AllByManufacturer` |
| `client.Cart` | `Get`, `Update`, `InsertItems`, `UpdateItems`, `RemoveItem`, `InsertSchedule`, `UpdateSchedule`, `DeleteAllSchedules` |
| `client.OrderHistory` | `ByDateFilter`, `ByDateRange`, `BySalesOrderNumber`, `ByWebOrderNumber` |
| `client.Order` | `QueryOptions`, `Currencies`, `Countries`, `Create`, `CreateFromPrevious`, `Details`, `CartFromOrder` |

Client helpers: `Close()`, `RateLimitStats()`, `ClearCache()`.

## Options & Behavior

Pass options to `mouser.NewClient(apiKey, opts...)`:

- **Transport**: `WithHTTPClient(*http.Client)`, `WithBaseURL(url)`
- **Caching**: `WithCache(Cache)`, `WithCacheConfig(CacheConfig)`, `WithoutCache()` — enabled by default for search/details/manufacturers/currencies/countries (`SearchTTL` 5m, `DetailsTTL` 10m, reference lists 24h). Cart, Order, and OrderHistory endpoints are never cached.
- **Retries**: `WithRetryConfig(RetryConfig)`, `WithoutRetry()` — defaults to 3 retries with exponential backoff (500ms base, 2x) on 429/5xx/timeouts.
- **Rate Limits**: `WithRateLimiter(limiter)` — tracks Mouser's 30 req/min and 1,000 req/day limits locally and respects `Retry-After` headers.

## Errors

Use `errors.Is` for sentinel errors (`ErrRateLimitExceeded`, `ErrDailyLimitExceeded`, `ErrUnauthorized`, `ErrNotFound`) and `errors.As` for `*mouser.MouserError` or `*mouser.RateLimitError`.

## Testing

```bash
# Unit tests (no API key needed)
go test -v -short ./...

# Live integration tests
MOUSER_API_KEY=your-key go test -v ./...
```

## License

MIT — see [LICENSE](LICENSE).

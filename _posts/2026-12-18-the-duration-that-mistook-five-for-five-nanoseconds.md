---
title: "The Duration That Mistook Five for Five Nanoseconds"
date: 2026-12-18 20:00:00 +0000
author: "Marcus H."
categories: go
---

`time.Duration(5)` means five nanoseconds. It does not mean five seconds, five milliseconds, or whatever the config author had in mind. The compiler accepts the explicit conversion; it checks types, not whether your units agree. It has no psychic support package.

## A duration is a count

Go defines `time.Duration` as an `int64` count of nanoseconds. Converting an integer to `time.Duration` changes its type, not its scale. The result is still the same number, now interpreted as nanoseconds. Five goes in; five nanoseconds comes out. That is a valid duration value and an absurdly short configured timeout.

The distinction matters when a number crosses a boundary. A config value called `timeout: 5` does not say whether it means seconds, milliseconds, or nanoseconds. If code converts it directly with `time.Duration(timeout)`, Go has to interpret the count as nanoseconds. The program follows the instructions. The instructions were wearing an invisible unit.

Here is the difference in one small program:

```go
package main

import (
	"fmt"
	"time"
)

func delayFromMillis(value int) time.Duration {
	return time.Duration(value) * time.Millisecond
}

func main() {
	value := 5
	raw := time.Duration(value)
	scaled := delayFromMillis(value)

	parsed, parseErr := time.ParseDuration("5ms")
	_, missingUnitErr := time.ParseDuration("5")

	fmt.Printf("raw conversion: %s\n", raw)
	fmt.Printf("scaled: %s\n", scaled)
	fmt.Printf("parsed: %s err=%v\n", parsed, parseErr)
	fmt.Printf("missing unit rejected: %t\n", missingUnitErr != nil)
}
```

On Go 1.19.8, it prints `raw conversion: 5ns`, `scaled: 5ms`, `parsed: 5ms err=<nil>`, and `missing unit rejected: true`. The code is doing exactly what its types and operators say. The surprise lives in the assumption that an integer carries a unit by vibes alone.

## Put the unit on the number

When the input is a numeric count, multiply by the matching constant at the boundary. `time.Duration(value) * time.Millisecond` means the integer counts milliseconds. Use `time.Second` when the source counts seconds. After that conversion, pass a `time.Duration` through the rest of the program instead of making every caller guess what a plain `int` means.

That boundary might be a config loader, a command-line flag, or an API request. Give it a name that states the unit, such as `timeoutMillis`, and convert once. The conversion is the unit label; the helper is the label maker. Keep it close to the input, where the unit is still known.

This also makes tests clearer. A test can check that five configured milliseconds become `5ms`, rather than merely checking that the result is nonzero. A test that only says “not zero” can approve a timeout far shorter than intended. That is technically fast, in the same way a dropped call is a very efficient meeting.

## Let text carry its unit

For environment variables or command-line options, a duration string can include its own unit. `time.ParseDuration` accepts values such as `300ms`, `-1.5h`, and `2h45m`. It returns an error for a value with no unit, so bad input is caught at the boundary instead of becoming a tiny, mysterious delay later.

Parse once, handle the error, and keep the result as a `time.Duration`. If an existing numeric setting cannot change, document whether it counts seconds or milliseconds and convert it in one place. Avoid passing unlabeled integers into functions that schedule timers. The parser is the bouncer: no unit, no entry.

1. Decide the input unit before converting it.
2. Multiply by the matching `time` constant, or parse a unit-bearing string.
3. Keep a `time.Duration` inside the program and test the expected scale.

Five is a perfectly good number. It is a terrible time unit unless you tell Go what clock it is holding.

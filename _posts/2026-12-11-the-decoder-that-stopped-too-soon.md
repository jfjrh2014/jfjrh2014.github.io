---
title: "The Decoder That Stopped Too Soon"
date: 2026-12-11 20:00:00 +0000
author: "Marcus H."
categories: go
---

`json.Decoder.Decode` reads the next JSON value. It does not promise that the input contains only one. A successful decode can leave another value waiting in the reader, wearing a very convincing mustache.

## One call, one value

The standard library calls `Decode` the operation that reads the next JSON-encoded value. That is exactly what a stream needs. It is also why a handler that expects one object must check what follows it. Here are two adjacent objects, with no whitespace between them:

```go
package main

import (
	"encoding/json"
	"fmt"
	"strings"
)

type Request struct {
	Name string `json:"name"`
}

func main() {
	input := `{"name":"Ada"}{"role":"admin"}`
	decoder := json.NewDecoder(strings.NewReader(input))
	var request Request
	err := decoder.Decode(&request)
	fmt.Printf("first Decode: name=%q err=%v\n", request.Name, err)

	var next any
	err = decoder.Decode(&next)
	fmt.Printf("second Decode: %v err=%v\n", next, err)
}
```

On Go 1.19.8, the first call prints `first Decode: name="Ada" err=<nil>`. The second prints `second Decode: map[role:admin] err=<nil>`. A handler that stops after the first call sees a valid request and never checks the rest of the body. There is no hidden “consume the whole stream” switch. JSON values arrive one at a time.

That behavior is intentional and useful. It becomes a bug only when the protocol says “one document” and the handler quietly implements “one or more, but I only looked at the first.” Set the input contract before the decoder gets the body.

## Ask for an ending

For a single-document input, decode a second time into a scratch value. `io.EOF` means there was no next value. A nil error means there was another valid value, so reject it. Any other error means the tail was malformed or the reader failed, so return it rather than accepting the input:

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"strings"
)

type Request struct {
	Name string `json:"name"`
}

func decodeOne(input io.Reader, dst any) error {
	decoder := json.NewDecoder(input)
	if err := decoder.Decode(dst); err != nil {
		return err
	}

	var extra any
	if err := decoder.Decode(&extra); err != io.EOF {
		if err == nil {
			return errors.New("multiple JSON values")
		}
		return fmt.Errorf("checking JSON end: %w", err)
	}
	return nil
}

func main() {
	inputs := []struct {
		label string
		text  string
	}{
		{label: "single", text: `{"name":"Ada"}`},
		{label: "two values", text: `{"name":"Ada"}{"role":"admin"}`},
	}

	for _, input := range inputs {
		var request Request
		err := decodeOne(strings.NewReader(input.text), &request)
		fmt.Printf("%s: accepted=%t", input.label, err == nil)
		if err != nil {
			fmt.Printf(", err=%v", err)
		}
		fmt.Println()
	}
}
```

In the complete example, a single object prints `single: accepted=true`; two objects print `two values: accepted=false, err=multiple JSON values`. The second decode is the bouncer at the end of the input. It checks the guest list instead of assuming the first object brought everyone.

The sample passes a string reader to keep the input small. In an HTTP handler, pass `r.Body` directly. The important part stays the same: decode the expected value, then demand `io.EOF`. The `io` package documents `EOF` as a sentinel callers compare directly, and the decoder returns it when no next value is available.

## Let streams be streams

Not every input should have exactly one value. A JSON stream may deliberately contain several records. In that case, keep calling `Decode` and process each value until `io.EOF`; rejecting the second one would be wrong.

1. Decide whether the input is one document or a stream.
2. For one document, decode again and require `io.EOF`.
3. For a stream, keep decoding and handle each value.

A decoder reads the next value. Say what should happen after the last one, or your parser may leave the door open for an encore.

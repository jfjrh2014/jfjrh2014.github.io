---
title: "The Reader That Returned Bytes and EOF"
date: 2026-12-25 20:00:00 +0000
author: "Marcus H."
categories: go
layout: post
---

`io.Reader.Read` can hand back bytes and `io.EOF` in the same call. Those bytes still count. A loop that returns on `err` first throws away its final read, then blames the reader for being brief.

## Two answers, one call

`Read` returns `(n, err)`. `n` tells you how many bytes were copied into the buffer. `err` reports what stopped the call. Both can carry information in the same result.

The `io.Reader` contract allows `n > 0` and a non-nil error together. At end-of-file, a reader can return the last bytes with `io.EOF`, or return those bytes with a nil error and report EOF on the next call. It can also return fewer bytes than the buffer can hold without reaching EOF. A short read is not a closing speech.

That leaves one ordering rule: use `n` before reacting to `err`.

## Read the bytes before the farewell

This reader returns the word `last` and EOF together. The first consumer checks the error too soon. The second saves the bytes first. `io.ReadAll` handles the same reader too.

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

type oneShotReader struct {
	returned bool
}

func (r *oneShotReader) Read(p []byte) (int, error) {
	if len(p) == 0 {
		return 0, nil
	}
	if r.returned {
		return 0, io.EOF
	}
	r.returned = true
	return copy(p, "last"), io.EOF
}

func errorFirst(r io.Reader) string {
	var out strings.Builder
	buf := make([]byte, 8)
	for {
		n, err := r.Read(buf)
		if err != nil {
			return out.String()
		}
		if n > 0 {
			out.Write(buf[:n])
		}
	}
}

func bytesFirst(r io.Reader) string {
	var out strings.Builder
	buf := make([]byte, 8)
	for {
		n, err := r.Read(buf)
		if n > 0 {
			out.Write(buf[:n])
		}
		if err != nil {
			return out.String()
		}
	}
}

func main() {
	fmt.Printf("error first: %q\n", errorFirst(&oneShotReader{}))
	fmt.Printf("bytes first: %q\n", bytesFirst(&oneShotReader{}))

	data, err := io.ReadAll(&oneShotReader{})
	fmt.Printf("io.ReadAll: %q err=%v\n", data, err)
}
```

On Go 1.19.8, the output is `error first: ""`, `bytes first: "last"`, and `io.ReadAll: "last" err=<nil>`. That ordering decides whether the final four bytes survive.

## Let the library hold the bucket

For a whole input, `io.ReadAll` is the plain choice. It reads until EOF, returns the bytes it collected, and reports a successful EOF as `err == nil`, not `io.EOF`. That avoids writing the loop by hand when the entire result belongs in memory.

For streaming work, keep the same order: process `buf[:n]`, then inspect `err`. Handle the bytes before returning a non-EOF error. Do not treat `n < len(buf)` as a finished stream; `Read` can return fewer bytes without an error and more data can follow.

1. Process every positive `n` before handling `err`.
2. Treat `io.EOF` as the end marker, not a reason to discard bytes.
3. Use `io.ReadAll` when the whole input fits in memory; otherwise keep the loop's order explicit.

EOF can have the last word. It cannot unsay the bytes.

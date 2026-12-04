---
title: "The Header That Could Not Find Itself"
date: 2026-12-04 20:00:00 +0000
author: "Marcus H."
categories: go
---

An HTTP header can be case-insensitive on the wire and still go missing inside your Go program. The culprit is usually a map assignment that skipped the one method that knows the rules.

## A map with a dress code

Go represents `http.Header` as a map from strings to string slices. HTTP field names are case-insensitive, but ordinary Go map keys are not. `http.Header.Get` canonicalizes the name you ask for, then looks for that canonical key in the map. The documentation is clear about its assumption: stored keys are already canonical.

That makes this innocent-looking setup awkward:

```go
h := http.Header{}
h["content-type"] = []string{"application/json"}
fmt.Printf("Get: %q\n", h.Get("Content-Type")) // Get: ""
fmt.Printf("raw: %q\n", h["content-type"][0]) // raw: "application/json"
```

The value is present. The lookup still comes back empty. `Get` asks the map for the canonical spelling, while direct assignment stored the lowercase spelling. Those are different Go strings, even if HTTP treats the field names as equivalent.

That gap is easy to miss in a test. A direct map read sees the value and passes. The handler later calls `Get` and sees an empty string. The header did not vanish. It changed outfits in the wrong dressing room.

## Let Header do the paperwork

Use `Set` to add or replace a value. It canonicalizes the key before storing it, so a differently cased lookup works as expected:

```go
h := make(http.Header)
h.Set("content-type", "application/json")
fmt.Printf("Get: %q\n", h.Get("CONTENT-TYPE")) // Get: "application/json"
fmt.Printf("canonical key: %q\n", h["Content-Type"][0]) // canonical key: "application/json"
```

`Set` also replaces existing values for that key, which is useful when a header should have one value. The key is handled once at the boundary instead of making every caller remember a spelling convention. Less ceremony, fewer tiny mysteries.

The same rule applies when you inspect a header. Prefer `Get` for a single value, and use the methods on `http.Header` rather than inventing a second header API with raw map access. Direct access is still possible, but then you own canonical spelling yourself. The standard library docs say so plainly, which is polite of them. Maps rarely leave a note.

## A small test that catches the costume change

Test through the operation your application uses. If production calls `Get`, assert on `Get`; a raw map assertion only proves the map contains some key, not that the HTTP helper can find it.

Suppose a helper receives headers assembled by several callers. If one caller writes the map directly and another uses `Set`, a test that inspects the stored key can bless the wrong path. Build the header through the same constructor production uses, then read it with `Get`. That catches the mismatch at the boundary the handler actually depends on. Test the API consumers call, not just the representation underneath it.

1. Create the header with `make(http.Header)`.
2. Add it with `Set`, using a deliberately mixed-case name.
3. Read it with `Get`, using another casing.
4. If code must index the map directly, use the canonical key and test that path explicitly.

Header names ignore case at the protocol boundary. Go map keys do not. Keep the two rules from arguing by letting `http.Header` do the spelling, and your content type can stop playing hide-and-seek.

---
title: "The Zero That Packed Its Bags"
date: 2026-11-27 20:00:00 +0000
author: "Marcus H."
categories: go
---

Tag a field with `omitempty` and `encoding/json` drops it whenever it holds a zero. Not "when it was never set". When it holds a zero. Those are different questions, and the encoder only knows how to answer one of them.

## The settings that forgot themselves

Here is a perfectly reasonable struct for a user's audio settings:

```go
type Settings struct {
	Volume int    `json:"volume,omitempty"`
	Muted  bool   `json:"muted,omitempty"`
	Nick   string `json:"nick,omitempty"`
}

b, _ := json.Marshal(Settings{Volume: 0, Muted: false, Nick: ""})
fmt.Println(string(b)) // {}

b, _ = json.Marshal(Settings{Volume: 7, Muted: true, Nick: "gopher"})
fmt.Println(string(b)) // {"volume":7,"muted":true,"nick":"gopher"}
```

The second line is fine. The first one is a user who turned the volume all the way down, unmuted, and cleared their nickname. All three choices are real, deliberate and zero. The encoder sees zeros, assumes nobody was home, and ships an empty object.

For a full snapshot that may be fine: the receiver fills in zeros and ends up in the same place. The trouble starts when the JSON is a *change*. A PATCH body of `{}` means "leave everything alone", so the server keeps volume at whatever it was before. The user asked for silence and got the previous setting. That is a bug report titled "mute button is decorative".

## Pointers: a box that can be empty

The usual fix is to make the field able to say "nothing here" separately from "zero here". A pointer does that, because `nil` and "pointer to 0" are two different values:

```go
type Patch struct {
	Volume *int  `json:"volume,omitempty"`
	Muted  *bool `json:"muted,omitempty"`
}

zero, off := 0, false
b, _ := json.Marshal(Patch{Volume: &zero, Muted: &off})
fmt.Println(string(b)) // {"volume":0,"muted":false}

b, _ = json.Marshal(Patch{})
fmt.Println(string(b)) // {}

var p Patch
_ = json.Unmarshal([]byte(`{"volume":0}`), &p)
fmt.Println(p.Volume != nil, *p.Volume, p.Muted == nil) // true 0 true
```

Now `omitempty` checks whether the pointer is nil, not whether the number is zero. A deliberate zero travels, and a field nobody touched stays home. Decoding works the same way in reverse: after unmarshaling `{"volume":0}`, `Volume` points at a 0 and `Muted` is still nil, so the server can tell "set to zero" from "not mentioned".

The cost is the ceremony. You cannot take the address of a literal, so you end up writing `zero := 0` and passing `&zero`, which looks like a variable having an identity crisis. Most codebases grow a tiny helper like `func ptr[T any](v T) *T { return &v }` and move on.

## The timestamp that refuses to leave

Then there is the opposite surprise. `omitempty` only treats a few kinds as empty: false, 0, nil pointers and interfaces, and empty arrays, slices, maps and strings. A struct is never one of them, and `time.Time` is a struct:

```go
type Event struct {
	Name string    `json:"name"`
	At   time.Time `json:"at,omitempty"`
}

b, _ := json.Marshal(Event{Name: "launch"})
fmt.Println(string(b)) // {"name":"launch","at":"0001-01-01T00:00:00Z"}
```

So the zero you wanted to drop sticks around, dressed up as midnight on January 1st of year 1. Every dashboard that reads it will cheerfully report an event that happened before the invention of the calendar it uses.

Go 1.24 added a tag option for exactly this: `omitzero`. A field tagged `omitzero` is omitted when it holds the zero value for its type, and if the type has an `IsZero() bool` method, that method decides. The release notes call out zero `time.Time` values as the case it fixes. If you are on an older toolchain (the outputs in this post come from Go 1.19.8, which predates it), the fix is the same pointer trick: `*time.Time` with `omitempty`.

## A short packing list

1. Before you add `omitempty`, ask whether zero is a valid answer for that field. If it is, the tag will throw real answers away.
2. For partial updates, use pointer fields. `nil` means "not sent"; a pointer to zero means "set to zero".
3. Do not expect `omitempty` to drop a struct, including `time.Time`. Use `omitzero` on Go 1.24 or later, or a pointer before that.
4. Test the boring case. A round-trip test with every field set to its zero value catches both bugs in one go.

Zero is a number, not an absence. The encoder only gets that right when the type gives it a way to tell the difference, so give it one.

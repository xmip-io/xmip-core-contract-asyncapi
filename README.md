# xmip-core-contract-asyncapi

AsyncAPI content contract: a sound description always, 2.x or 3.x in JSON (JavaScript Object Notation), every reference landing; defining a bound channel when a Location names one. A technology of [xmip-core-contract](https://github.com/xmip-io/xmip-core-contract).

Each departure names where it is as a JSON Pointer into the description
(`/channels/orders~1placed`), and a `$ref` is percent-decoded before it is one,
both through `xmip-core-contract`. A description in YAML (YAML Ain't Markup
Language) is not read yet,
and the message schemas inside are the json-schema contract's.

## The declaration

`src/declaration.rs`: `SETTINGS`, `reference`, the channel a description
must define, and `NAME`, `asyncapi`, the word a Validate step's `format`
names it by ([Adding a
contract](../doc/adding-a-contract.md#the-declaration)).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.

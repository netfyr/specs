---
description: "The Linux backend sends route netlink requests through LinuxTransport::request with an explicit Exchange."
when: "Adding a route netlink dump, single-object lookup or write"
# specdoc-publication:eyJib2R5SGFzaCI6IjFjNTJmMzYxNjdkMmU3Y2I1NWRkODA3ZWY3ZmUzNjQwOTgxYjYxYzZiODc0MDA2YmIxODhlMjY4NGZiMWQ2ZWIiLCJjYW5kaWRhdGUiOiI2ZDJlNWE0YWEyODFkYWY4OTE0N2Q5OTMwMjAwZWQ1ODk4OWI3MWMwNDE1OTI3ZTBhOGUyNGE3MGFmNzFjOTgwIiwiZm9ybWF0IjoxLCJuYW1lc3BhY2UiOiJuZXRmeXIvc3BlY3MiLCJub3RlSWQiOiJnbGlUOFNrckJQIiwicmVsYXRpb25zIjp7ImRlcGVuZHNPbiI6W10sInN1cGVyc2VkZXMiOm51bGx9LCJzdWJtaXNzaW9uIjoiNGQzMTA4NjAtYmNiYS00YzgwLWI2ZTAtNjkxY2I5MDVmNjU3IiwidHJhaXQiOiJydG5ldGxpbmstcmVxdWVzdHMifQ
---

Use `Exchange::Dump` for a multipart inventory, `Exchange::Read` for a
single lookup and `Exchange::Write` for a mutation. The separate
nl80211 and ethtool handles fall outside this rule.

## Pattern

```rust
self.request(message, Exchange::Write, flags).await?;
```

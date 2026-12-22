# webvnc-discovery

Test data for WebVNC's cloud URL discovery.

`cloud-url` and `mirror/cloud-url` hold the same record: a base64 `CloudUrl`
message signed with WebVNC's public TEST-ONLY root key. Only test builds
trust that key; release builds ignore this record.

Nothing here is secret.

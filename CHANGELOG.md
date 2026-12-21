# Changelog

## 0.1.0

- `shared/frame.js`: the framing primitives both harnesses use. Members are validated aliases, deduplicated and sorted; a message body's frame-looking tags are escaped; a message is wrapped in `<message from="NAME" member-id="NAME">…</message>` (or `member-id="unknown"` when no sender is authenticated); framing is idempotent for the same authenticated sender.
- Durable half (`durable/index.js`): one `pi.generation` `beforeRequest` hook framing each user message per request only (never persisted) and one `space` prompt section naming the shared members. Both read facts only from the host (`host.memberFrame.members` and `host.memberFrame.sender`); a dedicated or one-member space renders nothing and leaves the request untouched.
- `scripts/pack-pc.sh`: the reproducible piercloud archive, released as `pc-v<version>` on a `v<version>` tag.

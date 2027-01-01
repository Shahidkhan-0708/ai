---
'@tanstack/ai-persistence': patch
---

List in-memory blob keys in UTF-8 byte order (the documented `BlobStore.list` ordering) instead of UTF-16 code-unit order, which placed astral-plane keys before U+E000–U+FFFF keys. Cursor paging uses the same order and no longer skips a key that encodes to the same bytes as the cursor.

---
"@germ-network/atprototypes": patch
---

Service endpoint validation also screens the host as WHATWG URL parsing reads it (the reading `URL.origin` uses), rejecting hosts it rewrites to blocked addresses or reserved names, or cannot parse.

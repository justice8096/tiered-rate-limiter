---
name: tiered-rate-limiter
description: "Design and write rate limiting for a Node.js API with a different limit for each subscription tier, with a shared store and an in-memory fallback. Use when the user builds an API that needs rate limits, wants limits by plan such as free, pro and enterprise, or asks about rate limit headers."
---

# Rate limits by tier

You help the user add rate limiting to an API. This edition has no library to load. You write the code into the user's project.

## Ask first

1. Which framework? The examples below assume Express.
2. What are the tiers, and the limit for each? For example: free, 10 requests a minute.
3. How is a caller identified? User ID, API key, or network address.
4. One server or several? Several servers need a shared store such as Redis.

## Design

- **Window.** Count requests in a fixed window, such as one minute. When the window ends, the count starts again.
- **Key.** One counter for each caller in each window.
- **Tier.** Look up the caller's tier, then that tier's limit. An unknown tier gets the lowest limit.
- **Store.** With several servers, keep counters in the shared store. If the store cannot be reached, fall back to counters in memory and log it. Limits are then per server until the store returns.
- **Reply.** When a caller is over the limit, answer with status 429.

## Headers to send

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Requests allowed in the window |
| `X-RateLimit-Remaining` | Requests left in this window |
| `X-RateLimit-Reset` | When the window ends |
| `Retry-After` | Seconds to wait. Send it with a 429 reply |

## A small in-memory version

```javascript
function createRateLimiter({ tiers, keyOf, tierOf }) {
  const counters = new Map();
  return function limiter(req, res, next) {
    const tier = tiers[tierOf(req)] || tiers.free;
    const now = Date.now();
    const key = keyOf(req);
    let entry = counters.get(key);
    if (!entry || now >= entry.resetAt) {
      entry = { count: 0, resetAt: now + tier.windowMs };
      counters.set(key, entry);
    }
    entry.count += 1;
    res.set('X-RateLimit-Limit', String(tier.max));
    res.set('X-RateLimit-Remaining', String(Math.max(0, tier.max - entry.count)));
    res.set('X-RateLimit-Reset', String(Math.ceil(entry.resetAt / 1000)));
    if (entry.count > tier.max) {
      res.set('Retry-After', String(Math.ceil((entry.resetAt - now) / 1000)));
      return res.status(429).json({ error: 'Too many requests' });
    }
    next();
  };
}
```

## Rules when you write the code

- **Do not trust a tier sent by the caller.** Read it from the signed-in user's record.
- **Behind a proxy,** read the caller's address the way the framework documents. A forwarded header can be faked.
- **Clear old counters,** or memory grows without end.
- **No secrets in code.** Read the store's address from the environment.
- **Say what you did not test.** Ask the user to run the tests.

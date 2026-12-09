# Tiered Rate Limiter

A Claude skill for adding rate limits to a Node.js API, with a different limit for each subscription tier.

It is a set of instructions for Claude. It holds no program and loads no package. Claude writes the code into your project.

## What it covers

- Limits by tier, such as free, pro and enterprise
- How to identify a caller
- A shared store for several servers, with an in-memory fallback
- The reply and the headers to send when a caller is over the limit
- A small in-memory version to start from

## How to use it

Ask Claude, for example: "add rate limiting to my Express API: 10 requests a minute for free users and 100 for pro".

## Data and privacy

- The skill collects nothing and sends nothing.
- Claude writes code into the project you name. You run and test it.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Library

This repository also holds a small program that runs the same checks without Claude. Its source is in `src/`, with tests in `tests/`.

## Licence

CC0-1.0. See `LICENSE`.

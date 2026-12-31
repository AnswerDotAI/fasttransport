# Release notes

<!-- do not remove -->

## 0.0.12

### New Features

- Make `SyncTransport` a thin `run_sync`/`iter_sync` wrapper over `AsyncTransport` ([#12](https://github.com/AnswerDotAI/fasttransport/pull/12)), thanks to [@jph00](https://github.com/jph00)


## 0.0.11

### Bug Fixes

- Parse HTTP and streaming API errors consistently ([#11](https://github.com/AnswerDotAI/fasttransport/pull/11)), thanks to [@jph00](https://github.com/jph00)


## 0.0.10

### New Features

- Request JSON or stream server-sent events from a relative path ([#10](https://github.com/AnswerDotAI/fasttransport/pull/10)), thanks to [@jph00](https://github.com/jph00)


## 0.0.9

### New Features

- Respect Retry-After headers in APIError retries with a 300s cap, and make response decode public ([#9](https://github.com/AnswerDotAI/fasttransport/issues/9))


## 0.0.8

### New Features

- Add retries and context-limit errors for model calls and streams ([#8](https://github.com/AnswerDotAI/fasttransport/pull/8)), thanks to [@jph00](https://github.com/jph00)


## 0.0.7

### Bug Fixes

- Fix header overrides and JSON decoding ([#7](https://github.com/AnswerDotAI/fasttransport/pull/7)), thanks to [@jph00](https://github.com/jph00)


## 0.0.6

### Bug Fixes

- Skip retries on missing or unreadable Unix domain sockets ([#6](https://github.com/AnswerDotAI/fasttransport/pull/6)), thanks to [@jph00](https://github.com/jph00)


## 0.0.5

### New Features

- Add Unix domain socket support to transports and HttpCli ([#5](https://github.com/AnswerDotAI/fasttransport/pull/5)), thanks to [@jph00](https://github.com/jph00)

### Bug Fixes

- Register httpx2 error patches when importing fasttransport.core ([#4](https://github.com/AnswerDotAI/fasttransport/pull/4)), thanks to [@jph00](https://github.com/jph00)


## 0.0.3

### New Features

- Retry a failed connection in `request` ([#3](https://github.com/AnswerDotAI/fasttransport/pull/3)), thanks to [@jph00](https://github.com/jph00)


## 0.0.2

### New Features

- Add errors module with APIError type unifying HTTP status, transport, and SSE event failures across providers ([#2](https://github.com/AnswerDotAI/fasttransport/issues/2))


## 0.0.1

### New Features

- Init release ([#1](https://github.com/AnswerDotAI/fasttransport/issues/1))

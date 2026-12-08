# Ticktock

[![Package Version](https://img.shields.io/hexpm/v/ticktock?style=for-the-badge&color=75618E)](https://hex.pm/packages/ticktock)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fticktock.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://ticktock.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/thehotspur/ticktock/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/thehotspur/ticktock/actions/workflows/test.yml)

Request timelines for Pooka services. Ticktock records the steps of a
request and its Norman queries, sends a `Server-Timing` header that
browser developer tools display, and forwards request spans and query
events to a Tattle bus. Only names and times are kept, never SQL or
values.

## Installation

```sh
pooka add ticktock
```

## Usage

```pooka
module main

import pooka/http
import ticktock

main() {
  let handler = ticktock.timed(fn(_request: http.Request, recorder) {
    ticktock.mark(recorder, "Checked the session")
    http.text(200, "Hello")
  })
  let assert Ok(request) = http.get("http://127.0.0.1:8000/")
  echo handler(request).header("server-timing")
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).

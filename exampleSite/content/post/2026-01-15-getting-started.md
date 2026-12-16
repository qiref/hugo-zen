---
title: "Getting Started with Hugo Zen"
date: 2026-01-15
author: "Hugo Zen"
tags: ["Hugo", "Typography", "Guide"]
categories: ["Documentation"]
toc: true
---

This post demonstrates **Hugo Zen**'s Swiss-editorial layout: a focused 660px prose column, flush-left borderless `IBM Plex Mono` code blocks expanding up to 900px, compact editorial tables, and the piano-key sidebar table of contents.

---

## Quick Configuration

Set `theme: "hugo-zen"` in your `config.yaml`, enable the JSON output for the `⌘K` command palette, and turn on Chroma CSS classes:

```yaml
theme: "hugo-zen"

outputs:
  home: ["HTML", "RSS", "JSON"]

markup:
  highlight:
    codeFences: true
    noClasses: false
    guessSyntax: false
    tabWidth: 4
```

## Dual-Ink Syntax Highlighting

### Go Example

```go
package main

import (
	"context"
	"fmt"
	"time"
)

// Server defines a minimal HTTP server configuration.
type Server struct {
	Addr    string
	Timeout time.Duration
}

func NewServer(addr string) *Server {
	return &Server{
		Addr:    addr,
		Timeout: 5 * time.Second,
	}
}

func (s *Server) Start(ctx context.Context) error {
	fmt.Printf("listening on %s (timeout=%v)\n", s.Addr, s.Timeout)
	return nil
}
```

### Java Example

```java
package io.zen.demo;

import java.util.List;
import java.util.stream.Collectors;

public class StreamExample {
    private static final int THRESHOLD = 100;

    @Override
    public String toString() {
        return "StreamExample[threshold=" + THRESHOLD + "]";
    }

    public List<String> filterActive(List<String> items) {
        return items.stream()
                .filter(item -> item != null && !item.isEmpty())
                .map(String::trim)
                .collect(Collectors.toList());
    }
}
```

## Tables & Quotes

| Component | Trigger / Shortcut | Implementation |
| :--- | :--- | :--- |
| Command Palette | `⌘K` / `Ctrl+K` | Compile-time `/index.json` + vanilla JS |
| Piano-Key Sidebar TOC | Hover / scroll-spy | Hugo `.Fragments.Headings` |
| Syntax Highlighting | Compile-time | Hugo Chroma + Dual-Ink `IBM Plex Mono` |
| Dark Mode | Toggle / `prefers-color-scheme` | CSS custom properties (`data-mode`) |

> Simplicity is the ultimate sophistication: a reading interface should step out of the way so structure and ideas take center stage. Inline code such as `go build -o app` or `Server.Start()` blends seamlessly into the line rhythm without heavy grey boxes.

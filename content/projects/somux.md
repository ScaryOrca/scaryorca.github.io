+++
title = "somux"
description = "A terminal multiplexer, not unlike tmux."
weight = 1

[extra]
category = "CLI"
kicker = "CLI tool"
tags = ["Rust", "CLI"]

[[extra.links]]
label = "Source code"
url = "https://github.com/scaryorca/somux"

#[[extra.links]]
#label = "Documentation"
#url = "https://example.com/docs"
+++

somux is a terminal multiplexer. Think tmux, but simpler.

## Features

- Buffers aren't shown all the time. I don't want to see a list of every buffer
in the status bar.
- Fuzzy search for switching buffers. Similar to how it works in soe.
- Prefix key is Ctrl+a. Never liked Ctrl+b.
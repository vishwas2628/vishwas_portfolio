---
title: Redis CLI in C
category: Systems programming
order: 3
github: https://github.com/vishwas2628/redis-cli-clone
tech_stack: [C, TCP sockets, RESP]
summary: A terminal client that speaks the Redis protocol over TCP.
description: A C command-line client for Redis that implements RESP.
---
The client turns commands typed at the prompt into Redis Serialization Protocol (RESP) messages and sends them over a TCP socket. It formats server replies such as errors, integers, bulk strings, and arrays for the terminal.

The parser buffers incomplete replies across socket reads. Argument parsing keeps quoted text together so a command can send a value that contains spaces.

---
title: Asterisk IVR Platform
category: Telephony
featured: true
order: 1
tech_stack: [Asterisk, FastAGI, Node.js, WebSockets, PostgreSQL]
summary: Routes inbound calls through voice menus and streams call updates to a dashboard.
description: An Asterisk-based phone routing and call monitoring platform.
---
Asterisk plays voice prompts and collects keypad input. FastAGI lets the application look up caller information and choose the next menu or queue. If a lookup times out, the dialplan can play a fallback prompt and send the caller to a default queue.

A Node.js service listens for Asterisk Manager Interface events and sends call state to the dashboard over WebSockets. PostgreSQL stores call records for later analysis.

*This project has been created as part of the 42 curriculum by mbrighi, mcecchel, gifanell.*

# ft_irc

## Description

`ft_irc` is a from-scratch implementation of an IRC (Internet Relay Chat) server,
written in C++98. The goal of the project is to understand how a real-time,
text-based communication protocol works at the network level, and to build a
server capable of handling multiple clients concurrently, without ever
blocking, using a single `poll()` (or equivalent) call for all I/O operations in
the server.

The server does not implement an IRC client, nor server-to-server
communication. It is meant to be used with an existing IRC client (our
reference client) connecting over TCP/IP.

Implemented features:
- Non-blocking I/O with a single `poll()` loop handling the listening socket
  and all connected clients at once.
- Client registration flow: `PASS`, `NICK`, `USER`.
- Channel management: `JOIN`, `PART`, `PRIVMSG` (to users and channels),
  `QUIT`.
- Channel operator commands: `KICK`, `INVITE`, `TOPIC`, `MODE`.
- Channel modes: invite-only (`i`), topic restriction (`t`), channel key (`k`),
  user limit (`l`), and operator privilege (`o`).
- Input buffering to correctly reconstruct commands sent in several TCP
  packets (partial/fragmented data).

## Instructions

### Compilation

```bash
make
```

This produces the `ircserv` executable. Available Makefile rules: `all`,
`clean`, `fclean`, `re`.

### Running the server

```bash
./ircserv <port> <password>
```

- `port`: the port the server will listen on for incoming IRC connections.
- `password`: the password IRC clients must provide to connect.

### Connecting

Connect with any standard IRC client (our reference client) to
`127.0.0.1` on the chosen port, and authenticate with the server password
before setting a nickname and username.

## Bonus

A standalone IRC **bot** (`bot/`) is included as a bonus feature. It connects
to the server as a regular client and responds to `PRIVMSG` commands prefixed
with `!` (e.g. `!help`, `!time`, `!about`, `!game`, `!troll`), and can be
turned on/off per user with `!bot on` / `!bot off`.

## Resources

- [RFC 1459 — Internet Relay Chat Protocol](https://datatracker.ietf.org/doc/html/rfc1459)
- [RFC 2812 — IRC Client Protocol](https://datatracker.ietf.org/doc/html/rfc2812)
- `man poll`, `man socket`, `man fcntl`
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

**Use of AI**: AI (Claude) was used solely as a learning aid to understand the
project's theory and architecture — namely how a non-blocking `poll()`-based
event loop works, how TCP data fragmentation must be handled with input
buffers, and how the existing codebase (Server/Client/Channel classes and
command handlers) fits together. It was also used to help design more
meticulous and thorough test scenarios (e.g. edge cases such as fragmented
commands, invalid channel modes, permission checks). It was not used to
generate the project's code.
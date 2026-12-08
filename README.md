[![Static Badge](https://img.shields.io/badge/releases-orange?style=plastic&logo=rss&logoColor=orange&color=black)](https://github.com/erykjj/gatus-binary/releases.atom)

# gatus-binary

Automated build of https://github.com/TwiN/gatus for Linux.

## What is Gatus?

From the official [Gatus project](https://github.com/TwiN/gatus) `README`:
> Gatus is a developer-oriented health dashboard that gives you the 
ability to monitor your services using HTTP, ICMP, TCP, and even DNS
queries as well as evaluate the result of said queries by using a list 
of conditions on values like the status code,
the response time, the certificate expiration, the body and many others.
 The icing on top is that each of these health
checks can be paired with alerting via Slack, Teams, PagerDuty, Discord,
 Twilio and many more.

## Why this repo?

Because the Gatus project does not provide compiled binaries, but requires you to have the Golang toolchain installed to build from source.

This repository automatically checks for new upstream releases and compiles static Linux binaries (amd64 and arm64) using GitHub Actions, so you can download and run Gatus without installing Go (or Docker).

## Downloads

Binaries for Linux amd64 and arm64 are available on the [Releases](https://github.com/erykjj/gatus-binary/releases) page. Each release includes:

- [`gatus-linux-amd64`](https://github.com/erykjj/gatus-binary/releases/latest/download/gatus-linux-amd64)
 — static binary for x86_64
- [`gatus-linux-arm64`](https://github.com/erykjj/gatus-binary/releases/latest/download/gatus-linux-arm64) — static binary for ARM64
- `gatus-source-vX.Y.Z.zip` — full source at the corresponding upstream tag

## Usage

```bash
chmod +x gatus-linux-amd64
./gatus-linux-amd64
```

Gatus expects a configuration file at `config/config.yaml` by default. See the upstream [documentation](https://github.com/TwiN/gatus#configuration) for configuration options.

## License

Gatus is licensed under the Apache-2.0 license. The source code zip included in each release contains the original `LICENSE` from upstream.

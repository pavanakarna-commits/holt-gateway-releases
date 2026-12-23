# Holt gateway releases

Release downloads for the **Holt gateway**: the small service that runs on your own Mac mini in front of
Ollama and lets the Holt app on your iPhone, iPad and Mac talk to your local model over your Tailscale network.
It makes no outbound connections; prompts, files and answers stay on the Mac mini.

This repository contains only release files. The source code is not published here.

## Download and verify

Each release (see **Releases** on the right) has one file, `holt-gateway-<version>-macos-arm64.tar.gz`
(Apple silicon, macOS 15 or later). It bundles its own Python and every dependency, so the install needs no
network access.

**Always check the SHA-256 before installing.** The expected value is sent to you separately by the studio,
not published here. Compare it with:

```
shasum -a 256 holt-gateway-<version>-macos-arm64.tar.gz
```

If the values don't match exactly, don't install it.

## Install

```
tar xzf holt-gateway-<version>-macos-arm64.tar.gz
./holt-gateway-<version>/install.sh --check-only   # read-only checklist
./holt-gateway-<version>/install.sh                # install (no sudo)
```

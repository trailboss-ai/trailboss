# Install

Linux for now (x86_64 and aarch64): live, resume and quotas rely on Linux.

**Release binary:** a static binary from the [latest release](https://github.com/trailboss-ai/trailboss/releases/latest), checked against its `SHA256SUMS`:

```sh
t=trailboss-$(uname -m)-unknown-linux-musl
curl -fsSLO https://github.com/trailboss-ai/trailboss/releases/latest/download/$t.tar.gz
curl -fsSL https://github.com/trailboss-ai/trailboss/releases/latest/download/SHA256SUMS | sha256sum -c --ignore-missing
tar xzf $t.tar.gz && install -m 755 $t/trailboss ~/.local/bin/
```

**With Herdr:** install the [Trailboss mod](https://github.com/trailboss-ai/trailboss-herdr) (through Herdr's package manager, or its `install.py`); its dashboard offers **Install** when the CLI is missing.

`stats` needs the GitHub CLI (`gh`), signed in. `trailboss doctor` then says what's working and what isn't.

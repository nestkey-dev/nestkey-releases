# nestkey-releases

Download Nestkey and the update feed its auto-updater reads.

- **Latest build:** see [Releases](https://github.com/nestkey-dev/nestkey/releases) in the main repo.
- **Update feed:** [`latest.json`](./latest.json) — served at
  `https://nestkey-dev.github.io/nestkey-releases/latest.json`, polled by every installed client on launch.

Nestkey is open source. Builds are produced by CI and signed with the project key; the signature is
published in `latest.json` and verified on every client before an update is applied.

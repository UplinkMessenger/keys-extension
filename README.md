[![Uplink Keys · View the latest CI results](https://raw.githubusercontent.com/UplinkMessenger/Uplink/project-status/keys-extension.svg)](https://uplinkmessenger.com/tests/?repo=keys-extension)

[![Keys extension CI](https://uplinkmessenger.com/ci-badges/keys-extension.svg)](https://github.com/UplinkMessenger/keys-extension/actions/workflows/check.yml?query=branch%3Amain)

Sync sign-ins for connected chat accounts across your Uplink devices.

**[Browser extension guide](https://uplinkmessenger.com/docs/browser-extension/)  ·  [Account privacy](https://uplinkmessenger.com/docs/privacy/)  ·  [Developer guide](GUIDE.md)**

**Before you install** — The extension can read session cookies and tokens for supported services. Use only on trusted devices. Choose **Forget** to stop syncing a service.

```sh
npm ci --ignore-scripts
npm run build
```

In Chrome, open **Extensions → Developer mode → Load unpacked** and select `dist/chrome`.

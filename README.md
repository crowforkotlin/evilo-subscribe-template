# evilo-subscribe-template

One evilo subscription URL that merges several plugin catalogs.

## Commands

Build locally:

```sh
python3 scripts/build_index.py
```

Publish from `main`:

```sh
gh workflow run build-index.yml --ref main
```

## Configure

- `sources.txt`: one plugin catalog URL per line.
- `collection.json`: collection `name` and public `indexUrl`.
- GitHub secret `EVILO_SUBSCRIBE_KEY_HEX`: Ed25519 seed (64 hex characters); do not reuse a plugin key.
- Subscribe in evilo with the published `repo.json` URL.

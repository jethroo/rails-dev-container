# Dockerized claude for workspace or project folders bundling ruby, rails and claude

## Building the container image

```bash
docker build \
  --progress=plain \
  -t claude-isolated-env:local \
  -f Dockerfile \
  .
```

## Testing the image

```bash
docker run --rm claude-isolated-env:local bash -c \
'whoami && ruby -v && rails -v && npm -v && claude -v'
```

```bash
node
ruby 3.3.7 (2025-01-15 revision be31f993d7) [aarch64-linux]
Rails 8.1.4.1
10.9.9
2.1.334 (Claude Code)
```

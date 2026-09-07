# dcmage container

```bash
docker pull ghcr.io/kiwiprojekt/dcmage-release:1.1.2
docker run --rm --publish 127.0.0.1:8080:8080 \
  ghcr.io/kiwiprojekt/dcmage-release:1.1.2
```

Open `http://127.0.0.1:8080`. For production setup and image verification, read the
[Docker deployment guide](https://docs.dcmage.com/guides/guide-docker/).

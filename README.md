# Node.js runtime

**Run Node.js services with their required libraries and an unprivileged user.**

`mwaeckerlin/nodejs` is a production runtime base for the final stage of a multi-stage build. It contains the current Node.js LTS from Alpine's `nodejs-current` package, its shared libraries and English ICU data. It contains no shell or package manager. The application runs as `somebody` in `/app`, with `NODE_ENV=production`.

The English ICU data limits locale-specific formatting; `Intl` uses English formatting for other requested locales. The image is published for `linux/amd64` and `linux/arm64`.

## Image authors

Build the application and install its dependencies in [mwaeckerlin/nodejs-build](https://github.com/mwaeckerlin/nodejs-build), then copy the required output into the final stage on this image.

### Entry point

The default command runs the output of [mwaeckerlin/schematics](https://github.com/mwaeckerlin/schematics):

```text
/usr/bin/node /app/dist/src/main
```

`node` is the entrypoint. For another application path, set `CMD` to the script:

```Dockerfile
CMD ["/app/dist/main"]
```

### Image size

An earlier comparison measured this image at 56.2MB and `gcr.io/distroless/nodejs:latest` at 164MB. Both tags change; their current sizes depend on the selected build and architecture.

## Development

```bash
npm run build
npm test
```

`npm test` checks the feature register ([FEATURES.md](FEATURES.md), [TESTS.md](TESTS.md)), the headless image contract and runs a small application in a child image. `npm test` does not build the image itself; it tests the image of the last `npm run build`. The architecture is described in [ARCHITECTURE.md](ARCHITECTURE.md). The image is built and published by the reusable workflow of [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch#publishing-on-docker-hub).

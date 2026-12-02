- 2026-12-01 **1.1.9**
    - `npm test` tests the image of the build and no longer builds it once more; the second build resolved the parent images again, and when one had been published in between, the pipeline built the whole image a second time

- 2026-12-01 **1.1.8**
    - Publication diagrams show the run-specific architecture tags and explain that these staging tags remain in the registry. Runtime tags keep their existing names.

- 2026-12-01 **1.1.7**
    - A push never cancels a run that a person started by hand

- 2026-12-01 **1.1.6**
    - A push cancels the running pipeline of an earlier commit of the same branch

- 2026-12-01 **1.1.5**
    - Documentation explains runtime usage, the default application path and the English-only locale data, and distinguishes earlier size measurements from current builds

- 2026-11-18 **1.1.4**
    - Node.js 26, the current LTS, from the Alpine package `nodejs-current`; the image had Node.js 24.22 from the package `nodejs`

- 2026-09-26 **1.1.3**
    - The architecture of the image is documented, with diagrams
    - The build and test commands of the README can be pasted into a terminal as they stand

- 2026-09-26 **1.1.2**
    - The image is published for amd64 and arm64 under one tag, built and published automatically on every change and every week
    - The README showed a wrong example for a different entry point: `node` is the entrypoint, so the `CMD` names the script only

- 2026-07-17 **1.1.1**
    - Documentation now states the image's role explicitly: production runtime base for the final stage — building happens in the build-only image that must never run in production
    - Image build no longer emits warnings (modernized instruction format)

- 2026-07-14 **1.1.0**
    - The shipped image is now automatically verified to contain no shell and no scripting language — an attacker who reaches code execution in the container finds no tool to pivot with

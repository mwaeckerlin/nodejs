# Bugs

## B1: The pipeline builds the image a second time

Fixed in 1.1.9. The npm script `test:image` ran `npm run build` before `tests/image-contract.sh`. The reusable workflow builds the image in its step `build` and runs `npm test` afterwards, so the test step built the image once more. That build resolved the parent images again; when one had been published in between, the cache missed and the whole image was built a second time.

`npm test` now tests the image the build step built and does not build it again.

Regression: `tests/pipeline-contract.sh`, `test_reads_built_image`.

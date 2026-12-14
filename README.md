# Lezer dialect validation and Uppy’s Parcel build

[Commitkin](https://www.commitkin.com) runs downstream checks on library changes. This independent demo supplies the library for [Uppy’s Parcel job](https://github.com/commitkin/demo-uppy-parcel). It is not an upstream PR or a release.

* main snapshots [cb15fae](https://code.haverbeke.berlin/lezer/lr/commit/cb15fae634d50fac7a07aec458741e4c485dd7b2). This includes the context-record change after 1.4.13.
* The demo PR applies [11525b2](https://code.haverbeke.berlin/lezer/lr/commit/11525b2370348a24f422a1b17445721e1bd8dcb9) verbatim to src/parse.ts and rebuilds dist. Unknown dialect names now raise an error. Both source revisions still identify as 1.4.13.
* [94fbb21](https://code.haverbeke.berlin/lezer/lr/commit/94fbb21462d0b283f9b81cd6d908e3d7dc1087a1) only changes the version and changelog for the npm 1.4.14 release.

The MIT license and [upstream README](UPSTREAM.md) are preserved. The demo adds a build lock and checks in dist for offline npm pack. The original prepare script is named build:demo here so packing needs no downloads. To regenerate with Node 26.13.1 and npm 11.20.0, run `npm ci --ignore-scripts && npm run build:demo && git diff --exit-code -- dist`. The separate control reverses the source patch and rebuilds with that same lock.

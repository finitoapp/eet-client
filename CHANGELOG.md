# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
once it reaches its first published release.

## [0.4.1](https://github.com/finitoapp/eet-client/compare/v0.4.0...v0.4.1) (2026-12-19)


### Bug Fixes

* use the ca. hosts of the CA EET renewal API, the others have no DNS record ([#38](https://github.com/finitoapp/eet-client/issues/38)) ([65095f1](https://github.com/finitoapp/eet-client/commit/65095f13ed5adc7d1ee2ebc115eeaa6b9a16b033))

## [0.4.0](https://github.com/finitoapp/eet-client/compare/v0.3.0...v0.4.0) (2026-10-19)


### Features

* add optional React Native crypto backend ([#36](https://github.com/finitoapp/eet-client/issues/36)) ([fb10eab](https://github.com/finitoapp/eet-client/commit/fb10eab8960d2f2fa4af9af104855d7bc303e118))

## [0.3.0](https://github.com/finitoapp/eet-client/compare/v0.2.0...v0.3.0) (2026-08-09)


### Features

* add eet-tester browser demo app with CI checks and Vercel deploy ([#13](https://github.com/finitoapp/eet-client/issues/13)) ([c417bd3](https://github.com/finitoapp/eet-client/commit/c417bd306bc00793f7c5b09e90cd2e32f6cd95fa))
* **eet-tester:** add live field validation, reset button, copy actions ([#15](https://github.com/finitoapp/eet-client/issues/15)) ([fda9e22](https://github.com/finitoapp/eet-client/commit/fda9e2229c9bb3270809e41b1ed985909bdd29cb))


### Bug Fixes

* reflect that the EET playground now allows cross-origin browser access ([#21](https://github.com/finitoapp/eet-client/issues/21)) ([8855beb](https://github.com/finitoapp/eet-client/commit/8855beb10ef6d89f01e82ad47c2d46f9ecbc763d))

## [0.2.0](https://github.com/finitoapp/eet-client/compare/v0.1.0...v0.2.0) (2026-07-27)


### Features

* add experimental CA EET renewal client (@finitoapp/eet-client/caeet-renewal) ([4ee2b84](https://github.com/finitoapp/eet-client/commit/4ee2b84bb07eccd0526137d6a72c0770b4358d16))
* add pure-JS PKCS[#12](https://github.com/finitoapp/eet-client/issues/12) parser (@finitoapp/eet-client/pkcs12) ([68c1c66](https://github.com/finitoapp/eet-client/commit/68c1c66d7f6db21661dd9ca623dadcdac3291830))

## [0.1.0] - 2026-07-26

První publikované vydání. Nízkoúrovňové TypeScript SDK pro Elektronickou
evidenci tržeb 2.0 (EET) — sestavení, podepsání (XMLDSig/WS-Security),
odeslání a ověření podpisu odpovědi `OdeslaniTrzby` zprávy, bez runtime
závislostí. Podrobný rozsah viz README "Rozsah první verze".

[0.1.0]: https://github.com/finitoapp/eet-client/releases/tag/v0.1.0

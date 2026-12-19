<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# 1.3.1 (unreleased)

- Keep the existing `casbin.js` npm package and import path.

# 1.3.0

- Use `apache-casbin.js` in the 1.3.0 source package metadata.
- Support permission cookies, multiple roles and role inheritance, including domain models.
- Accept backend model/policy exports in manual mode and improve permission loading and cache handling.
- Modernize the development dependencies and validate Node.js 20, 22 and 24 in CI.
- Include Apache incubation information in the package display and metadata.

# [1.2.0](https://github.com/apache/casbin-casbin.js/compare/v1.1.0...v1.2.0) (2026-06-16)


### Features

* replace axios with fetch ([30254d3](https://github.com/apache/casbin-casbin.js/commit/30254d3586b8fd05515ebaf9c4cae158ebe55e13))
* update repo URL ([ce3e66a](https://github.com/apache/casbin-casbin.js/commit/ce3e66ad621b16153be4654702975f703eac87ff))

# [1.1.0](https://github.com/casbin/casbin.js/compare/v1.0.0...v1.1.0) (2025-10-12)


### Features

* improve README text ([50d9ea5](https://github.com/casbin/casbin.js/commit/50d9ea59d05a083305be1db74fb906c7abf9dd14))

# [1.0.0](https://github.com/casbin/casbin.js/compare/v0.5.1...v1.0.0) (2025-10-12)


### Features

* fix CI error by removing --fix flag from lint script ([#297](https://github.com/casbin/casbin.js/issues/297)) ([4b6eccd](https://github.com/casbin/casbin.js/commit/4b6eccd75a768e02ca1c5790b076cb0ce9fb8dc8))
* fix CI error by requiring Node.js 20+ ([#300](https://github.com/casbin/casbin.js/issues/300)) ([b598665](https://github.com/casbin/casbin.js/commit/b598665b5a2c21c1d704f94db55d8dd78db288fa))
* fix CI error by updating to Node.js 20 ([1a3ce51](https://github.com/casbin/casbin.js/commit/1a3ce516692a616ea0e6e9839f20e86ce046b4ec))
* fix CI error by updating to Node.js 20 in semantic-release ([#295](https://github.com/casbin/casbin.js/issues/295)) ([32fd7ae](https://github.com/casbin/casbin.js/commit/32fd7ae56d0e051d0aa20081609ad25400be4023))
* fix webpack 5 compatibility issue in webpack.base.js ([#293](https://github.com/casbin/casbin.js/issues/293)) ([2f857e2](https://github.com/casbin/casbin.js/commit/2f857e241e2a7d156a4a75f30bda051afc3fd527))
* regenerate yarn.lock ([18ff623](https://github.com/casbin/casbin.js/commit/18ff6230a844fdb2bdba3f09fcceeeae508d37ae))
* trigger v1.0.0 major release ([#291](https://github.com/casbin/casbin.js/issues/291)) ([1153e94](https://github.com/casbin/casbin.js/commit/1153e941cab76f087d25df7599cf4a9b6a8c8ce4))
* update Node.js version to 18 and 20 in CI ([#289](https://github.com/casbin/casbin.js/issues/289)) ([f14072a](https://github.com/casbin/casbin.js/commit/f14072ae8ac87e0afc51fe137c8699de8dcb0134))
* Update README badges ([#287](https://github.com/casbin/casbin.js/issues/287)) ([971e664](https://github.com/casbin/casbin.js/commit/971e664859adee6bf1ba37cf2b025703b38bd1e2))


### BREAKING CHANGES

* trigger v1.0.0 major release

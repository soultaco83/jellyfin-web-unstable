<h1 align="center">Jellyfin Web</h1>
<h3 align="center">Part of the <a href="https://jellyfin.org">Jellyfin Project</a></h3>

## Currently Installed PRs

The following PRs are automatically merged into this fork:

- [Upstream PR #6832](https://github.com/jellyfin/jellyfin-web/pull/6832)
- [Upstream PR #7058](https://github.com/jellyfin/jellyfin-web/pull/7058)
- [Upstream PR #7307](https://github.com/jellyfin/jellyfin-web/pull/7307)
- [Upstream PR #7440](https://github.com/jellyfin/jellyfin-web/pull/7440)
- [Upstream PR #7455](https://github.com/jellyfin/jellyfin-web/pull/7455)
- [Upstream PR #7588](https://github.com/jellyfin/jellyfin-web/pull/7588)
- [Upstream PR #7661](https://github.com/jellyfin/jellyfin-web/pull/7661)
- [Upstream PR #7671](https://github.com/jellyfin/jellyfin-web/pull/7671)
- [Upstream PR #7846](https://github.com/jellyfin/jellyfin-web/pull/7846)
- [Upstream PR #7863](https://github.com/jellyfin/jellyfin-web/pull/7863)
- [Upstream PR #7892](https://github.com/jellyfin/jellyfin-web/pull/7892)
- [Upstream PR #7915](https://github.com/jellyfin/jellyfin-web/pull/7915)
- [Upstream PR #7995](https://github.com/jellyfin/jellyfin-web/pull/7995)
- [Upstream PR #8137](https://github.com/jellyfin/jellyfin-web/pull/8137)
- [Upstream PR #8332](https://github.com/jellyfin/jellyfin-web/pull/8332)
- [Upstream PR #8334](https://github.com/jellyfin/jellyfin-web/pull/8334)
- [Upstream PR #8343](https://github.com/jellyfin/jellyfin-web/pull/8343)
- [Upstream PR #8352](https://github.com/jellyfin/jellyfin-web/pull/8352)
- [Upstream PR #8368](https://github.com/jellyfin/jellyfin-web/pull/8368)
- [Upstream PR #8380](https://github.com/jellyfin/jellyfin-web/pull/8380)
- [Upstream PR #8400](https://github.com/jellyfin/jellyfin-web/pull/8400)
- [Upstream PR #8559](https://github.com/jellyfin/jellyfin-web/pull/8559)
- [Upstream PR #8565](https://github.com/jellyfin/jellyfin-web/pull/8565)
- [Upstream PR #8635](https://github.com/jellyfin/jellyfin-web/pull/8635)
- [Upstream PR #8647](https://github.com/jellyfin/jellyfin-web/pull/8647)
- [Upstream PR #8651](https://github.com/jellyfin/jellyfin-web/pull/8651)
- [Upstream PR #8675](https://github.com/jellyfin/jellyfin-web/pull/8675)
- [Upstream PR #8690](https://github.com/jellyfin/jellyfin-web/pull/8690)
- [Upstream PR #8707](https://github.com/jellyfin/jellyfin-web/pull/8707)
- [Upstream PR #8748](https://github.com/jellyfin/jellyfin-web/pull/8748)
- [Upstream PR #8808](https://github.com/jellyfin/jellyfin-web/pull/8808)
- [Upstream PR #8812](https://github.com/jellyfin/jellyfin-web/pull/8812)
- [Upstream PR #8813](https://github.com/jellyfin/jellyfin-web/pull/8813)
- [Upstream PR #8849](https://github.com/jellyfin/jellyfin-web/pull/8849)
- [Upstream PR #8852](https://github.com/jellyfin/jellyfin-web/pull/8852)
- [Upstream PR #8875](https://github.com/jellyfin/jellyfin-web/pull/8875)
- [Upstream PR #8893](https://github.com/jellyfin/jellyfin-web/pull/8893)
- [Upstream PR #8958](https://github.com/jellyfin/jellyfin-web/pull/8958)

---
---

<p align="center">
<img alt="Logo Banner" src="https://raw.githubusercontent.com/jellyfin/jellyfin-ux/master/branding/SVG/banner-logo-solid.svg?sanitize=true"/>
<br/>
<br/>
<a href="https://github.com/jellyfin/jellyfin-web">
<img alt="GPL 2.0 License" src="https://img.shields.io/github/license/jellyfin/jellyfin-web.svg"/>
</a>
<a href="https://github.com/jellyfin/jellyfin-web/releases">
<img alt="Current Release" src="https://img.shields.io/github/release/jellyfin/jellyfin-web.svg"/>
</a>
<a href="https://translate.jellyfin.org/projects/jellyfin/jellyfin-web/?utm_source=widget">
<img src="https://translate.jellyfin.org/widgets/jellyfin/-/jellyfin-web/svg-badge.svg" alt="Translation Status"/>
</a>
<br/>
<a href="https://opencollective.com/jellyfin">
<img alt="Donate" src="https://img.shields.io/opencollective/all/jellyfin.svg?label=backers"/>
</a>
<a href="https://features.jellyfin.org">
<img alt="Feature Requests" src="https://img.shields.io/badge/fider-vote%20on%20features-success.svg"/>
</a>
<a href="https://matrix.to/#/+jellyfin:matrix.org">
<img alt="Chat on Matrix" src="https://img.shields.io/matrix/jellyfin:matrix.org.svg?logo=matrix"/>
</a>
<a href="https://www.reddit.com/r/jellyfin">
<img alt="Join our Subreddit" src="https://img.shields.io/badge/reddit-r%2Fjellyfin-%23FF5700.svg"/>
</a>
</p>

Jellyfin Web is the frontend used for most of the clients available for end users, such as desktop browsers, Android, and iOS. We welcome all contributions and pull requests! If you have a larger feature in mind please open an issue so we can discuss the implementation before you start. Translations can be improved very easily from our <a href="https://translate.jellyfin.org/projects/jellyfin/jellyfin-web">Weblate</a> instance. Look through the following graphic to see if your native language could use some work!

<a href="https://translate.jellyfin.org/engage/jellyfin/?utm_source=widget">
<img src="https://translate.jellyfin.org/widgets/jellyfin/-/jellyfin-web/multi-auto.svg" alt="Detailed Translation Status"/>
</a>

## Build Process

### Dependencies

- [Node.js](https://nodejs.org/en/download)
- npm (included in Node.js)

### Getting Started

1. Clone or download this repository.

   ```sh
   git clone https://github.com/jellyfin/jellyfin-web.git
   cd jellyfin-web
   ```

2. Install build dependencies in the project directory.

   ```sh
   npm install
   ```

3. Run the web client with webpack for local development.

   ```sh
   npm start
   ```

4. Build the client with sourcemaps available.

   ```sh
   npm run build:development
   ```

Review the [Contributing Guide](./CONTRIBUTING.md) for more information on our process and tech stack.

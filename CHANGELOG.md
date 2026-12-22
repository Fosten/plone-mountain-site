# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- You should *NOT* be adding new change log entries to this file.
     You should create a file in the news directory instead.
     For helpful instructions, please see:
     https://6.docs.plone.org/volto/developer-guidelines/contributing.html#create-a-pull-request
-->

<!-- towncrier release notes start -->

## [Unreleased]

- Bump pnpm from 10.20.0 to 12.30.1 [fosten]
- Bump python_require to >= 3.11 in setup.py, bump PYTHON_VERSION to 3.13 in workflow [fosten]
- Pin volto-rss-provider to 2.0.0 and rss_provider to 1.1.0 [fosten]
- Fix Plone namespace package handling [fosten]
- Unpin plone.autoinclude [fosten]
- Bump node from 24 to 26 [fosten]
- Pin @react-spectrum/utils to prevent React Aria dependency drift in Volto snapshots [fosten]
- Replace @collective/volto-form-block, collective.volto.formsupport with @plone/volto-form-block, plone.formblock, collective.volto.otp [fosten]
- Remove pnpm-lock.yaml from .gitignore to resolve ButtonsWidget and AlignWidget snapshots mismatch in GHA [fosten]
- Remove volto-form-block@3.17.1.patch [fosten]
- Add envar FARMOS_API_SCOPE to stacks [fosten]
- Add no-frozen-lockfile flag to pnpm install [fosten]
- Patch volto-form-block to fix the anonymous export in fieldSchema.js [fosten]
- Bump Volto from 19.0.0-alpha.9 to 19.9.0 [fosten]
- Bump Plone from 6.1.4 to 6.2.4 [fosten]
- Bump node from 22 to 24 [fosten]

## [2.2.0] (2026-02-13)

- Release 2.2.0 [fosten]
- Bump Plone from 6.1.1 to 6.1.4 [fosten]
- Add `.mxdev_cache` to .gitignore in backend [fosten]
- Update pre-commit version and README.md [fosten]
- Add footer links to CHANGELOG.md [fosten]
- Move dependabot.yml to .github folder [fosten]
- Add volto-authomatic, pas.plugins.oidc, pas.plugins.keycloakgroups [fosten]
- Remove duplicate gzip middleware declarations [fosten]
- Change volto-rss-provider to @plone-collective/volto-rss-provider [fosten]
- Bump Volto from 18.10.1 to 19.0.0-alpha.9 [fosten]

## [2.1.0] (2024-03-30)

- Update CHANGELOG.md [fosten]
- Bump package.json versions to 2.1.0 [fosten]
- Bump Plone from 6.1.0 to 6.1.1 [fosten]
- Bump Volto from 18.0.0 to 18.10.1 [fosten]
- Set python_requires to >=3.10 [fosten]
- Switch from z3c.autoinclude.plugin to plone.autoinclude.plugin [fosten]
- Bump Plone from 6.0.13 to 6.1.0 [fosten]
- corepack signature verfication workaround [fosten]
- Change traefik.docker to traefik.swarm [fosten]

## [2.0.0] (2024-11-02)

- Rename traefik entrypoints [fosten]
- Bump Volto from 18.0.0-alpha.42 to 18.0.0 [fosten]
- Remove old browserlayer in new install profile [fosten]
- Add kitconcept.seo and enable for Image type [fosten]
- Update .eslintrc.js and storybook/main.js [fosten]
- Add config.resolve.fallback querystring to querystring-es3 [fosten]
- Add volto-rss-provider and rss_provider [fosten]
- Bump node from 18 to 22 [fosten]
- Refactor using cookieplone [fosten]

## [1.2.0] (2024-10-24)

- Update CHANGELOG.md [fosten]
- Remove ports [fosten]
- Add hashed pw var [fosten]
- Add volto-banner and eea.banner [fosten]
- Enable JS on 404 [fosten]
- Add volto-columns-block [fosten]
- Use en-us language variant [fosten]
- Bump Plone from 6.0.11.1 to 6.0.13 [fosten]
- Remove py38 and py39, add py312 [fosten]
- Add collective.honeypot [fosten]
- Bump Volto from 18.0.0-alpha.35 to 18.0.0-alpha.42 [fosten]

## [1.1.0] (2024-05-24)

- Add collective.volto.formsupport, volto-form-block, volto-subblocks [fosten]
- Upgrade Volto 18.0.0-alpha.32 [fosten]
- Add dependabot for automatic updates to Github Actions [fosten]
- Upgrade Plone 6.0.11.1 [fosten]

## [1.0.0] (2023-09-27)

- Add release stack [fosten]
- Add testing stack [fosten]
- Add docker-stack-deploy GHA [fosten]
- Add matomoSiteId, matomoUrlBase [fosten]
- Override favicon [fosten]
- Upgrade Volto 17.0.0-alpha23 [fosten]
- Bump node from 16 to 18 [fosten]
- checksumBehavior: update [fosten]
- Upgrade to 6.0.6/16.21.3 [fosten]
- Use mrs.developer [fosten]

## [0.2.0] (2023-06-28)

- CSS Colors [fosten]
- Add hover effect to teasers [fosten]
- Change logo, footer, header [fosten]

## [0.1.0] (2023-02-13)

- Initial version [fosten]

[Unreleased]: https://github.com/Fosten/plone-mountain-site/compare/2.2.0...main
[2.2.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/2.2.0
[2.1.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/2.1.0
[2.0.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/2.0.0
[1.2.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/1.2.0
[1.1.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/1.1.0
[1.0.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/1.0.0
[0.2.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/0.2.0
[0.1.0]: https://github.com/Fosten/plone-mountain-site/releases/tag/0.1.0
[fosten]: https://github.com/Fosten

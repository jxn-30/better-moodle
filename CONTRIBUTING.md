# Contributing to Better-Moodle

Thanks for reading this contribution guide! 😊

> [!NOTE]
> This guide is currently still work in progress. Expect changes, especially clarifications to appear here in the future.

> [!TIP]
> Anything unclear? Feel free to ask [@jxn-30](https://github.com/jxn-30) for clarification!

- [Development](#development)
    - [Contribution Workflow](#contribution-workflow)
    - [Bundling](#bundling)
    - [Testing](#testing)
    - [Pre-Commit](#pre-commit)
    - [Commit messages](#commit-messages)
    - [Pull-Requests](#pull-requests)
    - [Changelog](#changelog)
    - [How-Tos](#how-tos)
        - [Adding a new `FeatureGroup`](#adding-a-new-featuregroup)
        - [Supporting a new moodle instance][#new-config]
    - [Calendars](#calendars)
        - [Semesterzeiten](#semesterzeiten)
        - [Events](#events)
- [Architecture Overview](#architecture-overview)
    - [`FeatureGroup`](#featuregroup)
    - [`Feature`](#feature)
    - [Build Pipeline](#build-pipeline)
    - [i18n](#i18n)

## Looking for a place to start?

Check out issues labeled [`good first issue`](https://github.com/jxn-30/better-moodle/issues?q=is%3Aopen+label%3A%22good+first+issue%22) for beginner-friendly tasks.
These are specifically selected for new contributors.

## Development

### Contribution Workflow

The basic contribution steps are:

1. clone the repository.
2. run `yarn install` to install all the dependencies.
    - you need to have [`Node.js`](https://nodejs.org/) (exact version specified in `.nvmrc` file) installed and enabled, see their respective documentation for more information.
    - you need to have [`yarn`](https://yarnpkg.com) (exact version specified in `packageManager` field in `package.json` file) installed and enabled, see their respective documentation for more information.
3. develop and test. See sections [Bundling](#bundling) and [Testing](#testing).
4. run `yarn run lint:fix` and `yarn run prettier:write` to lint and format. See section [Pre-Commit](#pre-commit).
    1. fix any warnings and errors reported by ESLint before pushing your commits
5. commit using [Conventional Commits][cc]. See section [Commit messages](#commit-messages) for more info.
6. create a Pull-Request.

### Bundling

In order to create a working userscript, the project needs to be bundled. If not existend, create a config for the target moodle instance in the `configs` folder, see [Supporting a new moodle instance][#new-config] for further information.

For bundling, simply run `yarn build <config>` where `<config>` is the name of your config file, without the `.json` file extension.
Afterwards you may copy the userscript into your clipboard to paste it into the editor of your userscript manager (On Linux systems using X11, this could for example be achieved by running `cat dist/better-moodle-<config>.user.js | xclip -selection c`, using Wayland by running `wl-copy < dist/better-moodle-<config>.user.js`).

If you want to lint and prettify the codebase before bundling, you can run `yarn ci <config>` instead. If new translations are used, ESLint will fail, you will have to run `yarn i18n:once` before to avoid this.

### Testing

We are working on providing automated testing. Proof-Of-Concept test have been done for source and built userscripts, however both are to be extended.
Please always make sure that Better-Moodle works on latest 3 to 4 versions of common browsers (Firefox and chromium based).
You may also want to test Better-Moodle on mobile devices if possible.

> [!IMPORTANT]
> Bundling will include polyfills to support the latest 4 versions of Firefox, Firefox Android, Chrome and Edge.
> Polyfills are put to a seperate file to debloat the userscript itself. This has some caveats, thoughts can be found in [#714](https://github.com/jxn-30/better-moodle/issues/714)

### Pre-Commit

The `package.json` of Better-Moodle includes scripts for formatting (`prettier:write`) and linting (`lint:fix`), the Better-Moodle repository also includes an up-to-date release of [Yarn](https://yarnpkg.com/) package manager.
Please run both scripts with yarn (`yarn run lint:fix` and `yarn run prettier:write`) before committing and also fix any warnings and issues reported by ESLint.

> [!NOTE]
> It is planned to include CI scripts that automatically report ESLint Warnings and Errors.
> Pull Requests that produce ESLint Warnings and Errors or where prettier would produce changes to the codebase will then not be merged until these are resolved.

### Commit messages

Better-Moodle uses [Conventional Commits][cc] in its latest version, which is `1.0.0` at the time of writing.
This ensures that [Release Please][rp] can generate the changelog.
Release Please introduces some additional features such as commit messages that allow to document multiple changes within a single commit.
Please review the docs of Release Please for more information on how to use them.

The use of the `Release-As`-Directive of Release Please is discouraged for use in Better-Moodle main repository.

### Pull-Requests

Your Pull Request should have a meaningful title as well as a content describing the changes introduced by this PR.
There currently is no Pull Request Template available for Better-Moodle.

### Changelog

Please do not manually edit the `CHANGELOG.md` file as the Changelog is generated by [Release Please][rp]

### How-Tos

#### Adding a new `FeatureGroup`

Each `FeatureGroup` needs a unique ID which will be used to identify the settings and the `Feature`s associated with it.
In this guide, the ID will be referenced with `<id>`.
`FeatureGroup`s SHOULD[^keyword] have explainative IDs (e.g. `navbarMarquee` for the `FeatureGroup` that contains features regarding a marquee in the navigation bar).

1. Create `src/features/<id>/index.ts` and call `FeatureGroup.register()`.
2. Create basic translations in `src/features/<id>/i18n/index.ts`. Export an object for each of the languages. Exports MUST[^keyword] satisfy the `FeatureGroupTranslation` type, defined in `#types/i18n`.
3. Add the `<id>` in `featureGroupOrder` array of `configs/_global.json`. The order in this array is the order used in the settings modal.
4. Import the translations in each language index file: `src/i18n/<lang>/index.ts`.

#### Supporting a new moodle instance

Better-Moodle is built using config files. For each moodle instance, one config file is required, defining attributes such as the URL of the moodle instance and features included in the Better-Moodle build.

Existing config files such as [`/configs/uzl.json`][config-uzl] and [`/configs/cau.json`][config-cau] will give an idea on how configs look in general.

Please see the [`configs/_config.d.ts`][config-types] file for reference on how configs need to be defined. Out of these Types, a JSON schema [`configs/_schema.json`][config-schema] is created, allowing IDEs to help creating a new config file.

### Calendars

Calendars MUST[^keyword] provide a link that returns an iCalendar ([RFC 5545](https://www.rfc-editor.org/rfc/rfc5545.txt)) string.

#### Semesterzeiten

Every event MUST[^keyword] have the following attributes set:

- `DTSTART`, type `DATE`
- `DTEND`, type `DATE`
- `DESCRIPTION` with the following format, where
    - `<type>` identifies the type of event to e.g. toggle all lecutre periods at once. Public holiday values of `<type>` MUST[^keyword] start with `holiday-`.
    - `<color>` is a [Bootstrap theme color](https://getbootstrap.com/docs/4.6/getting-started/theming/#theme-colors).
    - `<lang>` is a valid language identifier for the moodle instance and `<name>` the translation in this language. Each language MUST[^keyword] get its own line.

```md
@type:<type>
@color:<color>
@name:<lang>:<name>
```

If the event marks a semester, `<type>` is `semester` and the `@color` line may be omitted.

#### Events

TBD

## Architecture Overview

Better-Moodle V2 is built around two core abstractions:

### `FeatureGroup`

A `FeatureGroup` (`src/_lib/FeatureGroup.tsx`) bundles related features into a settings fieldset.
Each group lives in its own directory under `src/features/`.
[How-To: Adding a new `FeatureGroup`](#adding-a-new-featuregroup) explains on how to create a new `FeatureGroup`

### `Feature`

A `Feature` (`src/_lib/Feature.tsx`) is an individual behavior within a `FeatureGroup`.
Features can define their own related settings.
Features declare `loadPrerequisites` to control when their `onload` callback runs:

- `null` / inherit from group: waits for DOM + Moodle's `M` object
- `'dom-ready'`: waits for DOM only
- `'immediate'`: runs at `document-start`

### Build Pipeline

Better-Moodle is built using [vite](https://vite.dev), extended by a number of plugins.
Source is bundled and transformed using default vite tooling (esbuild + rollup for vite@7, oxc + rolldown for vite@8).
Additional custom plugins ensure that only required translations are included in the final userscript and polyfills are generated and provided by an extra file, included via a `@require`-rule in the userscript header.
Further Dead-Code-Elimination is done using [terser](https://terser.org/), during the build process.
Before finalizing the built userscript, it is transformed using [prettier](https://prettier.io/) and [eslint](https://eslint.org/) to ensure maximum readability and satisfy the ESLint config used within Tampermonkey editor.

The build-system is provided as-is and developers should not need to focus on it or understand it for contributions regarding userscript content.

### i18n

Translations live in `src/i18n/<lang>/index.ts`.
For better readability, translations are split up in several files.
Run `yarn i18n:once` to regenerate type definitions after adding new keys.

[cc]: https://www.conventionalcommits.org/
[rp]: https://github.com/googleapis/release-please/
[#new-config]: #supporting-a-new-moodle-instance
[config-types]: ./configs/_config.d.ts
[config-schema]: ./configs/_schema.json
[config-uzl]: ./configs/uzl.json
[config-cau]: ./configs/cau.json

[^keyword]: The key words `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, `SHOULD`, `SHOULD NOT`, `RECOMMENDED`, `MAY`, and `OPTIONAL` in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

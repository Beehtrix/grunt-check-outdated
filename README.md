# grunt-check-outdated #

check for outdated dependencies  
This plugin is a grunt wrapper for [check-outdated](https://www.npmjs.com/package/check-outdated)

[![npm version](https://img.shields.io/npm/v/grunt-check-outdated?color=blue)](https://www.npmjs.com/package/grunt-check-outdated)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![jsdoc](https://img.shields.io/static/v1?label=jsdoc&message=%20api%20&color=blue)](https://jsdoc.app/)
[![Built with Grunt](https://cdn.gruntjs.com/builtwith.svg)](https://gruntjs.com/)
![Build & Test](https://github.com/db-developer/grunt-check-outdated/actions/workflows/ci.yml/badge.svg)
[![codecov](https://codecov.io/gh/db-developer/grunt-check-outdated/branch/master/graph/badge.svg)](https://codecov.io/gh/db-developer/grunt-check-outdated)

[\[BOTTOM\]](#versioning) • [\[AGENTS\]](AGENTS.md) • [\[AI\]](AI.md) • [\[API\]](docs/api.index.md) • [\[CHANGELOG\]](CHANGELOG.md) • [\[LICENSE\]](LICENSE)

## content ##

- [Requirements](#requirements)

- Usage (see further down this page)
  - [Getting started guide](#getting-started)
  - [Usage and examples](#usage)

- [Versioning](#versioning)

- Developers
  - [Testing grunt-check-outdated](docs/grunt.md#testing)
  - [Code coverage of tests for grunt-check-outdated](docs/grunt.md#code-coverage)
  - [Build grunt-check-outdated from scratch](docs/grunt.md#building)
  - [NPM integration of grunt-check-outdated](docs/grunt.md#npm_integration)
  - [Frameworks used for testing, building, etc.](docs/frameworks.md)
  - [API of package grunt-check-outdated](docs/api.index.md)

[Changelog](CHANGELOG.md)

## requirements ##

- **Node.js `>= 24`** — the value of `engines.node` in `package.json`. The plugin is tested on
  Node.js 24; older versions are not supported since 2.0.0 (see [CHANGELOG.md](CHANGELOG.md)).
- **Grunt** — the plugin is a Grunt multi-task loaded with `grunt.loadNpmTasks()`, so the consuming
  project runs it through Grunt 1.x or later on Node.js 24.

## getting started ##

This guide assumes, that you are familiar with the use of
[npm](https://npmjs.com "Homepage of npm") and
[grunt](https://gruntjs.com "Homepage of grunt").  
The plugin can be installed by the following command:

<code>npm install grunt-check-outdated --save-dev</code>

Once installed, the plugin may be loaded from within your gruntfile:

<code>grunt.loadNpmTasks( "grunt-check-outdated" );</code>

Setup the task configuration as described below (see usage) and run the task:

<code>grunt check_outdated</code>

Of cause, the task can be integrated into any complex build process.

## usage ##

The following examples assume that the grunt plugin 'load-grunt-config' is used.
Alternatively, the code can of course be integrated into the 'Gruntfile.js' file.  

For a better understanding of 'checkoutdated' options, pls. visit
[check-outdated](https://www.npmjs.com/package/check-outdated)  

Options hidden by a comment show default values.

```javascript
// file check_outdated.js
module.exports = function ( grunt, options ) {
  return {
    always: {                                   // this is a grunt multitask, so define a target.
      options: {
        // cwd:           process.cwd(),        // set a working directory - defaults to process.cwd()
        // dryrun:        false,                // dry run - do nothing just print out the cmd line
        // quiet          false,                // ... shut up! (no good idea if task fails)
        /* node: {                              // node options
          exec:           {string},             // set your node executable - defaults to: process.execPath
          opts:           {Array<string>}       // array of node options
        }, */
        checkoutdated: {                        // mirrors options of [check-outdated](https://www.npmjs.com/package/check-outdated)
          ignore: {
            // prereleases:     false,          // --ignore-pre-releases
                                                //   Don't recommend to update to the latest version, if it contains a hyphen
            // devdependencies: false,          // --ignore-dev-dependencies
                                                //   Do not warn if devDependencies are outdated.
            packages:           [ "webpack" ]   // --ignore-packages
          },                                    //   Ignore the listed packages, even if they are outdated.
          columns:              [               // --columns
                                  "name" ,      //   Defines which columns should be shown in which order.
                                  "current",    //   [Available columns](https://www.npmjs.com/package/check-outdated#available-columns)
                                  "wanted",
                                  "latest"
                                ],
          // opts:              {Array<string>} //  grunt-plugin specific: In case check-outdated is newer than
                                                //  grunt-check-outdated, you may manually add new options to this
                                                //  array. The arrays contents are appended to the end of the call,
                                                //  created by this plugin (which can be verified using --dryrun)
          // depth:             false,          //  --depth <n> Max depth for checking dependency tree
          // global:            false           //  --global Check packages in the global install prefix
        }
      }
    }
  };
};
```

## versioning ##

**Public interface.** The public interface is the Grunt multi-task `check_outdated`, its options
and their defaults, the options the task passes on to `check-outdated`, the error behaviour of the
task, and the supported Node.js and Grunt versions. That means:

- the task name `check_outdated` and the configuration layout shown under [usage](#usage),
- every documented option (`cwd`, `dryrun`, `quiet`, `node.exec`, `node.opts` and the
  `checkoutdated` block, including `ignore`, `columns`, `opts`, `depth` and `global`),
- the documented default values, and
- the exit status of the task when `check-outdated` reports outdated dependencies.

**Not part of the public interface.** Anything in `src/lib/` is internal and may change in any
release. The output of `check-outdated` itself is owned by that package, not by this plugin, and
its format can change without a major release of this plugin.

**What a change means.**

- **Major:** a breaking change to the public interface, such as removing or renaming the task or an
  option, changing a default that consumers rely on, changing the error behaviour, or dropping a
  supported Node.js or Grunt version.
- **Minor:** a new backward-compatible option or capability.
- **Patch:** a backward-compatible fix that changes no option, no default and no error behaviour,
  plus documentation and internal changes.

[\[TOP\]](#grunt-check-outdated) • [\[AGENTS\]](AGENTS.md) • [\[AI\]](AI.md) • [\[API\]](docs/api.index.md) • [\[CHANGELOG\]](CHANGELOG.md) • [\[LICENSE\]](LICENSE)

<!-- markdownlint-configure-file { "MD033": { "allowed_elements": [ "code" ] } } -->

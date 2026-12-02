# wavedrom/wavedrom

## Metadata
- Stars: 3531
- Forks: 425
- Primary language: JavaScript
- Default branch: trunk
- Latest release: v2.1.2 (2019-05-28) — GitHub marks this as "Latest"; package.json is at version 3.10.0 and the last commit on trunk is "3.10.0" (2026-11-30)
- License: MIT License
- Homepage: https://wavedrom.com
- Created: 2014-05-05
- Last pushed: 2026-11-30T04:01:35Z
- Fetched: 2026-12-02
- Final URL: https://github.com/wavedrom/wavedrom

## Description
:ocean: Digital timing diagram rendering engine

## README
[![CI](https://github.com/wavedrom/wavedrom/actions/workflows/ci.yml/badge.svg)](https://github.com/wavedrom/wavedrom/actions/workflows/ci.yml)
[![NPM version](https://img.shields.io/npm/v/wavedrom.svg)](https://www.npmjs.org/package/wavedrom)
<span class="badge-paypal"><a href="https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=J6WR5E7TJGSY2&lc=US&item_name=WaveDrom&item_number=github&currency_code=USD&bn=PP%2dDonationsBF%3abtn_donate_SM%2egif%3aNonHosted" title="Donate to this project using Paypal"><img src="https://img.shields.io/badge/paypal-donate-yellow.svg" alt="PayPal donate button" /></a></span>
[![Coverage Status](https://coveralls.io/repos/github/wavedrom/wavedrom/badge.svg?branch=trunk)](https://coveralls.io/github/wavedrom/wavedrom?branch=trunk)

<!-- [![Dependency Status](https://david-dm.org/wavedrom/wavedrom.svg)](https://david-dm.org/wavedrom/wavedrom) -->
<!-- [![Analytics](https://ga-beacon.appspot.com/UA-21660728-4/wavedrom/readme)](http://wavedrom.com) -->

[EDITOR](http://wavedrom.com/editor.html) | [TUTORIAL](http://wavedrom.com/tutorial.html)

## Introduction

**WaveDrom** is a Free and Open Source online digital timing diagram (waveform) rendering engine that uses javascript, HTML5 and SVG to convert a [WaveJSON](https://github.com/wavedrom/schema/blob/master/WaveJSON.md) input text description into SVG vector graphics.

WaveJSON is an application of the [JSON](http://json.org/) format. The purpose of WaveJSON is to provide a compact exchange format for digital timing diagrams utilized by digital HW / IC engineers.

The engine is using [WaveDromSkin](unpacked/README.md) skin mechanism to render a complete picture.

## Server

svg.wavedrom.com

```
![Alt](https://svg.wavedrom.com/github/<USER>/<REPO>/<BRANCH>/<PATH>/<FILENAME>.json5)
```

```md
![signal step4](https://svg.wavedrom.com/github/wavedrom/wavedrom/trunk/test/signal-step4.json5)
```

![signal step4](https://svg.wavedrom.com/github/wavedrom/wavedrom/trunk/test/signal-step4.json5)


```md
![reg vl](https://svg.wavedrom.com/github/wavedrom/wavedrom/trunk/test/reg-vl.json5)
```

![reg vl](https://svg.wavedrom.com/github/wavedrom/wavedrom/trunk/test/reg-vl.json5)

```
<img src="https://svg.wavedrom.com/{WAVEDROM SOURCE}/>
```

```html
<img src="https://svg.wavedrom.com/{signal:[{name:'clk',wave:'p......'},{name:'bus',wave:'x.34.5x',data:'head body tail'},{name:'wire',wave:'0.1..0.'}]}"/>
```

<img src="https://svg.wavedrom.com/{signal:[{name:'clk',wave:'p......'},{name:'bus',wave:'x.34.5x',data:'head body tail'},{name:'wire',wave:'0.1..0.'}]}"/>

## CLI

**WaveDrom** can be used from the command line to generate SVG files from JSON5 source.

### Run with npx

```bash
npx wavedrom --input source.json5 > output.svg
```

### Global Installation

```bash
npm install -g wavedrom
wavedrom --input source.json5 --indent 2 > output.svg
```

### Options

*   `-i`, `--input <path>`: (Required) Path to the WaveJSON source file.
*   `-t`, `--indent <number>`: Text indent in the output SVG.
*   `-h`, `--help`: Show help message.

### Export to PNG

To export a waveform to PNG, you can use the `@resvg/resvg-js-cli` tool:

```bash
npx wavedrom -i source.json5 | npx @resvg/resvg-js-cli - output.png
```

## Web usage

**WaveDrom** timing diagrams can be embedded into the web pages, blogs, and wikis to be rendered by the most of modern browsers.

### Skins & Light / Dark Themes

Set `config.skin` inside WaveJSON to switch between light and dark themes across all three diagram modes (`signal`, `reg`, and `assign`):

```json5
{
  signal: [
    { name: 'clk',  wave: 'p......' },
    { name: 'bus',  wave: 'x.34.5x', data: 'head body tail' },
    { name: 'wire', wave: '0.1..0.' }
  ],
  config: { skin: 'dark' }
}
```

Available skins for `signal` diagrams: `default`, `dark`, `narrow`, `narrower`, `narrowerer`, `lowkey`.
Register (`reg`) and logic schematic (`assign`) diagrams support `default` (light) and `dark`.

When rendering `signal` diagrams in the browser, load the matching skin script alongside `wavedrom.min.js`:

```html
<script src="https://cdn.jsdelivr.net/npm/wavedrom@3/skins/default.js"></script>
<script src="https://cdn.jsdelivr.net/npm/wavedrom@3/skins/dark.js"></script>
<script src="https://cdn.jsdelivr.net/npm/wavedrom@3/wavedrom.min.js"></script>
```

### HTML pages

There are three steps to insert **WaveDrom** diagrams directly into your page:

1) Put the following line into your HTML page ```<header>``` or ```<body>```:

From a CDN (jsDelivr):

```html
<script src="https://cdn.jsdelivr.net/npm/wavedrom@3/wavedrom.min.js" type="text/javascript"></script>
```

or (unpkg):

```html
<script src="https://unpkg.com/wavedrom@3/wavedrom.min.js" type="text/javascript"></script>
```

2) Set the ``onload`` event for the HTML body.

```html
<body onload="WaveDrom.ProcessAll()">
```

3) Insert [WaveJSON](https://github.com/wavedrom/schema/blob/master/WaveJSON.md) source inside HTML ``<body>`` wrapped with the ``<script>`` tag:

```html
<script type="WaveDrom">
{ signal : [
  { name: "clk",  wave: "p......" },
  { name: "bus",  wave: "x.34.5x",   data: "head body tail" },
  { name: "wire", wave: "0.1..0." },
]}
</script>
```

The script will find all ``<script type="WaveDrom">`` instances and insert a timing diagram at that point.


 * [jsbin](http://jsbin.com/uderuw/17)
 * [jsfiddle](http://jsfiddle.net/H7nBn/25)


### impress.js

(http://wavedrom.com/impress.html)


### Blogs & Wikis

ObservableHQ examples: (https://observablehq.com/collection/@drom/wavedrom)

Blogger integration: (http://wavedrom.blogspot.com/2011/08/wavedrom-digital-timing-diagram-in-your.html)

MediaWiki integration: (https://github.com/Martoni/mediawiki_wavedrom)

## Editor

[WaveDromEditor](http://wavedrom.com/editor.html)
is an online real-time editor of digital timing diagrams based on the **WaveDrom** engine and **WaveJSON** format.

## Standalone WaveDromEditor

### Windows
1. Download latest `wavedrom-editor-v2.4.2-win-{ia32|x64}.zip` release from here: [releases](https://github.com/wavedrom/wavedrom.github.io/releases)
2. Unzip it into a working directory.
3. Run the editor: `wavedrom-editor.exe`

### Linux
1. Download the latest `wavedrom-editor-v2.4.2-linux-{ia32|x64}.tar.gz` release from here: [releases](https://github.com/wavedrom/wavedrom.github.io/releases)
2. unzip-untar the package: `tar -xvzf wavedrom-editor-v2.3.2-linux-x64.tar.gz`
3. Run the editor: `./WaveDromEditor/linux64/wavedrom-editor`

## OS X
1. Download the latest `wavedrom-editor-v2.4.2-osx-x64.zip` release from here: [releases](https://github.com/wavedrom/wavedrom.github.io/releases)
2. Unzip
3. Run

## Community

Please use the [WaveDrom user group](http://groups.google.com/group/wavedrom) for discussions, questions, ideas, or whatever.

## Contributing

[Contributing](./.github/CONTRIBUTING.md)

## License

See [LICENSE](https://github.com/wavedrom/wavedrom/blob/trunk/LICENSE).

## Docs

### .github/CONTRIBUTING.md
# Contributing to WaveDrom

We'd love for you to contribute to our source code and to make WaveDrom even better than it is today!

## Issues

Found a bug? have idea? question? need some feature? => Open an issue here: https://github.com/wavedrom/wavedrom/issues

## Code contributions:

Before contributing code, make sure that:

  * it addresses one of the specific Issues filed (see Issues).
  * for bugfixes: provide test with the fix
  * for performance fixes: provide meaningful benchmark with the fix
  * for new features: make sure there is enough interest in the feature (tracked by Issue)

## Spell checks, documentation, tests and benchmarks are always welcome!

This project adheres to [No Code of Conduct](https://github.com/domgetter/NCoC).  We are all adults.  We accept anyone's contributions.  Nothing else matters.

### package.json
{
  "name": "wavedrom",
  "version": "3.10.0",
  "description": "Digital timing diagram in your browser",
  "homepage": "http://wavedrom.com",
  "author": "alex.drom@gmail.com",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/wavedrom/wavedrom.git"
  },
  "bugs": {
    "url": "https://github.com/wavedrom/wavedrom/issues"
  },
  "main": "./lib",
  "bin": {
    "wavedrom": "bin/cli.js"
  },
  "exports": {
    ".": "./lib/index.js",
    "./package.json": "./package.json",
    "./skins/*": "./skins/*"
  },
  "unpkg": "wavedrom.unpkg.min.js",
  "jsdelivr": "wavedrom.unpkg.min.js",
  "files": [
    "bin/cli.js",
    "wavedrom.js",
    "wavedrom.min.js",
    "wavedrom.unpkg.js",
    "wavedrom.unpkg.min.js",
    "LICENSE",
    "lib/**",
    "skins/**"
  ],
  "scripts": {
    "test": "npm run eslint && npm run c8",
    "eslint": "eslint lib bin",
    "c8": "c8 -r=lcov -r=text mocha test",
    "dist": "esbuild ./lib/wave-drom.js --bundle --format=iife --outfile=wavedrom.js",
    "watch.dist": "esbuild ./lib/wave-drom.js --bundle --format=iife --outfile=wavedrom.js --watch",
    "dist.min": "node -e \"const banner = require('child_process').execSync('node ./bin/header.js < /dev/null').toString(); require('child_process').execSync('esbuild ./lib/wave-drom.js --bundle --format=iife --minify --outfile=wavedrom.min.js --banner:js=\\\"' + banner.trim() + '\\\"')\"",
    "unpkg": "node ./bin/unpkg.js",
    "unpkg.min": "node ./bin/unpkg.js --minify",
    "prepare": "npm run test && npm run dist && npm run dist.min && npm run unpkg && npm run unpkg.min",
    "clean": "node -e \"const fs = require('fs'); ['wavedrom.js', 'coverage', '.nyc_output'].forEach(p => fs.rmSync(p, { recursive: true, force: true })); fs.readdirSync('.').forEach(f => { if (f.startsWith('wavedrom.') && f.endsWith('.js')) { fs.rmSync(f, { force: true }); } })\"",
    "skins": "node -e \"['default', 'narrow', 'dark', 'lowkey', 'narrower', 'narrowerer'].forEach(S => require('child_process').execSync('node bin/svg2js.js -i unpacked/skins/' + S + '.svg > skins/' + S + '.js'))\""
  },
  "keywords": [
    "waveform",
    "verilog",
    "RTL"
  ],
  "engines": {
    "node": ">=20"
  },
  "devDependencies": {
    "@drom/eslint-config": "1.0.0",
    "c8": "12.0.0",
    "chai": "6.3.0",
    "esbuild": "0.28.2",
    "eslint": "9.39.4",
    "mocha": "12.0.3"
  },
  "dependencies": {
    "bit-field": "^1.12.0",
    "json5": "^2.2.3",
    "logidrom": "^1.3.0",
    "onml": "^2.3.0",
    "tspan": "^0.4.0"
  }
}

### unpacked/README.md
## WaveDrom Skin

WaveDrom rendering engine uses SVG template (skin) to create output diagram.
Effectively the skin contains building blocks (bricks) of different parts of waveform graphics.
Each brick is an SVG group with unique id. WaveDrom engine will include template into
every diagram picture and build picture referencing to elements with specific ids.

[default.svg](https://github.com/drom/wavedrom/blob/master/unpacked/skins/default.svg)

### Drawing the skin

User can define own skin in order to change expression properties of resulted timing diagram.
[http://inkscape.org/ Inkscape] editor can be used to draw the skin.

See 
[default.svg](https://github.com/drom/wavedrom/blob/master/unpacked/skins/default.svg) and
[narrow.svg](https://github.com/drom/wavedrom/blob/master/unpacked/skins/narrow.svg)
source for example.

### Packing the skin

The source skin SVG need to be converted by
[bin/svg2js.js](https://github.com/drom/wavedrom/blob/master/bin/svg2js.js)
script in order to be used by WaveDrom.

The resulted JSON file much smaller in size and has meta-information needed for WaveDrom to work.

See the example of packed skin:
[default.js](https://github.com/drom/wavedrom/blob/master/skins/default.js)
[narrow.js](https://github.com/drom/wavedrom/blob/master/skins/narrow.js)

## Top-level structure
- `.github/` — CONTRIBUTING.md, FUNDING.yml, issue/PR templates, CI workflows (boilerplate)
- `bin/` — `cli.js` (the `wavedrom` command), `header.js`, `svg2js.js` (converts skin SVGs to JS), `unpkg.js` (CDN bundle build)
- `lib/` — rendering engine source (e.g. `arcs.js`, `gen-wave-brick.js`, `eva.js`, `char-width.json`, `editor-refresh.js`)
- `skins/` — generated skin scripts: `default.js`, `dark.js`, `lowkey.js`, `narrow.js`, `narrower.js`, `narrowerer.js`, plus `width.html`
- `unpacked/` — skin SVG sources (`skins/`), `README.md` explaining the skin mechanism, `svg2json.pl`
- `test/` — mocha tests and WaveJSON samples (`signal-*.json5`, `reg-*.json5`, `assign.json5`, `test-*.html`)
- `vue/` — `WaveDrom.vue` Vue component
- `package.json`, `eslint.config.js`, `LICENSE`, `README.md`, `.gitignore`

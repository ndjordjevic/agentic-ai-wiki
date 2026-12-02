# d2lang.com

## Fetch log
- Inbox URL: https://d2lang.com/
- Final URL: https://d2lang.com/ (no redirect)
- Fetched: 2026-12-02
- Pages: 13
- Mode: standard
- Companion: github.com/d2lang/d2 (linked from the landing page and D2 Tour intro) captured at raw/github/d2lang-d2.md

## llms.txt — https://d2lang.com/llms.txt
# D2 Documentation

> D2 is a modern DSL that turns text to diagrams.

[Read the full D2 documentation in one file](https://d2lang.com/llms-full.txt).

## Table of Contents

- [D2 Tour](https://d2lang.com/tour/intro.md): **D2** is a diagram scripting language that turns text to diagrams. It stands for **Declarative Diagramming**. Declarative, as in, you describe wha...
- [Hello World](https://d2lang.com/tour/hello-world.md): hello world (SVG)
- [Animation](https://d2lang.com/tour/animation.md): Use `style.animated` to animate a shape or connection on a single board. To show a sequence, use `animate-interval` to play boards in order. Set...
- [Annotations](https://d2lang.com/tour/annotations.md): An `annotation` draws a pen mark and a note over a shape or a connection. It never changes the layout. With animation, marks are drawn and erased a...
- [D2 Oracle](https://d2lang.com/tour/api.md): D2 has an API built on top of its AST for **programmatically creating diagrams in Go**. This package is `d2/d2oracle`.
- [Autoformat](https://d2lang.com/tour/auto-formatter.md): Running `d2 file.d2` reads the diagram source and writes `file.svg`.
- [Cheat Sheet](https://d2lang.com/tour/cheat-sheet.md): Click the preview to download the PDF.
- [Classes](https://d2lang.com/tour/classes.md): Classes let you aggregate attributes and reuse them.
- [Comments](https://d2lang.com/tour/comments.md): D2 has line comments and block comments.
- [Getting help & community](https://d2lang.com/tour/community.md): - We have a Discord channel here, https://discord.gg/NF6X8K4eDq. If you have a question or need help, you'll find responses quickest through this c...
- [Export formats](https://d2lang.com/tour/composition-formats.md): Since a diagram composed of multiple boards can't be represented as a single image, the export options are different.
- [Intro to Composition](https://d2lang.com/tour/composition.md): D2 has built-in mechanisms for you to compose multiple boards into one diagram.
- [Connections](https://d2lang.com/tour/connections.md): Connections define relationships between shapes.
- [Containers](https://d2lang.com/tour/containers.md): containers 1 (SVG)
- [Imports](https://d2lang.com/tour/d2js-imports.md): If your diagram imports other D2 files, pass their paths and contents to `renderSVG()` in `fs`. Set `inputPath` to the file to render.
- [D2.js](https://d2lang.com/tour/d2js.md): D2.js bundles the D2 engine as WebAssembly for browsers and Node.js. In a browser, it renders diagrams locally in a worker. The D2 Playground uses ...
- [Dagre](https://d2lang.com/tour/dagre.md): **🔗 Gallery**
- [Design decisions](https://d2lang.com/tour/design.md): The following are design decisions that guide the development of D2. We've tried our best to avoid the mistakes of the past and take inspiration fr...
- [Dimensions](https://d2lang.com/tour/dimensions.md): You can specify the `width` and `height` of most shapes.
- [Editor Support](https://d2lang.com/tour/editor-support.md): D2 maintains extensions for VS Code and Vim.
- [ELK](https://d2lang.com/tour/elk.md): **🔗 Gallery**
- [A diagramming dev tool](https://d2lang.com/tour/experience.md): D2 is designed towards a single goal: **turn diagramming into a pleasant experience for engineers**. Plenty of tools can claim to do that for simpl...
- [Exports](https://d2lang.com/tour/exports.md): On the CLI, you may export `.d2` into * SVG * PNG * PDF * PPTX * WebM * GIF * MP4 * ASCII * Stdout
- [Overview](https://d2lang.com/tour/extensions.md): Officially developed and maintained by the creators of D2.
- [Frequently asked questions (FAQ)](https://d2lang.com/tour/faq.md): * General + How does this compare to Mermaid, Graphviz, PlantUML? + Is this designed for small diagrams or complex ones? + Does the D2 CLI collect ...
- [Fonts](https://d2lang.com/tour/fonts.md): D2 uses 4 font families:
- [Roadmap](https://d2lang.com/tour/future.md): D2's long-term goal is to significantly reduce the amount of time and effort it takes to create and maintain high-quality diagrams for every softwa...
- [Globs](https://d2lang.com/tour/globs.md): https://en.wikipedia.org/wiki/Glob_(programming)) :::
- [Grammar](https://d2lang.com/tour/grammar.md): Explore D2 syntax one rule at a time, with diagrams, examples, and the complete EBNF.
- [Grid Diagrams](https://d2lang.com/tour/grid-diagrams.md): Grid diagrams let you display objects in a structured grid.
- [Contributing](https://d2lang.com/tour/help.md): Contributions are welcome! Please see the full doc on contributing on D2's Github: https://github.com/d2lang/d2/blob/master/docs/CONTRIBUTING.md.
- [Icons](https://d2lang.com/tour/icons.md): Icons and images are an essential part of production-ready diagrams.
- [Template](https://d2lang.com/tour/imported-template.md): You make diagrams for external consulting clients. In order to appear professional, all diagrams must be contained within a template that your desi...
- [Overview](https://d2lang.com/tour/imports-use-cases.md): The following are examples of some popular use cases for imports. Fundamentally, D2 imports behave just like dependencies in other programming lang...
- [Syntax](https://d2lang.com/tour/imports.md): There are two ways to import. These two examples both have the same result:
- [Install](https://d2lang.com/tour/install.md): The recommended way to install is to run our install script, which will figure out the best way to install based on your machine. E.g. if D2 is ava...
- [Interactive](https://d2lang.com/tour/interactive.md): Tooltips are text that appear on hover. They serve two purposes: 1. Add secondary context. - You want to add a description to an object. It's not s...
- [Layers](https://d2lang.com/tour/layers.md): A "Layer" represents "a layer of abstraction". Each Layer starts off as a blank board, since you're representing different objects at every level o...
- [Overview](https://d2lang.com/tour/layouts.md): D2 supports using a variety of different layout engines. The choice of layout engines can significantly influence your overall diagram. Each layout...
- [Legend](https://d2lang.com/tour/legend.md): Use a special variable, `d2-legend`, to declare a legend.
- [Linking between boards](https://d2lang.com/tour/linking.md): We've introduced `link` before as a way to jump to external resources. They can also be used to create interactivity to jump to other boards. We'll...
- [CLI manual](https://d2lang.com/tour/man.md): This is the CLI manual for D2 v0.10.0. Run `man d2` to see the manual for your installed version.
- [MCP server](https://d2lang.com/tour/mcp.md): D2’s MCP server lets your AI client look up D2 syntax, check diagrams for errors, and render them in chat.
- [Model-view](https://d2lang.com/tour/model-view.md): A popular pattern defines your models once, and then reuses it across a number of different views.
- [Models](https://d2lang.com/tour/models.md): Let's say you want to define all models and relationships between models once, then display them in different ways.
- [Modular classes](https://d2lang.com/tour/modular-classes.md): This pattern mirrors web development, separating HTML and CSS.
- [Nested composition](https://d2lang.com/tour/nested-composition.md): Imports make large compositions much more manageable.
- [Obsidian plugin](https://d2lang.com/tour/obsidian.md): In **Settings → Community plugins → Browse**, search for **D2**, then install and enable it. The official plugin bundles D2.js and works offline on...
- [Overrides](https://d2lang.com/tour/overrides.md): If you redeclare a shape, the new declaration is merged with the previous declaration.
- [Positions](https://d2lang.com/tour/positions.md): In general, positioning is controlled entirely by the layout engine. It's one of the primary benefits of text-to-diagram that you don't have to man...
- [Scenarios](https://d2lang.com/tour/scenarios.md): A "Scenario" represents a different view of the base Layer.
- [Sequence Diagrams](https://d2lang.com/tour/sequence-diagrams.md): Sequence diagrams are created by setting `shape: sequence_diagram` on an object.
- [Shapes](https://d2lang.com/tour/shapes.md): You can declare shapes like so:
- [Sketch (Hand-drawn)](https://d2lang.com/tour/sketch.md): D2 can render diagrams to give the aesthetic of a hand-drawn sketch.
- [SQL Tables](https://d2lang.com/tour/sql-tables.md): You can easily diagram entity-relationship diagrams (ERDs) in D2 by using the `sql_table` shape. Here's a minimal example:
- [Steps](https://d2lang.com/tour/steps.md): Use steps to show a diagram at successive moments.
- [Strings](https://d2lang.com/tour/strings.md): You may have noticed by now that the examples thus far have not used any quotes. It's our goal for D2 to be easy to use and quotes tend to get in t...
- [Styles](https://d2lang.com/tour/style.md): If you'd like to customize the style of a shape, the following reserved keywords can be set under the `style` field.
- [TALA](https://d2lang.com/tour/tala.md): **🔗 Gallery**
- [Text](https://d2lang.com/tour/text.md): markdown (SVG)
- [Themes](https://d2lang.com/tour/themes.md): D2 comes with many themes that make your diagram look professional and ready to insert into blogs and wikis.
- [Troubleshooting](https://d2lang.com/tour/troubleshoot.md): * It won't compile a specific label or value * The text is rendered too wide/long * Connections look cluttered * Reserved keywords as regular keys ...
- [UML Classes](https://d2lang.com/tour/uml-classes.md): D2 fully supports UML Class diagrams. Here's a minimal example:
- [Variables & Substitutions](https://d2lang.com/tour/vars.md): `vars` is a special keyword that lets you define variables. These variables can be referenced with the substitution syntax: `${}`.
- [Version visualization](https://d2lang.com/tour/version-visualization.md): You want to understand how the schema of a system has evolved over time. As long as the diagram is modularized with imports, such a visualization i...
- [Vim plugin](https://d2lang.com/tour/vim.md): D2 has an official, creator-maintained plugin for Vim. You can use any plugin manager to include `d2lang/d2-vim`. For example:
- [VS Code extension](https://d2lang.com/tour/vscode.md): d2lang is the official D2 extension for VS Code. You can also install it from the command line.
- [D2 examples: Dagre layout](https://d2lang.com/examples/dagre.md): See /tour/dagre.
- [D2 examples: ELK layout](https://d2lang.com/examples/elk.md): See /tour/elk.
- [D2 examples](https://d2lang.com/examples/overview.md): Here you will find a collection of examples of diagrams produced by D2.
- [D2 examples: TALA layout](https://d2lang.com/examples/tala.md): See /tour/tala.
- [Donors](https://d2lang.com/donors.md): Thank you to the people and organizations supporting D2.
- [0.0.13](https://d2lang.com/releases/0.0.13.md): - Ability to export to PNG.
- [0.1.0](https://d2lang.com/releases/0.1.0.md): When we launched D2 to open-source 2 weeks ago, we left the sprint after it a completely blank slate. Because, while we do have long-term goals, we...
- [0.1.1](https://d2lang.com/releases/0.1.1.md): - The Windows release binary is now suffixed correctly with `.exe` #388
- [0.1.2](https://d2lang.com/releases/0.1.2.md): D2 now has an official playground site: https://play.d2lang.com. It loads and runs fast, works on all the major browsers and has been tested on des...
- [0.1.3](https://d2lang.com/releases/0.1.3.md): Many have asked how to get the diagram to look like the one on D2's cheat sheet. With this release, now you can! See https://d2lang.com/tour/themes...
- [0.1.4](https://d2lang.com/releases/0.1.4.md): This release introduces interactive diagrams. Namely, `tooltip` and `link` can now be set, which allows you to hover to see more or click to go to ...
- [0.1.5](https://d2lang.com/releases/0.1.5.md): - Crow foot notation has been added for arrowheads. See docs for more. #578. - Exported SVGs fit to screen on open. #601
- [0.1.6](https://d2lang.com/releases/0.1.6.md): Many meaningful quality of life improvements and bug fixes, along with a few small features. Overall, a stabilizing set of changes, while some huge...
- [0.10.0](https://d2lang.com/releases/0.10.0.md): AI is ripping. Finally got around to clearing out some long-standing issues, formalize a grammar (though it's still wip), fix a bunch of corner cas...
- [0.10.1](https://d2lang.com/releases/0.10.1.md): D2 adds annotations, animated scenarios, connection icons, linked-layer zooms, video export, sequence diagrams v2, TALA hierarchy layouts, image sh...
- [0.2.0](https://d2lang.com/releases/0.2.0.md): Here's what a D2 diagram looks like in 0.1 (left) vs 0.2 (right):
- [0.2.1](https://d2lang.com/releases/0.2.1.md): Dark mode support has landed! Thanks to https://github.com/vfosnar for such a substaintial first-time contribution to D2. Only one dark theme optio...
- [0.2.2](https://d2lang.com/releases/0.2.2.md): `style` keywords now apply at the root level, letting you style the diagram background and frame like so:
- [0.2.3](https://d2lang.com/releases/0.2.3.md): Diagrams that link between objects and the source they represent are much more integrated into your overall documentation than standalone diagrams....
- [0.2.4](https://d2lang.com/releases/0.2.4.md): ELK layout has been much improved by increasing node dimensions to make room for nice even padding around ports: elk
- [0.2.5](https://d2lang.com/releases/0.2.5.md): Customizations and layouts take a big leap forward with this release! Put together, these improvements make beautiful diagrams like these possible:
- [0.2.6](https://d2lang.com/releases/0.2.6.md): - `--center` flag centers the SVG in the containing viewbox. #1056 - Strikethrough in Markdown with `~~`. #1059
- [0.3.0](https://d2lang.com/releases/0.3.0.md): D2 0.3 is here!
- [0.4.0](https://d2lang.com/releases/0.4.0.md): Major updates in 0.4.0:
- [0.4.1](https://d2lang.com/releases/0.4.1.md): Multi-board D2 compositions now get 2 more useful formats to export to: PowerPoint and GIFs.
- [0.4.2](https://d2lang.com/releases/0.4.2.md): This release improves on the features introduced in 0.4, with `class` keyword now accepting multiple class values with an array, and grid diagrams ...
- [0.5.0](https://d2lang.com/releases/0.5.0.md): There are three important features that were in the initial design of D2 that have not been done and hold it back from 1.0: globs, imports, and var...
- [0.5.1](https://d2lang.com/releases/0.5.1.md): This is a hotfix to 0.5.0, imports weren't working on Windows.
- [0.6.0](https://d2lang.com/releases/0.6.0.md): D2 v0.6 introduces variable substitutions and globs. These two were the last of the features planned in the initial designs for D2, and v1 is now v...
- [0.6.1](https://d2lang.com/releases/0.6.1.md): The globs feature underwent a major rewrite and is now almost finalized.
- [0.6.2](https://d2lang.com/releases/0.6.2.md): D2 0.6.2 makes grid diagrams significantly more powerful. Namely, connections can now be made from grid elements to other grid elements. This enabl...
- [0.6.3](https://d2lang.com/releases/0.6.3.md): D2 0.6.3 allows you to make your own and customize existing D2 themes. Here's an example with some random color codes.
- [0.6.4](https://d2lang.com/releases/0.6.4.md): - `style.underline` works on connections #1836 - `none` is added as an accepted value for `fill-pattern`. Previously there was no way to cancel the...
- [0.6.5](https://d2lang.com/releases/0.6.5.md): D2 0.6.5 has a hotfix for 0.6.4 breaking plugin compatibility. Also includes 2 compiler fixes regarding substitutions/vars.
- [0.6.6](https://d2lang.com/releases/0.6.6.md): - Glob inverse filters are implemented (e.g. `*: {!&shape: circle; style.fill: red}` to turn all non-circles red) #2008 - Globs can be used in glob...
- [0.6.7](https://d2lang.com/releases/0.6.7.md): - Vars: Variable definitions can refer to other variables in the current scope #2052 - Composition: Imported boards can use underscores to referenc...
- [0.6.8](https://d2lang.com/releases/0.6.8.md): - Render: SVG files render in non-browser contexts (e.g. Inkscape, LaTeX) #2147
- [0.6.9](https://d2lang.com/releases/0.6.9.md): - Animations: `style.animated: true` is supported on shapes #2250 - Connections now support `link` #1955 - Vars: vars in markdown blocks are substi...
- [0.7.0](https://d2lang.com/releases/0.7.0.md): - Icons: - connections can include icons #12 - Syntax: - `suspend`/`unsuspend` to define models and instantiate them #2394 - Globs: - support for f...
- [0.7.1](https://d2lang.com/releases/0.7.1.md): - ASCII renders. Output `txt` for d2 to render diagrams as ASCII art #2572 - `cross` arrowhead shape is available #2190 - `style.underline` support...
- [0.8.2](https://d2lang.com/releases/0.8.2.md): - exports: gif exports work with `animate: true` keyword #2663
- [0.9.0](https://d2lang.com/releases/0.9.0.md): - TALA is now open source and bundled with D2, including the JavaScript/WASM package. Select it with `d2 --layout=tala`, `D2_LAYOUT=tala`, or...
- [Overview](https://d2lang.com/releases/intro.md): Version: 0.10.1 (released November 30, 2026)
- [Sponsor D2](https://d2lang.com/sponsor.md): Thank you to our donors for supporting D2.

## Landing page — https://d2lang.com/
Create beautiful diagrams in minutes. Simple syntax. Endlessly customizable. D2 is the fastest and easiest way to get a mental model from your head onto the screen, then make edits with your team.

1vars: {  
2 d2-config: {  
3 layout-engine: elk  
4 # Terminal theme code  
5 theme-id: 300  
6 }  
7}  
8network: {  
9 cell tower: {  
10 satellites: {  
11 shape: stored_data  
12 style.multiple: true  
13 }  
14  
15 transmitter  
16  
17 satellites -> transmitter: send  
18 satellites -> transmitter: send  
19 satellites -> transmitter: send  
20 }  
21  
22 online portal: {  
23 ui: {shape: hexagon}  
24 }  
25  
26 data processor: {  
27 storage: {  
28 shape: cylinder  
29 style.multiple: true  
30 }  
31 }  
32  
33 cell tower.transmitter -> data processor.storage: phone logs  
34}  
35  
36user: {  
37 shape: person  
38 width: 130  
39}  
40  
41user -> network.cell tower: make call  
42user -> network.online portal.ui: access {  
43 style.stroke-dash: 3  
44}  
45  
46api server -> network.online portal.ui: display  
47api server -> logs: persist  
48logs: {shape: page; style.multiple: true}  
49  
50network.data processor -> api server  

## Feature highlights

![Image 1: Production-ready themes](https://d2lang.com/assets/images/theme_overview-5af9e5be3f23b3546e285968ea4a0205.png)

Production-ready themes Themes by professional designers, each unique. Effortlessly ready for blogs, wikis, and presentations.

Sketch mode Our take on a beautiful, hand-drawn aesthetic.

Animations Loop through boards and animate changes between steps.

LaTeX Perfect for academic use and research papers.

Any language Make diagrams in English, Chinese, French, or even emojis, D2 supports almost all languages.

Code snippets Made for software diagrams. Syntax highlighted code right in the diagram.

![Image 2: Markdown](https://d2lang.com/assets/images/markdown-2-8baa18118d874e585130ec47a0d75a1c.png)

Markdown Include longform explanations with Markdown.

Tables Show structured data like SQL tables.

## More features

![Image 3: Local CLI icon](blob:http://localhost/e0d6553a9b6bdb4b3fb33c901f18a9cf)Local CLI Robust CLI with watch mode. Completely offline workflow.

![Image 4: Most major OS's icon](blob:http://localhost/de81d298396b08dd4f29b014b99ab4d8)Most major OS's MacOS, Linux, and Windows. D2 is included in many popular package managers like Homebrew and Winget.

![Image 5: VS Code and Vim icon](blob:http://localhost/439c12b36b2bbe96f1223ee984176ba6)VS Code and Vim Install d2lang for VS Code or the official D2 plugin for Vim.

![Image 6: Online playground icon](blob:http://localhost/3f835053a6c740323db0fe35e01ab586)Online playground Create and share diagrams quickly by going to our hosted Playground.

![Image 7: Containers icon](blob:http://localhost/0f34a8f72c45c1571b2ca5c54b219c44)Containers First-class support for containers (grouping shapes in other shapes).

![Image 8: Images and Icons icon](blob:http://localhost/19982bd9f7165c737b99415f457a2532)Images and Icons Import any image or icon online into your diagram

![Image 9: Multiple layout engines icon](blob:http://localhost/d849db404fd2639f4a82c870c7c47ab0)Multiple layout engines Choose from 3 layout engines that uniquely handle different types of diagrams.

![Image 10: Use any font icon](blob:http://localhost/8623aa0ff4b6bb7ff28dc5c207ad8723)Use any font To customize the font, simply pass in your own .ttf files.

![Image 11: Imports icon](blob:http://localhost/adee0412f28fa93c8ff22baca76c3a3d)Imports Modularize your diagrams like your code. Split models from views or dice it any way you want.

![Image 12: Variables icon](blob:http://localhost/de055a92e62e001c680216a586f6ea93)Variables Reuse values like colors, labels, and anything else for clean diagram code.

![Image 13: Globs icon](blob:http://localhost/f9dbff87b61218bb583eb8d6dfc6dc0e)Globs All the power of wildcard globs you're already familiar with.

![Image 14: Autoformat icon](blob:http://localhost/06f0f0d436992771a8c557df86b0302b)Autoformat Don't sweat style decisions like indentations and spacing, D2 has a built-in autoformatter.

![Image 15: Language API icon](blob:http://localhost/404b6fe79aeb7892e3a66f848d87b8f7)Language API Programmatically create diagrams by calling D2's language API.

![Image 16: Interactive tooltips and links icon](blob:http://localhost/2c7adcee17bcb9a56199ae06953c3aa0)Interactive tooltips and links Hover over shapes to learn more, or click through to another page.

![Image 17: Class shape icon](blob:http://localhost/c62f00f774790bed87a18967205ea978)Class shape UML Class diagrams are fully supported

![Image 18: Sequence diagrams icon](blob:http://localhost/0f4d1cd2a268f50714c22bd5bc442c06)Sequence diagrams Sequence diagrams are created by setting shape: sequence_diagram

![Image 19: Adaptive dark mode icon](blob:http://localhost/fb61088577d109dea00f8484e4eaee17)Adaptive dark mode Diagrams adjust color schemes to fit user preferences automatically, anywhere on the web.

![Image 20: Extensions icon](blob:http://localhost/afd125bd59d6b6f9e8f8e61a58432053)Extensions Explore official and community developed plugins and extensions

![Image 21: Exports icon](blob:http://localhost/45ab817ea7d3db8fec55ff44504ee0f9)Exports Export .d2 into SVG, PNG, PDF, PPTX, GIF, and ASCII.

![Image 22: Cheat sheet icon](blob:http://localhost/280987c8a5209941390031cbc98fdd00)Cheat sheet Download our handy one-pager D2 syntax cheat sheet

## Get involved

Chat on Discord Hangout, talk about diagrams, get help, give feedback and see early previews of what's coming next.Go to Discord

![Image 23: Chat on Discord icon](https://d2lang.com/assets/images/discord-2fa75747c1c96b94bc85f5941d2de2d7.svg)

Check out our blog Technical blog posts from the authors of D2 on a variety of topics from feature deep dives to how things were built.Go to blog

![Image 24: Check out our blog icon](https://d2lang.com/assets/images/blog-76066bdc21b72f04038fb6e6e2c34632.svg)

(Landing-page link blocks stripped by the reader; the raw HTML links to `https://github.com/d2lang/d2`.)

## Docs — https://d2lang.com/tour/intro/
(The docs are the "D2 Tour"; its table of contents is the llms.txt catalog above, markdown sources at `https://d2lang.com/tour/<page>.md`.)

# D2 Tour

> **D2** is a diagram scripting language that turns text to diagrams. It stands for
> **Declarative Diagramming**. Declarative, as in, you describe what you want diagrammed, it
> generates the image.

For example, download the CLI, create a file named `input.d2`, copy paste the following,
run this command, and you get the image below.

```sh
d2 --theme=300 --dark-theme=200 -l elk --pad 0 ./input.d2
```

[terminal theme (SVG)](https://d2lang.com/img/generated/terminal-theme.svg2)

```d2
vars: {
  d2-config: {
    layout-engine: elk
    # Terminal theme code
    theme-id: 300
  }
}
network: {
  cell tower: {
    satellites: {
      shape: stored_data
      style.multiple: true
    }

    transmitter

    satellites -> transmitter: send
    satellites -> transmitter: send
    satellites -> transmitter: send
  }

  online portal: {
    ui: {shape: hexagon}
  }

  data processor: {
    storage: {
      shape: cylinder
      style.multiple: true
    }
  }

  cell tower.transmitter -> data processor.storage: phone logs
}

user: {
  shape: person
  width: 130
}

user -> network.cell tower: make call
user -> network.online portal.ui: access {
  style.stroke-dash: 3
}

api server -> network.online portal.ui: display
api server -> logs: persist
logs: {shape: page; style.multiple: true}

network.data processor -> api server
```

## Using the CLI watch mode

![D2 CLI](https://d2lang.com/img/screenshots/cli.gif)

You can finish this tour in about 5-10 minutes, and at the end, there's a cheat sheet you
can download and refer to. If you want just the bare essentials, [Getting Started](https://d2lang.com/tour/hello-world/) takes
~2 mins.

:::info
The source code for D2 is hosted here:
[https://github.com/d2lang/d2](https://github.com/d2lang/d2).

The source code for these docs are here:
[https://github.com/d2lang/d2-docs](https://github.com/d2lang/d2-docs).
:::

:::info
For each D2 snippet, you can hover over it to open directly in the Playground and tinker.

There's some exceptions like snippets that use imports.
:::

## Install — https://d2lang.com/tour/install/
# Install

> The recommended way to install is to run our install script, which will figure out the
> best way to install based on your machine. E.g. if D2 is available through a package
> manager installed, it will use that package manager.

:::tip
There are more detailed install instructions for Mac, Windows, and Linux, using a variety of
methods, [here](https://github.com/d2lang/d2/blob/master/docs/INSTALL.md). This page
is an abridged version.
:::

## Install script

```shell
# With --dry-run the install script will print the commands it will use
# to install without actually installing so you know what it's going to do.
curl -fsSL https://d2lang.com/install.sh | sh -s -- --dry-run
# If things look good, install for real.
curl -fsSL https://d2lang.com/install.sh | sh -s --
```

Follow the instructions, if any. Test your installation was successful by running `d2
version`.

If you want to uninstall:

```shell
curl -fsSL https://d2lang.com/install.sh | sh -s -- --uninstall
```

For standalone releases from v0.8.2 onward, the installer checks the archive’s SHA-256
checksum before extracting it. To also verify that D2’s release workflow built the archive,
use `--verify-provenance`. This selects a standalone installation.

```shell
curl -fsSL https://d2lang.com/install.sh | sh -s -- --verify-provenance
```

To remove this installation, use `--method=standalone --uninstall`. [How verification works](https://github.com/d2lang/d2/blob/master/docs/INSTALL.md#security)

## Windows

On x64 Windows, download an MSI from the [D2 releases page](https://github.com/d2lang/d2/releases).

- **Just for your account (v0.10.0 and later).** Choose the file ending in
  `-windows-amd64-user.msi`. It installs in `%LOCALAPPDATA%\Programs\D2` without administrator rights.
- **For all users.** Choose the file ending in `-windows-amd64.msi`. It requires
  administrator rights and installs in `%ProgramFiles%\D2`.

When upgrading, choose the same installation scope as before. If both copies are installed,
Windows normally finds the all-users copy first on `PATH`, even when the per-user copy is newer.
Open a new PowerShell or Command Prompt window and run `where.exe d2` to see the search order,
then `d2 --version` to check the version that runs. To run the per-user copy directly in PowerShell,
use `& "$env:LOCALAPPDATA\Programs\D2\d2.exe" --version`.

For native ARM64, extract the `-windows-arm64.tar.gz` archive and run `d2.exe` from its `bin` directory.

## GitHub Actions

The official `d2lang/setup-d2` action installs the native D2 CLI on Linux, macOS, and
Windows runners. Later steps in the same job can run `d2` directly.

Save this workflow as `.github/workflows/render-d2.yml` to check that an `architecture.d2`
file in your repository root renders to SVG on pull requests.

```yaml
name: Check D2 diagram
on: pull_request

permissions:
  contents: read

jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: d2lang/setup-d2@v1
        with:
          version: latest
      - run: d2 architecture.d2 architecture.svg
```

The `@v1` ref selects the action version. Use `version: latest` or omit `version` to
install the latest stable D2 CLI release. To keep the same D2 version across runs,
set an exact version such as `v0.10.0`. For inputs, outputs, and runner requirements,
see the [setup-d2 repository](https://github.com/d2lang/setup-d2).

## Install from source

Building D2 v0.10.0 from source requires Go 1.27.4 or newer.

```shell
go install github.com/d2lang/d2@latest
```

:::info
You can also download precompiled binaries specific to your OS on the Github releases
page:
[https://github.com/d2lang/d2/releases](https://github.com/d2lang/d2/releases).
:::

# Try it out

```shell
echo 'x -> y' > input.d2
d2 -w input.d2 out.svg
```

Watch mode opens a browser that refreshes when you change `input.d2`. If it doesn’t open,
copy the full URL printed by `d2 -w` into your browser. Modify `input.d2` as you go through
this tour to follow along.

In VS Code, install the official [d2lang extension](/tour/vscode/) to preview the
diagram beside your source.

## MCP server — https://d2lang.com/tour/mcp/
# MCP server

> D2’s MCP server lets your AI client look up D2 syntax, check diagrams for
> errors, and render them in chat.

In VS Code 1.101 or later, install the [D2 extension](/tour/vscode/) and open
a trusted workspace. Run **MCP: List Servers** from the Command Palette and
select **D2** to use the bundled server.

For Codex or Claude Code, [install the D2 CLI](/tour/install/) v0.10.0 or
later and run the command for your client.

| Client | Command |
| --- | --- |
| Codex | `codex mcp add d2 -- d2 mcp` |
| Claude Code | `claude mcp add --transport stdio d2 -- d2 mcp` |

> Draw a left-to-right diagram of an API sending jobs to a queue and a worker consuming them.

![API sends jobs to a queue, and the queue delivers them to a worker.](/img/generated/mcp-job-queue.png)

## Layouts overview — https://d2lang.com/tour/layouts/
# Overview

> D2 supports using a variety of different layout engines. The choice of layout engines can
> significantly influence your overall diagram. Each layout also has varying degrees of
> support for certain keywords. Though we try our best to keep things consistent, ultimately
> we have the most control over our custom-built layout engine and are limited by what the
> other layout engines support.

## Layout engines

- [dagre](/tour/dagre/) (default): A fast, directed graph layout engine that produces
  layered/hierarchical layouts. Based on Graphviz's DOT algorithm.
- [ELK](/tour/elk/): Also a directed graph layout engine. More mature than dagre, better
  maintained (part-time academic research team working on it), with recent releases.
- [TALA](/tour/tala/): New layout engine designed specifically for software architecture
  diagrams.

You can choose whichever layout engine you like and works best for the diagram you're
making. Each one has its tradeoffs, visit the individual pages to learn more.

To see available layouts on your machine, you can run `d2 layout`. Each layout engine can
also have specific configurable flags, which you can find by running `d2 layout [engine]`,
e.g. `d2 layout dagre`.

To specify the layout used, you can either set the flag `--layout=dagre` or set it as an
environment variable, `$D2_LAYOUT=dagre`.

### Layout-specific functionality

Some keywords and functionality are only available for certain layout engines. We authored
and maintain TALA, so it is the only one we have full control over. We write shims for
Dagre and ELK, but some things are fundamental to the layout engines, and the only way to
support everything we want to do on those is to fork (which we may eventually do).

These are mentioned in other parts of the doc and aggregated here:

- `near` set to another object. `near` can be set to constants for all layout engines, but
  only TALA can use it to set to objects.
- `width` and `height` on containers are supported by TALA and ELK. These keywords work on
  non-containers in all layout engines.
- `top` and `left` to lock positions only work in TALA.
- Connections from ancestors to descendants (e.g. a container to its child) do not work in
  Dagre.

## Direction

Set `direction` to one of the following to influence an explicit direction your diagram
flows towards.

:::info Options
- `up`
- `down`
- `right`
- `left`
:::

```d2
direction: right
x -> y -> z: hello
```

[direction right (SVG)](https://d2lang.com/img/generated/direction-right.svg2)

```d2
direction: up
x -> y -> z: hello
```

[direction up (SVG)](https://d2lang.com/img/generated/direction-up.svg2)

### Directions per container (TALA only)

:::info
Directions can only be set at a global level for all the layout engines except TALA. This
is a limitation of their algorithms, which are hierarchical and only work in one
direction. We are investigating ways to hack it to work.
:::

```d2
vars: {
  d2-config: {
    layout-engine: tala
  }
}
direction: down
a -> b -> c

b: {
  direction: right
  1 -> 2 -> 3
}

a: {
  direction: left
  foo -> bar
}
```

![directions in TALA](https://d2lang.com/img/screenshots/tala-direction.png)

## Exports — https://d2lang.com/tour/exports/
# Exports

> On the CLI, you may export `.d2` into
> * [SVG](#svg)
> * [PNG](#png)
> * [PDF](#pdf)
> * [PPTX](#pptx)
> * [WebM](#webm)
> * [GIF](#gif)
> * [MP4](#mp4)
> * [ASCII](#ascii)
> * [Stdout](#stdout)

## SVG

```shell
d2 in.d2 out.svg
```

SVG is the default export format on the CLI. If you don't specify an output, the export
file will be the input name as an SVG file.

For example, `d2 in.d2` will produce a file named `in.svg`.

The resulting SVG has CSS injected into it. You can open it in your browser or embed it
onto a webpage. Different SVG viewers may handle CSS and fonts differently.

On the CLI, if you pass in `-`
- for the input, it reads D2 from stdin
- for the output, it writes SVG to stdout by default

:::info Technical details on SVG exports This information might be useful if you're
planning on doing post-processing on the SVG exports.

**Element IDs**: All shape elements get CSS classes with base64-encoded IDs for safe CSS
targeting. For example, a shape with ID `my-shape` gets class `bXktc2hhcGU` (base64
encoding of "my-shape").

**Unique identifiers**: Each diagram gets a deterministic hash prefix (e.g.,
`d2-1234567890`) used for clip paths, gradients, and other SVG elements to prevent
conflicts when multiple diagrams are on the same page.
:::

## PNG

```shell
d2 in.d2 out.png
```

PNG exports have no external dependencies. D2 renders them directly, unlike Mermaid,
which uses a headless browser like Chromium to render diagrams and take screenshots.

## PDF

```shell
d2 in.d2 out.pdf
```

PDF exports are the result of taking PNG exports and placing them on PDF pages, along with
headers and fonts.

PDF is _more_ interactive than PNG, but _less_ interactive than SVG.

For example, `animate` keyword won't show up in PDF exports like they would in SVG.

But `link`s can still be clickable in PDFs.

![linked PDF example in D2](https://d2lang.com/img/screenshots/linked_pdf.png)

## PPTX

```shell
d2 in.d2 out.pptx
```

Similar to PDF exports. This export format is useful for giving presentations when used
with composition (e.g. diagram with multiple Layers, Scenarios, Steps).

## WebM

Run `d2 in.d2 out.webm` on D2’s development branch to export a VP9 video.
Install FFmpeg 5.1 or newer with the `libvpx-vp9` encoder and make sure
`ffmpeg` is on your `PATH`.

WebM uses the same video settings as [MP4](#mp4). Choose `low`, `medium`, `high`
(the default), or `best` with `--video-quality`. Lower settings produce smaller
files. The canvas follows the diagram by default. Use `--video-size=1920x1080`
to fit and center it at a specific resolution.

D2 plays the selected boards once. Use `--video-duration` to trim or repeat a
tour, or to record motion on a single board. In this six-second clip, a dot
reaches the price cache every 200 ms and the catalog database every 1.2 seconds.

[pricing (video)](https://d2lang.com/img/animation/pricing.webm)

To reproduce the clip, download the [D2 source](https://d2lang.com/bespoke-d2/animate-icon-travel-time.d2) and run this command.

```shell
d2 --video-quality=medium --video-duration=6s animate-icon-travel-time.d2 pricing.webm
```

This single-board clip uses the default interval. Add `--animate-progress` to
show the [playback progress line](https://d2lang.com/tour/animation.md#playback-progress).

## GIF

```shell
d2 in.d2 out.gif
```

This export format is useful for giving presentations when used with short compositions.
For example, show two Scenarios, show a couple of steps. Something that the audience can
digest in a loop that lasts a couple of seconds without needing to flip through it
manually.

## MP4

On D2's development branch, use a `.mp4` output filename to play the boards once
as an H.264 video. Install FFmpeg 5.1 or newer with the `libx264` encoder and make
sure `ffmpeg` is on your `PATH`.

```shell
d2 in.d2 out.mp4
d2 --video-size=1920x1080 --video-quality=medium in.d2 out.mp4
```

The default resolution follows the diagram. Choose `low`, `medium`, `high`
(default), or `best` for quality. Use `--video-duration=10s` to trim or repeat
the animation to ten seconds. See [Playback progress](https://d2lang.com/tour/animation.md#playback-progress)
to show elapsed time in the video.

## ASCII

:::warning Beta
ASCII outputs are new as of 0.7.1. They are to be considered in beta, and many diagrams
may not render correctly.
:::

ASCII exports render diagrams as text-based art, perfect for documentation, terminals, and environments where graphical formats aren't suitable. D2 automatically detects the `.txt` file extension and renders in ASCII format.

```shell
d2 in.d2 out.txt
```

### Character sets

D2 supports two ASCII character modes:

#### Extended mode (default)
Uses Unicode box-drawing characters for cleaner output:

```shell
d2 in.d2 out.txt
```

```
┌───────┐       ┌───────┐
│ Hello │──────▶│ World │
└───────┘       └───────┘
```

#### Standard mode
Uses basic ASCII characters for maximum compatibility:

```shell
d2 --ascii-mode standard in.d2 out.txt
```

```
+-------+       +-------+
| Hello |------>| World |
+-------+       +-------+
```

### Notes

- Renders only with ELK and TALA, due to curved lines not rendering well in ASCII. If
  Dagre (or unspecified) is chosen, it will render in ELK.
- Some shapes are supported, like Person, but some shapes are hard to represent cleanly in
  ASCII. It's best to avoid using these shapes when the output is ASCII, but if it can't
  be avoided, in these cases, an icon on the top-left corner represents what the shape is
  meant to be.
- Many styles are moot in ASCII, such as shadow or multiple or animated. It's best to keep
  it as simple box and arrow type diagrams.

## Stdout

D2 accepts `-` in place of the input and/or output arguments. SVG is the default format
for stdout. To write a [WebM video](#webm), run `d2 --stdout-format=webm in.d2 - > out.webm`.

For example, this writes a D2 script of `x -> y` and outputs it to a file `example.svg`.

```shell
echo "x -> y" | d2 - - > example.svg
```

For image, document, or text output, select the format the same way. For example, this writes a PNG.

```shell
echo "x -> y" | d2 --stdout-format=png - - > example.png
```

Supported formats are `svg`, `png`, `pdf`, `pptx`, `gif`, and `ascii` (`txt` also works).
The development branch also supports `--stdout-format=webm` and `--stdout-format=mp4`.

## D2.js — https://d2lang.com/tour/d2js/
# D2.js

> D2.js bundles the D2 engine as WebAssembly for browsers and Node.js.
> In a browser, it renders diagrams locally in a worker. The
> [D2 Playground](https://play.d2lang.com/) uses it this way.

## Install

```bash
npm install @d2lang/d2
```

For the nightly build, use `npm install @d2lang/d2@nightly`. A new nightly is
published on days when D2.js or its WebAssembly engine changes.
For changes in each version, see the [D2 release notes](/releases/intro/).

## Render a diagram

`renderSVG()` takes D2 source and returns an SVG string.

### Node.js

Save this as `diagram.mjs`. The second argument to `renderSVG()` selects the
[ELK layout engine](/tour/elk/).

```js
import { D2 } from "@d2lang/d2";

const d2 = new D2();
try {
  const svg = await d2.renderSVG("client -> server", { layout: "elk" });
  console.log(svg);
} finally {
  await d2.dispose();
}
```

Run `node diagram.mjs > diagram.svg` and open `diagram.svg` in your browser.

### Browser

Save this as `index.html` to display the SVG without a bundler.

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>D2.js example</title>
<img id="diagram" alt="Client connects to server">
<script type="module">
  import { D2 } from "https://esm.sh/@d2lang/d2@0.2.0";

  const d2 = new D2();
  try {
    const svg = await d2.renderSVG("client -> server");
    document.querySelector("#diagram").src =
      "data:image/svg+xml;charset=utf-8," + encodeURIComponent(svg);
  } finally {
    await d2.dispose();
  }
</script>
</html>
```

Run `python3 -m http.server 8000` in the same directory and open
`http://localhost:8000` to see the diagram.

Reuse the D2 instance when rendering multiple diagrams and call `dispose()` when
you're done.

## Work with D2 source

To inspect the diagram before rendering, call `compile()` and pass its
`diagram` and `renderOptions` to `render()`. This preserves settings from
the source, such as the theme.

```js
const { diagram, renderOptions } = await d2.compile(source);
const svg = await d2.render(diagram, renderOptions);
```

Use `await d2.format(source)` to [format D2](/tour/auto-formatter/) in an editor.
To share it in the Playground, put the result of `await d2.encode(source)` in the
URL’s `script` parameter. See the [D2.js reference](https://github.com/d2lang/d2/tree/master/d2js/js#readme)
for examples and options.

## D2 Oracle — https://d2lang.com/tour/api/
# D2 Oracle

> D2 has an API built on top of its AST for **programmatically creating diagrams in Go**.
> This package is `d2/d2oracle`.

D2 has [comprehensive test coverage](https://github.com/d2lang/d2/blob/master/d2oracle/edit_test.go) of these functions. If there's any confusion from the docs, there's almost certainly a test that answers your question. (We're also happy to help, just file a GitHub issue!)

:::info No mutations
All functions in `d2oracle` are pure: they do not mutate the original graph, they return a new one. If you are chaining calls, don't forget to use the resulting graph from the previous call.
:::

## Create

Create a shape or connection.

```go
func Create(g *d2graph.Graph, boardPath []string, key string) (newG *d2graph.Graph, newKey string, _ error)
```

**Parameters**:
- `g`: D2 graph
- `boardPath`: Path of the board to modify. Only applicable to multi-board diagrams;
  otherwise, pass in `nil`.
- `key`: The ID of the shape or connection being created

**Return**:
- `newG`: The modified D2 graph
- `newKey`: The actual ID of the created shape or connection created

Everything specified in the given `key` will be created. So
for example, if you create a connection between 2 shapes that don't exist, they will be
  created in the same call. If you specify a nested object, it will create the parent
  containers if they do not exist.

```go
// This call creates 6 shapes and 1 connection
d2oracle.Create(g, nil, "a.b.c -> x.y.z")
```

If you call `Create` twice with the same shape ID, you will get an
error. If you call it twice with the same edge ID, you will create another edge.

`newKey` is the ID of the object created. This doesn't always match the input key.

For shapes, there may be an ID collision. `Create` appends a counter in this case.
```go
// newKey = "a"
g, newKey, _ = d2oracle.Create(g, nil, "a")
// newKey = "a 2"
_, newKey, _ = d2oracle.Create(g, nil, "a")
```

Connection IDs include the index.
```go
// newKey = "(a -> b[0])"
g, newKey, _ = d2oracle.Create(g, nil, "a -> b")
// newKey = "(a -> b[1])"
_, newKey, _ = d2oracle.Create(g, nil, "a -> b")
```

If you have a multi-board diagram like so:

```d2-incomplete
x

layers: {
  y: {}
}
```

```go
// This creates a shape "a" at the root
g, _ = d2oracle.Create(g, nil, "a")
// This creates a shape "a" at layer "y"
g, _ = d2oracle.Create(g, []string{"y"}, "a")
```

## Set

Set an attribute on a shape or connection.

```go
func Set(g *d2graph.Graph, boardPath []string, key string, tag, value *string) (newG *d2graph.Graph, _ error)
```

**Parameters**:
- `g`: D2 graph
- `boardPath`: Path of the board to modify. Only applicable to multi-board diagrams;
  otherwise, pass in `nil`.
- `key`: The identifier for the attribute
- `tag`: The language tag. This is only non-nil when text values are set that can be
  different languages, e.g. a code snippet value.
- `value`: Value being set

**Return**:
- `newG`: The modified D2 graph

The shape or connection that `Set` is modifying must exist.

```go
g, _, _ := d2oracle.Create(g, "a")
g, _ = d2oracle.Set(g, "a.style.fill", nil, "red")
```

If the attribute is already set, it is overwritten.

```go
// D2 graph: "a.style.fill: red"
g, _ = d2oracle.Set(g, "a.style.fill", nil, "red")
// D2 graph: "a.style.fill: blue"
g, _ = d2oracle.Set(g, "a.style.fill", nil, "blue")
```

Connections are targeted with an index.

```go
// Set the label of the first connection created
g, _ = d2oracle.Set(g, "(a -> b)[0].style.label", nil, "uno")
// Set the label of the second connection created
g, _ = d2oracle.Set(g, "(a -> b)[1].style.label", nil, "dos")
```

To unset an attribute, just pass `nil`.

```go
g, _ = d2oracle.Set(g, "a.style.fill", nil, nil)
g, _ = d2oracle.Set(g, "(a -> b)[0].style.label", nil, nil)
```

If you do not pass an attribute and just give the ID of a shape or connection, it will set
that object's primary value (usually label).

```go
// Sets `a`'s label to be Markdown text
g, _ = d2oracle.Set(g, "a", "md", "# I am A")
```

## Delete

Delete a shape or connection.

```go
func Delete(g *d2graph.Graph, boardPath []string, key string) (newG *d2graph.Graph, _ error)
```

**Parameters**:
- `g`: D2 graph
- `boardPath`: Path of the board to modify. Only applicable to multi-board diagrams;
  otherwise, pass in `nil`.
- `key`: The identifier for the shape or connection

**Return**:
- `newG`: The modified D2 graph

If you specify a container with children, those children will be deleted too.

```go
g, _, _ := d2oracle.Create(g, "a.b")
// `a.b` will also be deleted
g, _ = d2oracle.Delete(g, "a")
```

## Rename

Rename the ID of a shape or connection.

:::info
Note that the ID != label. If you want to change the label, use `Set`.
:::

```go
func Rename(g *d2graph.Graph, boardPath []string, key, newName string) (newG *d2graph.Graph, err error)
```

**Parameters**:
- `g`: D2 graph
- `boardPath`: Path of the board to modify. Only applicable to multi-board diagrams;
  otherwise, pass in `nil`.
- `key`: The current identifier for the shape or connection
- `newName`: The new identifier for the shape or connection

**Return**:
- `newG`: The modified D2 graph

Rename will rename all references of the given key.

```go
g, _, _ := d2oracle.Create(g, "a.b -> a.c")
// New D2: `z.b -> z.c`
g, _ = d2oracle.Rename(g, "a", "z)
```

## Move

Move a given shape or connection to a different container.

```go
func Move(g *d2graph.Graph, boardPath []string, key, newKey string) (newG *d2graph.Graph, err error)
```

:::info
If you give two keys of the same scope (e.g. "a" to "b"), it's the same as `Rename`.
:::

**Parameters**:
- `g`: D2 graph
- `boardPath`: Path of the board to modify. Only applicable to multi-board diagrams;
  otherwise, pass in `nil`.
- `key`: The current identifier for the shape or connection
- `newKey`: The new identifier for the shape or connection

**Return**:
- `newG`: The modified D2 graph

You can move things out of containers, into container, or across containers

```go
g, _, _ := d2oracle.Create(g, "a.b.c -> x.y.z")
// Move c out of b into a
g, _ = d2oracle.Move(g, "a.b.c", "a.c")
// Move c back into b
g, _ = d2oracle.Move(g, "a.c", "a.b.c")
// Move c into x.y.z
g, _ = d2oracle.Move(g, "a.b.c", "x.y.z.c")
```

## ID Deltas

For calls which can affect more than one ID, there is an API for getting a map of every single ID change.
This can be hard to keep track of; for example, if you move a container with many
descendants, the ID of all those descendants have changed, as well as all the connections
that reference anything within the container.

When would you use this? If you are keeping state of D2 objects somewhere else other than
the graph, e.g. in your own storage or writing back to somewhere, these calls should be
used to keep track of all programmatic changes.

Delta methods:
- MoveIDDeltas
- DeleteIDDeltas
- RenameIDDeltas

Each of these have the same input parameters as their counterparts, and return a string to
string map of ID changes.

Given this input D2 script:
```d2
x
y
x -> z
```

`deltas, err := MoveIDDeltas(g, nil, "x", "y.x")`

`deltas`:
```json
{
  "(x -> z)[0]": "(y.x -> z)[0]",
  "x": "y.x"
}
```

## Design decisions — https://d2lang.com/tour/design/
# Design decisions

> The following are design decisions that guide the development of D2. We've tried our best
> to avoid the mistakes of the past and take inspiration from the most successful modern
> programming and configuration languages.

Design decisions inherently mean tradeoffs, some of which you may disagree with. But, if
you're a programmer, D2 is built for you, and we believe you'll find the sum of these
decisions to be a language that makes you feels at home.

These will inevitably evolve as the language continues to evolve.

## Readability > prototyping speed

Both readability and prototyping speed are important, but when a decision is one or the
other, D2 usually favors readability.

Most of the time, it's not either/or. Good programming language features usually result in
higher vectors in both directions. D2's syntax is light and designed such that autofmt
always gets it right for you, consistent across projects.

Hopefully you'll find a good balance between ease of use, prototyping speed, and
readability, in that order. What D2 specifically avoids is terse, compact syntax that
inhibits all three.

For example, here's two ways to define a cylinder.

D2:

```d2
A: Christmas {shape: cylinder}
```

Mermaid:

```
A[(Christmas)]
```

D2's is a little less compact but a lot more readable. It's also more writeable, by which
I mean you don't forget that a cylinder is called a cylinder, but it's easy to forget that
`[(x)]` is a cylinder.

## Warnings > errors

D2 will compile whenever possible. For example, say you apply a class that doesn't exist,
or add a style that has no effect on a particular shape. If the user error is one that D2
can ignore, it will compile successfully and, at most, warn. There's nothing more annoying
than commenting out some code while debugging, and getting a stop-the-world error message
that you have an unused variable.

## Good defaults

Default, zero-customization D2 should produce good diagrams. That requires being
opinionated on what a good default should be. For example, D2 ships with a default theme.
Instead of keeping things open-ended with monochrome shapes, pleasant colors are the
default.

## Optimized for desktops and servers

D2 has a robust CLI with a built-in watch mode, maintained `man` page, and allows reading
from stdin and writing to stdout. Images and fonts are by default embedded into the
diagram so that exported diagrams are standalone -- they'll look the same everywhere. D2
supports a wide variety of formats like PPT and GIF. It allows imports, such that you can
modularize your diagram into multiple files. There's a language API to programmatically
edit and write D2.

D2 also runs in browsers and Node.js through [D2.js](/tour/d2js/), a JavaScript library
powered by WebAssembly.

## Singular use case: documenting software

D2 is focused on being useful to software engineers for documenting software. We are not a
general-purpose visualization tool. Other languages may support mind maps, Gantt charts,
Sankey, venn diagrams, and have the capability to draw a map of the United States. D2 does
none of those and will not support these.

In D2, these are considered bloat. Stretching a language thin across such a large surface
area of different diagram types essentially splits it into N different mini-DSLs within a
DSL. Syntax can hardly evolve when it has to support N completely different diagram types.
And it's counter to the original purpose of a DSL which is to make a subset task more
convenient.

## Design the system, not the diagram

The purpose of D2 is to describe the system you're documenting. The language should make a
clear separation between design of the system and design of the diagram.

Consider what it takes to customize styles in a Graphviz diagram:

```
digraph "Linux_kernel_diagram" {
	fontname="Helvetica,Arial,sans-serif"
	node [fontname="Helvetica,Arial,sans-serif"]
	edge [fontname="Helvetica,Arial,sans-serif"]
	graph [
		newrank = true,
		nodesep = 0.3,
		ranksep = 0.2,
		overlap = true,
		splines = false,
	]
	node [
		fixedsize = false,
		fontsize = 24,
		height = 1,
		shape = box,
		style = "filled,setlinewidth(5)",
		width = 2.2
	]
	edge [
		arrowhead = none,
		arrowsize = 0.5,
		labelfontname = "Ubuntu",
		weight = 10,
		style = "filled,setlinewidth(5)"
	]
```

Imagine if you couldn't separate HTML and CSS and it all had to be inlined.

Of course, good aesthetics are essential to good documentation. D2 certainly prioritizes
aesthetics, but it must be decoupled with the content.

D2 is the only language that allows you to define just nodes and edges, and import all the
styles in a separate file, and swap out that file for different aesthetics.

## Whiteboard-fit

While "graph" and "diagram" are often interchangeable terms, for D2's purposes, a diagram
is a simplified representation that can fit on a large whiteboard. After a certain number
of nodes and edges, e.g. 1000 nodes, the representation becomes more like a graph from
graph theory than a software architecture diagram. Their use case is less understanding
each individual shape and connection and more seeing the general patterns. D2 is not
designed for this use case. There are much better tools for that.

![graph example](https://d2lang.com/img/screenshots/graph.png)

## A diagramming dev tool — https://d2lang.com/tour/experience/
# A diagramming dev tool

> D2 is designed towards a single goal: **turn diagramming into a pleasant experience for
> engineers**. Plenty of tools can claim to do that for simple diagrams, but you stop having
> a good time as soon as you get to even slightly complex diagrams — the ones that most need
> to exist.

Why is that? Because most diagramming tools today are design tools, not dev tools. They
give you a blank canvas and a drag-and-drop toolbar like you'd see on Figma or Photoshop,
and treat their intended workflow as a design process. Engineers are not visual designers,
and the lack of ability to spatially architect a system should not block the creation of
valuable documentation. Every drag and drop shouldn’t require planning, and updates
shouldn’t be a frustrating exercise in moving things around and resizing to make room for
the new piece. Declarative Diagramming removes that friction.

Before Hashicorp introduced Terraform to let engineers write infrastructure as text, they
were clicking around AWS and Google Cloud consoles to configure their infrastructure.
Nowadays, that's just unprofessional. Where's the review process, the rollback steps, the
history and version control? It's hard to believe that the future of visual documentation
in companies around the world will predominantly be made with drag-and-drop design tools.

## FAQ — https://d2lang.com/tour/faq/
# Frequently asked questions (FAQ)

> * [General](#general)
>   + [How does this compare to Mermaid, Graphviz, PlantUML?](#how-does-this-compare-to-mermaid-graphviz-plantuml)
>   + [Is this designed for small diagrams or complex ones?](#is-this-designed-for-small-diagrams-or-complex-ones)
>   + [Does the D2 CLI collect telemetry?](#does-the-d2-cli-collect-telemetry)
>   + [Does D2 need a browser to run?](#does-d2-need-a-browser-to-run)
>   + [Can D2 run on a browser?](#can-d2-run-on-a-browser)
>   + [Can I use D2 online?](#can-i-use-d2-online)
> * [Layouts](#layouts)
>   + [Can an object be part of more than 1 container?](#can-an-object-be-part-of-more-than-1-container)
>   + [Can I specify ports?](#can-i-specify-ports)
> * [Exports](#exports)
>   + [No interactivity in SVG export](#no-interactivity-in-svg-export)

## General

### How does this compare to Mermaid, Graphviz, PlantUML?

We've created a website with detailed comparisons:
[https://text-to-diagram.com](https://text-to-diagram.com). It is a community effort where
anyone can add examples or request changes or compare features. The maintainers of Mermaid
have contributed to it.

### Is this designed for small diagrams or complex ones?

Both. The syntax is kept minimal and unstructured to make small diagrams with as little
lines as possible. At the same time, the language includes IDE features like an
autoformatter, error messages, and comments to maintain large diagrams.

However, it is not designed for "big data". We do not test D2 on thousands of nodes.

### Does the D2 CLI collect telemetry?

No, D2 does not use an internet connection after installation, except to check for version
updates from GitHub periodically.

### Does D2 need a browser to run?

No, D2 can run entirely server-side.

### Can D2 run on a browser?

Yes. The [D2 Playground](https://play.d2lang.com/) runs D2 in the browser using
WebAssembly. To render diagrams in your own app, see [D2.js](/tour/d2js/).

### Can I use D2 online?

[https://play.d2lang.com](https://play.d2lang.com)

## Layouts

### Can an object be part of more than 1 container?

...e.g., an item in the middle of a venn diagram.

Not currently and not in the near future. See
[discussion](https://github.com/d2lang/d2/discussions/328) for more.

### Can I specify ports?

Not currently, but in the near future. See
[discussion](https://github.com/d2lang/d2/discussions/605) for more.

## Exports

### No interactivity in SVG export

SVG exports can have some interactive elements when using links and tooltips. However,
interactivity in SVG can be disabled depending on environment. There are several ways to
include SVGs on a web page.

tldr; when it's treated as an image, the interactivity is lost.

Embedding Method | Link Clickable

Inline SVG (&lt;svg&gt;) | Yes

&lt;img&gt; tag | No

&lt;object&gt; tag | Yes

&lt;iframe&gt; tag | Yes

CSS background image | No

&lt;embed&gt; tag | Yes

## Releases overview — https://d2lang.com/releases/intro/
# Overview

> Version: [0.10.1](/releases/0.10.1) (released November 30, 2026)

:::info Latest

Downloads: [Assets](https://github.com/d2lang/d2/releases/tag/v0.10.1)

:::

D2.js changes are listed under **D2.js** in the corresponding D2 release, with the npm package version. You can also read these notes on [GitHub Releases](https://github.com/d2lang/d2/releases).

D2 launched to open-source on version 0.0.12, so the changelogs start 0.0.13 and on.

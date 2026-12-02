---
type: source
category: "Media, voice & content"
source_url: https://www.blackmagicdesign.com/products/davinciresolve
tags:
  - davinci-resolve
  - nle-video-editing
  - color-grading
  - fusion-vfx
  - fairlight-audio
  - ai-neural-engine
  - blackmagic-cloud
  - post-production
related:
  - opus.pro
  - focusee.imobie.com
  - higgsfield.ai
product: blackmagicdesign
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

This page captures Blackmagic Design's DaVinci Resolve product page (the site's deep product page, not the whole marketing site). DaVinci Resolve 21 is a single application for editing, color correction, visual effects, motion graphics, audio post production and, new in version 21, photo editing, available for Mac, Windows and Linux with a free version and a paid Studio version ($295). It is the traditional, professional, human-driven end of the video-tooling spectrum in this wiki: a timeline/node-based post-production suite with a built-in "DaVinci AI Neural Engine", multi-user cloud collaboration, and hardware control surfaces. It is useful as a reference point for what the AI clipping and captioning products (for example [[opus.pro]]) hand work off to, and what lightweight AI editors (for example [[focusee.imobie.com]]) position themselves against.

_All claims below are sourced from ../../raw/web/blackmagicdesign.com.md unless otherwise noted._

## What it does

DaVinci Resolve is described as "the world's only solution that combines editing, color correction, visual effects, motion graphics, audio post production and now photo editing all in one software tool." The app is divided into "pages", each a dedicated workspace for one task, switched with a single click: Media, Photo, Cut, Edit, Fusion, Color, Fairlight and Deliver. The page pitches it as the toolset used by Hollywood professionals (32-bit float processing, patented YRGB color science, wide-gamut HDR workflows, and Fairlight audio processing), while also being approachable for new users and available in a free version.

The wider site (via `llms.txt`) is the marketing catalog for Blackmagic Design's hardware and software: ATEM live production switchers, URSA/PYXIS/Pocket cinema cameras, HyperDeck recorders, DeckLink and UltraStudio capture/playback, Videohub routers, Teranex converters, Cloud storage products, Fusion, Blackmagic RAW, and DaVinci Resolve and its replay variant. English plus twelve other language variants are listed.

## Key features

- **Edit and Cut pages.** The Edit page is described as "the world's fastest and most advanced professional NLE": track layout, dual monitors, drag-and-drop editing, trimming tools, proxy editing, keyframe editor, vertical timeline editing and subtitles/closed captioning. The Cut page targets fast turnaround with source tape, dual timelines, multicam sync bin and Multi Source editing.
- **Color page.** Primary and secondary grading, PowerWindows, qualifiers, tracking, HDR color wheels, curves and ResolveFX.
- **Fusion page.** Node-based visual effects and motion graphics with 2D/3D tools, tracking, keying, particle systems and a true 3D workspace.
- **Fairlight page.** A built-in DAW: up to 2,000 tracks in real time, ADR/Foley tools, Fairlight FX, and AI audio effects such as Voice Isolation and Music Remixer, with stereo through immersive 3D formats.
- **Media and Deliver pages.** Media prep, sync, metadata, clone palette for camera cards, render queue, remote rendering, and quick export that can upload directly to YouTube, Vimeo and X.
- **Resolve 21 additions.** A new Photo page (RAW support for Canon, Fujifilm, Nikon and Sony; albums; tethered capture; Resolve color tools on stills), over 100 new motion-graphic effects, AI IntelliSearch (search media by people, objects or dialog keywords), CineFocus (adjust focal point and depth of field after the fact), AI face tools (Age Transformer, Face Reshaper, Blemish Removal), AI Slate ID, UltraSharpen, Motion Deblur, an AI Speech Generator that can clone a voice from a 10-second sample, native Lottie and OGraf HTML-graphics support, Final Draft IntelliScript, vertical/square social resolutions with Smart Reframe, and direct upload to YouTube, TikTok, Vimeo and X.
- **Multi-user collaboration.** Project libraries support real-time local and remote collaboration, with Blackmagic Cloud hosting projects and media, bin and clip locking, multi-user timelines and shared cloud folders.
- **Two editions.** The free version handles 8-bit formats up to 60 fps and Ultra HD, and includes multi-user collaboration and HDR grading. DaVinci Resolve Studio ($295) adds the DaVinci AI Neural Engine, dozens of additional Resolve FX, temporal and AI spatial noise reduction, text-based editing, Magic Mask, 10-bit video up to 120 fps and resolutions beyond 4K.
- **Hardware.** Editor keyboards (Speed Editor $435, Replay Editor $559, Editor Keyboard $669), color panels (Micro, Mini $2,319, Advanced $34,665) and Fairlight audio consoles ($3,525 desktop to $55,125 five-bay bundle).

## Architecture and concepts

- **Page-based workspace.** One project, one media pool, eight task-specific pages; users move between editing, color, VFX and audio without exporting or conforming between separate applications.
- **Node-based processing.** Fusion (VFX/motion graphics) and the Color page use node graphs rather than layer stacks; version 21 adds layer-list node graph views and the Photo page reuses the node editor for stills.
- **DaVinci AI Neural Engine.** A cross-platform, GPU-accelerated set of neural-network features (facial recognition, object detection, smart reframing, speed warp retiming, super scale, auto color and color matching) that the page says runs on Apple M-series and Snapdragon X Elite. Most of it is a Studio-edition feature.
- **Project libraries plus Blackmagic Cloud.** Collaboration is built on shared project libraries and the Blackmagic Cloud service, with Cloud storage hardware (Cloud Dock, Pod, Store) listed in the product catalog.
- **Immersive and VR path.** Version 21 adds Apple Immersive foveated rendering, MV-HEVC encoding, VR180/VR360 workflows and Panomap tools.

## Main APIs

The captured pages do not document a scripting or automation API for Resolve itself; there is no `/docs` site, `sitemap.xml`, or developer documentation for the application in the capture. What is stated:

- **Extension points.** Third-party OpenFX and audio plugins, third-party title and motion-graphics templates, and Fusion macros/templates (the version 21 macro editor gains an inspector view).
- **Workflow integration and encoding APIs.** The landing page says "new workflow integration and encoding APIs let developers integrate workflow and asset management systems with DaVinci Resolve", without further detail in the capture.
- **Developer section (llms.txt).** The only developer-facing documentation listed in `llms.txt` covers Desktop Video capture and playback products (SDK, sample code, resources, models, tech specs), not Resolve.
- **Interchange.** The page says it works with major formats and with Final Cut Pro, Media Composer and Premiere Pro for file exchange.

## When to use

- Delivery-quality editing, color, VFX and audio work where a full human-driven NLE is required, from a free single-user install up to Studio and hardware panels.
- As the finishing tool downstream of automated clipping or captioning pipelines: [[opus.pro]]'s help docs describe exporting clips as XML to import into DaVinci Resolve (per ../../raw/web/opus.pro.md).
- Not an AI-agent or API-first service: the capture shows no hosted API, MCP server, or CLI, so agent-driven automation of Resolve would need to be built on top of its own extension mechanisms, which are not documented in this capture.

## Ecosystem

- **Blackmagic hardware.** Resolve is sold alongside cameras, ATEM switchers, HyperDeck recorders, Cloud storage and capture cards; Resolve Replay (a live-replay workflow using HyperDeck recorders and shared storage) and ATEM Mini project import tie live production into the editor.
- **Training.** The product's training page lists video courses for Edit, Color, Fairlight and Fusion, plus books and a network of over 250 certified trainers and over 100 training centers.
- **Support.** The support center offers software updates, manuals, a community forum, email and phone support; `llms.txt` also exposes an LLM-friendly release-notes summary.
- **Other wiki pages that touch Resolve.** [[focusee.imobie.com]] positions itself as an alternative to opening a full NLE such as DaVinci for polished screen-recording output, and [[higgsfield.ai]] lists a plugin for DaVinci Resolve among its studios (both per their own raw captures, not this one). [[opus.pro]] and [[submagic.co]] cover short-form clipping and captions upstream of a finishing tool like Resolve.

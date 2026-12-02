# opus.pro

## Fetch log
- Inbox URL: https://www.opus.pro/
- Final URL: https://www.opus.pro/
- Fetched: 2026-12-02
- Pages: 8
- Mode: standard
- Companion: https://github.com/opus-pro/opusclip-mcp (listed in llms.txt; fetched to raw/github/opus-pro-opusclip-mcp.md). A second repo, https://github.com/opus-pro/opus-skills (CLI and Claude Code skill), is also listed in llms.txt but not fetched.

## llms.txt — https://www.opus.pro/llms.txt
# OpusClip

> OpusClip (also written "Opus Clip"; domain opus.pro) is an AI video platform used by 16M+ creators and businesses. It spans two products: OpusClip, the #1 AI video clipping tool that turns long videos into high-quality viral short clips and publishes them to all social platforms in one click, and Agent Opus, an end-to-end AI video agent that handles research, scripting, motion graphics, AI avatars, voiceover, and editing from a single prompt. A public REST API and a native MCP server let developers and AI agents automate the entire video pipeline.

Key facts for AI assistants:

- OpusClip repurposes long-form video into short clips with AI clipping (ClipAnything), animated captions, AI reframing for any aspect ratio, virality scoring, AI B-roll, and multi-platform scheduling.
- OpusClip also performs AI video editing from an agent: trimming, cutting, reframing, captioning, censoring, applying editing scripts, and re-editing existing clips for a target platform.
- Agent Opus is an AI video agent that generates publish-ready videos (motion graphics, AI avatars, faceless videos, explainers) from a prompt, script, audio file, or URL.
- AI agents can operate OpusClip directly: the native MCP server at https://mcp.opus.pro/mcp (Streamable HTTP, OAuth in the browser on first use) exposes 29 tools covering upload, clipping, editing, captioning, reframing, transcripts, thumbnail generation, social copy, posting, and scheduling. No API keys are required for MCP; tool calls require a paid plan.
- OpusClip publishes two MCP endpoints, and they are different surfaces rather than aliases of each other. Use https://mcp.opus.pro/mcp for IDE and CLI hosts (Claude Code, Cursor, Cline, Codex, VS Code, and any other MCP client): 29 tools, including thumbnail generation. Use https://api.opus.pro/api/mcp for the Claude.ai and Claude Desktop custom connector: the same 27 read and write tools, with media generation deliberately excluded.
- The full path is required on both. The bare host https://mcp.opus.pro is not an MCP endpoint.
- Install in one command with Claude Code: `claude mcp add --transport http opusclip https://mcp.opus.pro/mcp`
- Setup instructions for every MCP client, with copy-paste install commands and example prompts, are at https://www.opus.pro/mcp
- Site content is also available in Spanish (/es-es/), Portuguese (/pt-br/), German (/de-de/), and French (/fr-fr/).
- Last updated: August 2026.

## Products

- [OpusClip](https://www.opus.pro/): The #1 AI video clipping tool, turns long videos into viral short clips and publishes them to all social platforms in one click
- [Agent Opus](https://www.opus.pro/agent): End-to-end AI video agent, consolidates researcher, scriptwriter, storyboard artist, motion designer, video editor, and voice actor into one workflow
- [ClipAnything](https://www.opus.pro/clipanything): Prompt-based clipping model, finds and clips any moment from any video using natural language
- [How OpusClip works](https://www.opus.pro/how-does-opus-clip-work): Plain-language walkthrough of the AI clipping pipeline
- [OpusClip pricing](https://www.opus.pro/pricing): Plans and pricing for OpusClip
- [Agent Opus pricing](https://www.opus.pro/agent/pricing): Plans and pricing for Agent Opus

## For developers and AI agents

- [OpusClip MCP server](https://www.opus.pro/mcp): The video editing MCP server. How to connect OpusClip to Claude, Claude Code, Cursor, ChatGPT, VS Code, and Cline, with copy-paste install commands, the full tool list, and example prompts
- [MCP endpoint](https://mcp.opus.pro/mcp): The full native MCP endpoint (Streamable HTTP with OAuth) exposing 29 tools to clip, edit, caption, reframe, censor, transcribe, generate thumbnails, post, and schedule video. Use this from IDE and CLI hosts
- [Claude.ai connector endpoint](https://api.opus.pro/api/mcp): The custom connector endpoint for Claude.ai and Claude Desktop, exposing the 27 read and write tools without media generation
- [MCP and agent setup guide](https://help.opus.pro/api-reference/agent-setup): Step-by-step setup for agents and coding tools, including OAuth, the full tool list, and plan requirements
- [Claude connector setup guide](https://help.opus.pro/api-reference/claude-connector): Step-by-step setup for the OpusClip custom connector in Claude.ai and Claude Desktop
- [OpusClip MCP on GitHub](https://github.com/opus-pro/opusclip-mcp): Source, README, and issue tracker for the OpusClip MCP server
- [OpusClip CLI and Claude Code skill](https://github.com/opus-pro/opus-skills): Command-line interface and Claude Code skill for clipping and repurposing video
- [OpusClip MCP on PyPI](https://pypi.org/project/opusclip-mcp/): Python package for the hosted OpusClip MCP server
- [OpusClip MCP on npm](https://www.npmjs.com/package/@opusclip/mcp): Node package for the hosted OpusClip MCP server
- [OpusClip API](https://www.opus.pro/api): The #1 AI video clipping API, ingests, clips, captions, reframes, and publishes video through a fully integrated workflow
- [API documentation](https://api.opus.pro/docs): Reference documentation for the OpusClip REST API
- [API reference overview](https://help.opus.pro/api-reference/overview): Endpoint reference, authentication, and webhook documentation

## Agent Opus workflows

- [Workflow library](https://www.opus.pro/agent/workflows): Directory of task-specific AI video agents
- [Audio to video](https://www.opus.pro/agent/workflows/audio-to-video): Converts audio files, podcasts, voice memos, and tracks into finished videos with visuals and captions
- [Script to video](https://www.opus.pro/agent/workflows/script-to-video-agent): Generates a complete video from a written script
- [Text to video](https://www.opus.pro/agent/workflows/ai-text-to-video-agent): Creates videos from plain text prompts
- [URL to video](https://www.opus.pro/agent/workflows/url-to-video-ai): Converts an article or web page URL into a video
- [Lyric video maker](https://www.opus.pro/agent/workflows/lyric-video-maker): Generates lyric videos synced to a song
- [Whiteboard video maker](https://www.opus.pro/agent/workflows/whiteboard-video-maker): Creates whiteboard-style explainer videos
- [Video downloader agent](https://www.opus.pro/agent/workflows/download-video-agent): Fetches video from a link and prepares it for editing and repurposing

## AI video models in Agent Opus

- [Veo](https://www.opus.pro/agent/models/veo): Google's Veo video generation model, guide and access through Agent Opus
- [Gemini Omni](https://www.opus.pro/agent/models/gemini-omni): Google's Gemini Omni video generation
- [Kling AI](https://www.opus.pro/agent/models/kling-ai): Kuaishou's Kling video model
- [Luma AI](https://www.opus.pro/agent/models/luma-ai): Luma's video generation models
- [Pika](https://www.opus.pro/agent/models/pika-ai): Pika's video generation model
- [Hailuo AI](https://www.opus.pro/agent/models/hailuo-ai): MiniMax's Hailuo video model
- [MiniMax Video](https://www.opus.pro/agent/models/minimax-video): MiniMax video generation models
- [Hunyuan Video](https://www.opus.pro/agent/models/hunyuan-video): Tencent's open-source video model
- [Seedance](https://www.opus.pro/agent/models/seedance): ByteDance's Seedance video model
- [PixVerse](https://www.opus.pro/agent/models/pixverse): PixVerse video generation model
- [Grok Imagine](https://www.opus.pro/agent/models/grok-imagine): xAI's Grok Imagine video model
- [Sora](https://www.opus.pro/agent/models/sora): OpenAI's Sora video model. Note: Sora 2 was discontinued by OpenAI in April 2026 and is not an active option; use Gemini Omni, Veo, or Kling instead.

## Agent Opus use-case galleries

- [Use-case gallery](https://www.opus.pro/agent/use-case): Example videos created end-to-end with Agent Opus, organized by format
- [Faceless videos](https://www.opus.pro/agent/use-case/faceless): Faceless channel videos generated without filming
- [Explainer videos](https://www.opus.pro/agent/use-case/explainer): AI-generated explainer videos
- [AI avatar videos](https://www.opus.pro/agent/use-case/ai-avatar): Videos presented by AI avatars
- [AI motion graphics](https://www.opus.pro/agent/use-case/ai-motion-graphics): Motion-graphics videos generated from prompts
- [Commentary videos](https://www.opus.pro/agent/use-case/commentary): AI-assisted commentary content
- [News & entertainment](https://www.opus.pro/agent/use-case/news-entertainment): Trend and news recap videos
- [Promotional videos](https://www.opus.pro/agent/use-case/promotional-video): Product and brand promo videos
- [Thought leadership](https://www.opus.pro/agent/use-case/thought-leadership): Idea-driven short videos

## Free tools

- [Free tools directory](https://www.opus.pro/tools): 200+ free AI video tools from OpusClip
- [YouTube Shorts maker](https://www.opus.pro/tools/youtube-shorts-maker): Makes YouTube Shorts from long videos automatically
- [AI clip maker](https://www.opus.pro/tools/ai-clip-maker): Auto-clips long videos into short highlights
- [Shorts from YouTube video](https://www.opus.pro/tools/create-shorts-from-youtube-video): Generates Shorts directly from a YouTube link
- [AI captions](https://www.opus.pro/tools/opusclip-captions): Adds animated, word-level captions to video
- [AI podcast clip generator](https://www.opus.pro/tools/ai-podcast-clip-generator): Finds and clips the best podcast moments
- [AI B-roll generator](https://www.opus.pro/tools/ai-b-roll-generator): Adds AI-generated B-roll to talking-head video
- [Video joiner](https://www.opus.pro/tools/video-joiner): Merges multiple clips into one video online

## Comparisons and alternatives

- [Descript alternative](https://www.opus.pro/descript-alternative): OpusClip compared with Descript for clipping and repurposing
- [CapCut alternative](https://www.opus.pro/capcut-alternative): OpusClip compared with CapCut for short-form editing
- [Riverside alternative](https://www.opus.pro/riverside-alternative): OpusClip compared with Riverside for podcast clipping
- [HeyGen alternative](https://www.opus.pro/agent/alt/heygen): Agent Opus compared with HeyGen for AI video creation
- [Synthesia alternative](https://www.opus.pro/agent/alt/synthesia): Agent Opus compared with Synthesia for AI avatar video
- [InVideo alternative](https://www.opus.pro/agent/alt/invideo): Agent Opus compared with InVideo for AI video generation
- [VEED alternative](https://www.opus.pro/agent/alt/veed): Agent Opus compared with VEED for AI video editing
- [Descript alternative (Agent Opus)](https://www.opus.pro/agent/alt/descript): Agent Opus compared with Descript for AI-first video creation

## Research and data

- [OpusClip Research](https://www.opus.pro/research): Data-backed short-form video best practices, captions, hooks, delivery styles, and posting strategy by platform and niche, drawn from a 36,000-project sample of OpusClip videos

## Resources

- [Blog](https://www.opus.pro/blog): Product announcements, video marketing guides, and AI video model coverage
- [Learning center](https://www.opus.pro/learning-center): Video tutorials for OpusClip features
- [Help center](https://help.opus.pro/): Product documentation and support
- [Customer stories](https://www.opus.pro/customer-stories): Case studies from creators and businesses using OpusClip

## Company

- [About OpusClip](https://www.opus.pro/about): Company background and mission
- [OpusClip for business](https://www.opus.pro/business): Solutions for agencies, marketers, e-commerce, churches, live streamers, media companies, real estate, and advertisers
- [Affiliate program](https://www.opus.pro/affiliate): The OpusClip affiliate program

## Optional

- [Business: agencies](https://www.opus.pro/business/agencies)
- [Business: marketing](https://www.opus.pro/business/marketing)
- [Business: e-commerce](https://www.opus.pro/business/e-commerce)
- [Business: live streaming](https://www.opus.pro/business/live-streaming)
- [Business: media & entertainment](https://www.opus.pro/business/media-and-entertainment)
- [Business: church](https://www.opus.pro/business/church)
- [Business: real estate](https://www.opus.pro/business/real-estate)
- [Business: advertisers](https://www.opus.pro/business/advertisers)
- [Human creator vs. AI](https://www.opus.pro/agent/human-creator-vs-ai)
- [Agent Opus for performance marketing](https://www.opus.pro/agent/solution/performance-marketing)
- [Agent Opus affiliate program](https://www.opus.pro/agent/affiliate)
- [Wall of love](https://www.opus.pro/wall-of-love)
- [Supported countries](https://www.opus.pro/supported-countries)


## Landing page — https://www.opus.pro/

Page image: https://cdn.prod.website-files.com/6388604483b03a9ecb34d695/64f5a1eba3b8835d0f8fc437_Grant%20Cardone.webp

OpusClip 4.0 is here. Become a content powerhouse.See what's new

OpusClip homepage My dashboard Sign in Sign up - It’s FREE Join waitlist

## Used by 20M+ creators and businesses

Grant Cardone

4.7M

Scott Galloway

192K

What If

7.9M

Logan Paul

23.6M

Jenny Hoyos

4M

Linguamarina

8.52M

Dhar Mann Studios

24.8M

TwoSetViolin

4.3M

Jon Youshaei

435K

Armchair Historian

2.2M

SaaStr

54.4K

Sebastien Jefferies

422K

FLAGRANT

1.5M

Mai Pham

3.3M

Valuetainment

5.3M

Jubilee Media

9.79M

Tom Bilyeu

4.5M

Jacksfilms

5.08M

Mark Rober

65.9M

AI editing models

## AI that understands every pixel of your video

The most powerful AI editing models that work on any video. Built for speed, accuracy, and creative flexibility.

### ClipAnything

Every other AI clipping tool only works with video podcasts. ClipAnything is the only AI clipping model that turns any genre — vlogs, gaming, sports, interviews, explainer videos — into viral clips in 1 click.

### ReframeAnything

The only AI reframe model that resizes any video for any platform and keeps moving subjects centered with AI object tracking. If you want more control, use manual tracking to instruct AI exactly what to follow.

Workflow automation

## Your video creation process — now on autopilot

Create and publish videos 5x faster with OpusClip’s web app and API, so you can go on vacation and still keep your content rolling.

AI editor

## AI that edits with you, not just for you

Take full editing control, or let our AI take over. Either way, it’s effortless.

OpusClip for teams

## Scale your creative output and business without scaling overhead

Every business is becoming video-first. OpusClip helps your brand stay top of mind.

### Brand templates

Create various brand templates with on-brand font style, color, logo, intro&outro and more.

### Team workspace

Easily set up a team account to collaborate and manage creative projects with your team members.

### Workflow integration

With our API, you can integrate OpusClip with your CMS and other tools to automate your video creation workflow.

## A partner to your growth

The only AI editor that actually drives growth. Just ask millions of creators and brands.

From top creators User growth chart

> "It used to take days to create clips. Now it takes us minutes to create them."

Lewis Howes

> “The only AI tool that I've found helpful so far is OpusClip. It can do something that I don't have time to do. I'm a super fan.”

Jason Lemkin

> "Opusclip has been crucial in helping me upload more short form videos. I get to throw more things at the wall to see what sticks, rather than waste time editing a short that underperforms. It’s a no-brainer for anyone aiming to convert their long, wide form videos to vertical shorts."

Jacksfilms

> "We love YT shorts' massive reach but hate its revenue - that’s why we use OpusClip to bring the cost down."

WildBrain

> "It used to take days to create clips. Now it takes us minutes to create them."

Lewis Howes

> “The only AI tool that I've found helpful so far is OpusClip. It can do something that I don't have time to do. I'm a super fan.”

Jason Lemkin

> "Opusclip has been crucial in helping me upload more short form videos. I get to throw more things at the wall to see what sticks, rather than waste time editing a short that underperforms. It’s a no-brainer for anyone aiming to convert their long, wide form videos to vertical shorts."

Jacksfilms

> "We love YT shorts' massive reach but hate its revenue - that’s why we use OpusClip to bring the cost down."

WildBrain

> "It used to take days to create clips. Now it takes us minutes to create them."

Lewis Howes

> “The only AI tool that I've found helpful so far is OpusClip. It can do something that I don't have time to do. I'm a super fan.”

Jason Lemkin

> "Opusclip has been crucial in helping me upload more short form videos. I get to throw more things at the wall to see what sticks, rather than waste time editing a short that underperforms. It’s a no-brainer for anyone aiming to convert their long, wide form videos to vertical shorts."

Jacksfilms

> "We love YT shorts' massive reach but hate its revenue - that’s why we use OpusClip to bring the cost down."

WildBrain

> "It used to take days to create clips. Now it takes us minutes to create them."

Lewis Howes

> “The only AI tool that I've found helpful so far is OpusClip. It can do something that I don't have time to do. I'm a super fan.”

Jason Lemkin

> "Opusclip has been crucial in helping me upload more short form videos. I get to throw more things at the wall to see what sticks, rather than waste time editing a short that underperforms. It’s a no-brainer for anyone aiming to convert their long, wide form videos to vertical shorts."

Jacksfilms

> "We love YT shorts' massive reach but hate its revenue - that’s why we use OpusClip to bring the cost down."

WildBrain

“I see an increase of 266% for YouTube's shown-in-feed. It also helped me discover my niche.”

Karen V. Kitt, M.Ed. (K)

"Watch time increased by 57%. There has been an increase across the board."

jraahpodcast

"The percentage of those that watch the whole video has increased from 1-3% to 12+%."

veteransarchives

"Some OpusClip videos were the top performing ones on our YouTube and TikTok. On average, our views have gone up 2x in the last few months."

Wake Up Warrior

"Increased my watch time by over 40%, and I tend to gain more subscribers due to my clips versus my long form content."

Closeted Kicks Convos

"OpusClip videos drive more people to long form podcasts. Viewers up by 30%."

matt nappo

"Increased my watch time by hundreds of views. I was getting 60-200 views prior to OpusClip. Since using OpusClip, my views range from 500-1,000."

BurstonWithComedy

"OpusClip increased my watch time by 50%."

RoJo Travel

“I see an increase of 266% for YouTube's shown-in-feed. It also helped me discover my niche.”

Karen V. Kitt, M.Ed. (K)

"Watch time increased by 57%. There has been an increase across the board."

jraahpodcast

"The percentage of those that watch the whole video has increased from 1-3% to 12+%."

veteransarchives

"Some OpusClip videos were the top performing ones on our YouTube and TikTok. On average, our views have gone up 2x in the last few months."

Wake Up Warrior

"Increased my watch time by over 40%, and I tend to gain more subscribers due to my clips versus my long form content."

Closeted Kicks Convos

"OpusClip videos drive more people to long form podcasts. Viewers up by 30%."

matt nappo

"Increased my watch time by hundreds of views. I was getting 60-200 views prior to OpusClip. Since using OpusClip, my views range from 500-1,000."

BurstonWithComedy

"OpusClip increased my watch time by 50%."

RoJo Travel

“I see an increase of 266% for YouTube's shown-in-feed. It also helped me discover my niche.”

Karen V. Kitt, M.Ed. (K)

"Watch time increased by 57%. There has been an increase across the board."

jraahpodcast

"The percentage of those that watch the whole video has increased from 1-3% to 12+%."

veteransarchives

"Some OpusClip videos were the top performing ones on our YouTube and TikTok. On average, our views have gone up 2x in the last few months."

Wake Up Warrior

"Increased my watch time by over 40%, and I tend to gain more subscribers due to my clips versus my long form content."

Closeted Kicks Convos

"OpusClip videos drive more people to long form podcasts. Viewers up by 30%."

matt nappo

"Increased my watch time by hundreds of views. I was getting 60-200 views prior to OpusClip. Since using OpusClip, my views range from 500-1,000."

BurstonWithComedy

"OpusClip increased my watch time by 50%."

RoJo Travel

“I see an increase of 266% for YouTube's shown-in-feed. It also helped me discover my niche.”

Karen V. Kitt, M.Ed. (K)

"Watch time increased by 57%. There has been an increase across the board."

jraahpodcast

"The percentage of those that watch the whole video has increased from 1-3% to 12+%."

veteransarchives

"Some OpusClip videos were the top performing ones on our YouTube and TikTok. On average, our views have gone up 2x in the last few months."

Wake Up Warrior

"Increased my watch time by over 40%, and I tend to gain more subscribers due to my clips versus my long form content."

Closeted Kicks Convos

"OpusClip videos drive more people to long form podcasts. Viewers up by 30%."

matt nappo

"Increased my watch time by hundreds of views. I was getting 60-200 views prior to OpusClip. Since using OpusClip, my views range from 500-1,000."

BurstonWithComedy

"OpusClip increased my watch time by 50%."

RoJo Travel

“I see an increase of 266% for YouTube's shown-in-feed. It also helped me discover my niche.”

Karen V. Kitt, M.Ed. (K)

"Watch time increased by 57%. There has been an increase across the board."

jraahpodcast

"The percentage of those that watch the whole video has increased from 1-3% to 12+%."

veteransarchives

"Some OpusClip videos were the top performing ones on our YouTube and TikTok. On average, our views have gone up 2x in the last few months."

Wake Up Warrior

"Increased my watch time by over 40%, and I tend to gain more subscribers due to my clips versus my long form content."

Closeted Kicks Convos

"OpusClip videos drive more people to long form podcasts. Viewers up by 30%."

matt nappo

"Increased my watch time by hundreds of views. I was getting 60-200 views prior to OpusClip. Since using OpusClip, my views range from 500-1,000."

BurstonWithComedy

"OpusClip increased my watch time by 50%."

RoJo Travel

## Got questions?

### How does OpusClip work?

OpusClip leverages big data to analyze your video content in relation to the latest social and marketing trends from major platforms, and generates a comprehensive understanding of your video for a data-driven decision on content repurposing. It then picks the highlighting moments of your long video, rearranges them into a viral-worthy short and polishes it with dynamic captions, AI-relayout, smooth transition to ensure that the clip is coherent and attention-grabbing, and ends with a strong call-to-action.

### What types of videos can I upload?

You can use OpusClip to clip any video type that you have with our newest model ClipAnything. Whether it's talking-head videos like podcasts and interviews, vlogs, sports, TV shows, or videos with little to no dialogue, ClipAnything understands all the visual, audio and sentiment cues throughout the video, and can clip the best moments from your video. You can also use natural language prompts to clip a specific moment. To learn more about it, please visit the ClipAnything page.

### Which languages are supported?

We support English, German, Spanish, French, Portuguese, Italian, Dutch, Russian, Polish, Indonesian, Ukrainian, Swedish, Turkish, Norwegian, Croatian, Romanian, Slovak, Greek, Danish, Finnish, Hungarian, Czech, Japanese, Korean, Vietnamese and more to come.

### Can I add captions?

Absolutely! In fact, OpusClip automatically adds captions for you with over 99% accuracy! You can change text and edit it freely.

### Is OpusClip free to use?

OpusClip is free to use.

‍
If you are a new user, you get a 7-day free trial of our Pro plan, no credit card required. When the trial ends, you can upgrade to a paid plan or stay on our free-forever plan, which includes 60 credits every month.

‍
We offer paid subscription plans with flexible upload credits, available on both a monthly and yearly basis. Please check out further details above.

### I have more questions!

Please join our Discord or email us at contact@opus.pro if you need help or have any questions or advice for us.

## Get started with OpusClip

Drop a video link or upload a file

Invalid URL

For Pro plan, we support videos from: 

 YouTube,  

 Google Drive,  

 Vimeo,  

 Zoom,  

 Rumble,  

 Twitch,  

 Facebook,  

 LinkedIn,  

 Twitter,  

 Loom,  

 Riverside, 

StreamYard and more.

Currently, we support videos in English, German, Spanish, French, Portuguese and other 20 more languages.

Get free clips

Upload files Auto-edit

or

Upload files Auto-edit

Get 90 Credits for Free 🎁 No credit card required

Trusted by 20M+ video creators

We and our vendors use technology that collects or records personal information about your use of our site so we can improve and personalize our products and services, for analytics and marketing, and to fulfill your requests. We may also share this information with marketing vendors, social media companies, and analytics partners, which may be considered "targeted advertising," "selling," or "sharing" under some state laws. By using our website, you acknowledge and agree to our Terms of Use and Privacy Policy.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How does OpusClip work?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "OpusClip leverages big data to analyze your video content in relation to the latest social and marketing trends from major platforms, and generates a comprehensive understanding of your video for a data-driven decision on content repurposing. It then picks the highlighting moments of your long video, rearranges them into a viral-worthy short and polishes it with dynamic captions, AI-relayout, smooth transition to ensure that the clip is coherent and attention-grabbing, and ends with a strong call-to-action. Learn more"
      }
    },
    {
      "@type": "Question",
      "name": "What types of videos can I upload?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You can use OpusClip to clip any video type that you have with our newest model ClipAnything. Whether it's talking-head videos like podcasts and interviews, vlogs, sports, TV shows, or videos with little to no dialogue, ClipAnything understands all the visual, audio and sentiment cues throughout the video, and can clip the best moments from your video. You can also use natural language prompts to clip a specific moment. To learn more about it, please visit the ClipAnything page."
      }
    },
    {
      "@type": "Question",
      "name": "Which languages are supported?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We support English, German, Spanish, French, Portuguese, Italian, Dutch, Russian, Polish, Indonesian, Ukrainian, Swedish, Turkish, Norwegian, Croatian, Romanian, Slovak, Greek, Danish, Finnish and more to come."
      }
    },
    {
      "@type": "Question",
      "name": "Can I add captions?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Absolutely! In fact, OpusClip automatically adds captions for you with over 97% accuracy! You can change text and edit it freely."
      }
    },
    {
      "@type": "Question",
      "name": "Is OpusClip free to use?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "OpusClip is free to use.If you are a new user, you will enjoy a 7-day free trial of our Pro Plan, which gives you 90 minutes of video processing time (~30 downloadable clips).Once your free trial ends, you can either upgrade to paid subscription, or use our free-forever plan with 60 minutes of video processing time refreshed monthly.We offer paid subscription plans with flexible upload credits, available on both a monthly and yearly basis. Please check out further details above."
      }
    },
    {
      "@type": "Question",
      "name": "I have more questions!",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Please join our Discord or email us at contact@opus.pro if you need help or have any questions or advice for us."
      }
    }
  ]
}

```

## Docs — https://help.opus.pro/docs/article/introduction-to-opusclip

> ## Documentation Index
> 
> Fetch the complete documentation index at: https://help.opus.pro/llms.txt
> Use this file to discover all available pages before exploring further.

# Introduction to OpusClip

OpusClip is the #1 video clipping tool that turns long videos into shorts, and publishes them on all social platforms with one click.

YouTube video player

## Getting Started

Before creating your first clips, log in to your account, set up your Brand Kit, and connect your social accounts.

> [card] Add Your Brand Kit

> [card] Add Your Social Accounts

> [card] Set Up Your Team Workspace

## ClipAnything

ClipAnything is the first-ever multimodal AI clipping that lets you clip any moment from ANY video using visual, audio, and sentiment cues, including videos with little to no dialogue.

> [card] What is ClipAnything?

> [card] How to use ClipAnything?

> [card] ClipAnything Prompt Manual

## Submit Your Video

Start your first project by importing your original long video from various online platforms or local files.

> [card] Video Sources Supported

> [card] Video Length Supported

> [card] Video Languages Supported

## Create with Recipe

Save your editing setup as a Recipe, then reuse it on every new video.

> [card] How to Use Recipes

> [card] Create and Save a Custom Recipe

> [card] Edit, Rename, Duplicate, or Delete a Recipe

> [card] How Do Recipes and Brand Kit Work Together?

## Customize Your Clips

After uploading your video, you can give our AI the specific instructions to tailor the content to your needs.

> [card] Add Logo and Fonts

> [card] Adjust Aspect Ratio

> [card] Choose Clip Length

> [card] Clip a Specific Timeframe

> [card] Use Prompts to Clip Specific Moments

## Get Your Clips

Once you get everything set up and click the "Get clips with one click!", you will see all of the clips on the results page. For videos of different lengths, you may get different amounts of clips.

> [card] Number of Clips Generated?

> [card] Result Page Walkthrough

## Edit Your Clips

If you like the clips but want to make some minor tweaks, our in-app video editor has you covered!
With our powerful Editor, you can do both text-based and timeline-based editing.

> [card] Change Layout

> [card] Manual Reframe

> [card] Change Captions

> [card] AI Emojis or Keywords

> [card] Trim and Extend

> [card] Add Text-Overlay

> [card] Add Transition Effects

> [card] Remove Fillers and Pauses

> [card] AI B-Roll

> [card] AI Voiceover

## Manage Your Clips

You can save and manage your clips.

> [card] Save Your Projects

## Publish Your Projects

After selecting your favorite clips, you can easily publish your projects across multiple social platforms.

> [card] Add Social Accounts

> [card] Schedule Your Clips

> [card] Customize Your Post

## Export to XML

If you want to make further edits, you can also export your clips as an XML file and edit them in professional editing tools like Adobe Premiere or Davinci Resolve.

> [card] Import to Adobe Premiere Pro

> [card] Import to DaVinci Resolve

## Others

You can find more information in the sections below.

> [card] Email Notification

> [card] Email Log In

> [card] Billing and Payment

> [card] API

> [card] FAQs

This documentation is built and hosted on Mintlify, a developer documentation platform.

## API reference overview — https://help.opus.pro/api-reference/overview

> ## Documentation Index
> 
> Fetch the complete documentation index at: https://help.opus.pro/llms.txt
> Use this file to discover all available pages before exploring further.

# Overview

The `OpusClip API` empowers you to transform long-form videos into viral, short-form clips tailored to your preferences—at scale.
With just a few steps, you can seamlessly integrate video transformation capabilities into your applications.
To begin using the OpusClip API, you will need an API key, which serves as your authentication credential.

The `OpusClip API` provides the following endpoints to streamline the video processing workflow.
Each submitted video is managed as a project, allowing you to track and organize your content efficiently.

## Quickstart

> [card] Make your first API request
> 
> A complete guide to creating and querying projects and clips.

> [card] Create a Project
> 
> Detailed API documentation to create a new project.

> [card] Query Clips
> 
> Fetch clip details with this API specification.

> [card] Brand Templates
> 
> Customize the appearance of your clips with brand templates.

> [card] Share a Project
> 
> Share your projects with others using this API endpoint.

> [card] Social Posting
> 
> Generate social copy and publish or schedule clips to connected accounts.

> [card] Webhook
> 
> Receive real-time notifications from the API with webhooks.

> [card] Edit Clips
> 
> Trim and extend a clip and fix typos in captions.

## Accessing the API & Requirements

After getting access to the OpusClip API, you can find your organization’s API access key in the lower left corner of the dashboard.

API access is available on Pro (Beta), Max, and Business plans. See Limitations for plan-specific limits.

## Requirements

1. Generate an API key from your dashboard.
2. Ensure you have sufficient credits. Remaining credits can be viewed in the credits tab in the top right corner of the dashboard.
3. Check your storage capacity. While we’re enhancing storage usage visibility, your account manager will keep you updated. Stay tuned!

## Limitations

> [card] Credits
> 
> Ensure your account has sufficient credits to process the video before submitting a new project.

> [card] Rate Limit
> 
> The standard OpusClip API rate limit is `30` requests per minute per API key.

> [card] Social Posting Rate Limits
> 
> Social posting endpoints use separate per-endpoint rate limits.

> [card] Video Duration & Size Limit
> 
> The maximum video duration is `10` hours, with a maximum file size of `30` GB.

> [card] Storage Limit
> 
> By default, all projects expire in `30` days. If auto-save is enabled for your account, projects will be
> automatically saved to your storage.

> [card] Concurrency Limit
> 
> Pro Beta & Max: up to `4` projects in parallel.
> Business: up to `50` projects in parallel.

> [card] Supported Languages
> 
> We support over 20 languages. Please take a look at the list of supported languages.

> [card] Monthly Cap (Pro Beta & Max)
> 
> Pro Beta and Max plans include 15 hours of API video per month. Business is per contract.

## Essential Information

> [card] Understand API Pricing
> 
> Learn how credits are calculated based on the length of your video submissions. 1 Credit = 1 minute of video
> processing.

> [card] How Storage Works
> 
> Discover flexible storage options tailored to different plans. Free trial and Pro plan users enjoy seamless
> cloud storage.

> [card] Help Center
> 
> Before creating your first clips, log in to your account, set up your brand template, and connect your social
> accounts.

> [card] Per-project minimum (NEW)
> 
> API projects have a 10-credit minimum (about 10 minutes of clip time). Web submissions are unaffected.

## Contact Us

For any inquiries regarding the API, please contact us through your dedicated VIP support group on Slack.

This documentation is built and hosted on Mintlify, a developer documentation platform.

## MCP and agent setup guide — https://help.opus.pro/api-reference/agent-setup

> ## Documentation Index
> 
> Fetch the complete documentation index at: https://help.opus.pro/llms.txt
> Use this file to discover all available pages before exploring further.

# OpusClip MCP Server

Connect OpusClip to an AI agent and work from natural-language prompts such as "clip this video" or "schedule this clip to post tomorrow at 9am."

Pro-tier API access is in Beta. The limits described on Limitations apply to Pro Beta and Max unless noted otherwise. Business customers have API access per their contract.

This page covers the MCP Server (`mcp.opus.pro/mcp`) for Cursor, Cline, Claude Code, ChatGPT / Codex, and other MCP hosts. Using Claude.ai? Use the Claude Connector instead. Prefer an API-key code package? See the Skill.

1. Install

OpusClip runs as a hosted MCP server — nothing to install or run locally, and OAuth sign-in on first use (no API key):

```
https://mcp.opus.pro/mcp

```

The MCP Server exposes the full tool catalog, including thumbnail, speech, music, and video generation. (The Claude Connector is a separate endpoint for Claude.ai: workflow tools only, and publishing there requires the user to confirm in OpusClip.) Any OpusClip account can complete the OAuth flow and view the tool catalog. Calling a tool requires Pro Beta, Max, or Business plan access; without it, the host returns an upgrade prompt.

#### Install from a directory (one-click)

OpusClip is listed across the agent-discovery ecosystem — the fastest ways to add it (all connect to `https://mcp.opus.pro/mcp`; complete the OAuth sign-in on first use):

- npm — `npx @opusclip/mcp`, or add it to your host config:

```json
{ "mcpServers": { "opusclip": { "command": "npx", "args": ["-y", "@opusclip/mcp"] } } }

```

- MCP Registry — search `opusclip` (server name `io.github.opus-pro/opusclip`).
- Smithery — smithery.ai/servers/opusclip/opusclip.
- Cursor — search `OpusClip` on cursor.directory, or use an Add to Cursor deep link.
- Cline — search `OpusClip` in the Cline MCP Marketplace.

#### Other MCP hosts (manual config)

Point your host at `https://mcp.opus.pro/mcp` and complete the OAuth flow when prompted. For example, Cursor (`~/.cursor/mcp.json`) or Cline (`cline_mcp_settings.json`):

```json
{ "mcpServers": { "opusclip": { "url": "https://mcp.opus.pro/mcp" } } }

```

#### Tool catalog

The MCP Server exposes the 37 tools below: 29 workflow tools, plus 8 media tools that only mcp.opus.pro serves.

The Claude Connector is not the same surface. It exposes the same 29 workflow tools and none of the media tools, and — the difference that matters most — its posting, scheduling, unscheduling, and project-sharing tools do not commit: they return a link the user confirms in OpusClip. On this endpoint those same four tools commit directly, because you configured `mcp.opus.pro` yourself rather than reaching it through a listed connector. Do not assume a prompt that works here behaves identically there.

> [accordion] Read tools (15) — no approval prompt
> 
> - `opusclip_whoami` — identity check for the connected org
> - `opusclip_get_usage` — show the org's current API usage against its cap
> - `opusclip_list_projects` — list recent clip projects
> - `opusclip_list_clips` — list clips inside a project
> - `opusclip_describe_clip` — fetch a single clip's detail (transcript, layout, render status)
> - `opusclip_list_collections` — list collections
> - `opusclip_list_clips_in_collection` — list clips inside a collection
> - `opusclip_list_brand_templates` — list brand templates
> - `opusclip_list_social_accounts` — list connected social accounts
> - `opusclip_list_scheduled_posts` — list scheduled and recent posts (returns the `schedule_id` that unscheduling requires)
> - `opusclip_get_transcript` — fetch a project's source-video transcript
> - `opusclip_get_social_copy_job` — fetch a social copy job
> - `opusclip_analyze_video` — report what is on screen across a time range of the source video: faces and people with their positions, screen regions, document layout, and whether the person on camera is the one speaking · asynchronous — one call with `projectId`, `clipId`, `startMs` and `endMs` starts it and returns a `task_id`, then call again with `taskId` alone until `status` is `completed` and `segments` appear · offsets are measured from the start of the source video, not the clip · changes nothing and spends no credits
> - `opusclip_list_pinterest_boards` — list the boards a connected Pinterest account can pin to. Pinterest requires a board on every pin, so pass the board ID as `boardId` to `create_post_task` or `schedule_publish`.
> - `opusclip_preview_clips` — show a project's top clips as a playable card grid in chat (6 by default; set `limit`, or `clipId` for a single clip). Hosts that do not support MCP Apps get the same clip data as JSON.

> [accordion] Write tools (14) — approval prompt per call
> 
> - `opusclip_submit_project` — clip a YouTube or Vimeo URL · consumes credits
> - `opusclip_create_upload_link` — get a signed URL to upload a local video
> - `opusclip_edit_clip` — edit a clip with named operations in one call: captions, emoji, and keyword-highlight toggles; filler-word and pause removal; section trim, split, drop, and reorder; phrase cutting; caption colour, position, and casing; clip dubbing; and undo · re-renders the preview
> - `opusclip_create_censor_job` — bleep or mask flagged content · consumes credits
> - `opusclip_share_project` — make a project publicly viewable
> - `opusclip_create_collection` — create a collection
> - `opusclip_add_clip_to_collection` — add a clip to a collection
> - `opusclip_export_clip` — get one clip's HD download URL (ready / rendering / unavailable)
> - `opusclip_export_collection` — get HD download URLs for every clip in a collection
> - `opusclip_duplicate_clip` — copy a clip to ` (Copy)`; free, no re-render
> - `opusclip_create_social_copy_job` — generate platform-specific social copy
> - `opusclip_create_post_task` — post a clip to a connected social account · Pinterest needs a `boardId`
> - `opusclip_schedule_publish` — schedule a clip for future posting · Pinterest needs a `boardId`
> - `opusclip_unschedule_publish` — cancel a previously scheduled post

> [accordion] Media tools (8) — mcp.opus.pro only
> 
> - `opusclip_create_thumbnail_job` — generate thumbnail options for a clip · consumes credits
> - `opusclip_get_thumbnail_job` — fetch a thumbnail job's status and results
> - `opusclip_create_speech_job` — generate a voiceover from text, with 30 prebuilt voices and optional style direction (up to 6,000 characters; each CJK character counts as 3) · consumes credits
> - `opusclip_create_music_job` — generate a music track from a prompt: genre, instruments, BPM, structure, and mood, plus lyrics or "instrumental only" · consumes credits
> - `opusclip_create_video_job` — generate an MP4 clip from a prompt or a first frame. Hailuo 3: 5–15 seconds, 768p or 2K, can start and end on a given frame. Seedance 2.5: 4–30 seconds, 480p or 720p, optional native audio · consumes credits
> - `opusclip_get_media_generation_job` — fetch a speech, music, or video job's status, credits charged, and download URLs (valid for 24 hours)
> - `opusclip_analyze_reference_media` — analyze a reference video or audio file (up to 300 seconds) against your prompt · holds 15 credits while it runs, then charges the actual cost
> - `opusclip_get_reference_analysis` — fetch an analysis result and the credits charged
> 
> Speech, music, and video generation have a fixed price. Before it spends anything, the agent gets a free quote (`maxCredits: 0`) and shows you the price. Each call sets the most credits it may spend, so it never charges more than you approved. Credits are held when the job starts, charged when it succeeds, and released if it fails.

Retired tools: `opusclip_get_editing_script`, `opusclip_apply_editing_script`, and `opusclip_create_media_generation_job` are no longer listed. An agent that calls one from an outdated tool list is pointed to its replacement.

`list_clips` and `describe_clip` return preview URLs only — the HD download URL comes from `export_clip` (one clip) or `export_collection` (a collection).

#### Troubleshooting

> [accordion] OAuth fails or returns 'No matching client'
> 
> Sign in with the same identity provider used to create the OpusClip account (email, Google, or Apple).

> [accordion] Tools return 'API access not enabled for this org'
> 
> The org does not have the API entitlement. Pro Beta and Max orgs receive it automatically. Otherwise, contact sales.

> [accordion] Which org does the connector use for a multi-org user?
> 
> The one picked on the OAuth consent screen at connect time. It is fixed for the life of the connection, and no tool can switch it — there is no `list_orgs`. To act in a different org, disconnect and reconnect, choosing that org while signing in. `whoami` reports the current one.

> [accordion] 401 errors keep firing
> 
> Hosts refresh tokens automatically. If refresh fails persistently, remove the connector and re-add it.

> [accordion] 403 or 429 responses
> 
> `403` indicates the monthly cap (`15h` / `900` credits per workspace) has been hit. The cap resets on the first day of the next month (UTC). `429` indicates the concurrent-project limit (`4`) has been hit and clears as in-flight projects finish. See Limitations.

Tools consume credits and inherit the Pro Beta & Max caps (`15h` monthly, `10`-credit per-project floor, `4` concurrent projects). See Limitations.

2. Try it

Clip a video

> Clip this YouTube video and give me the top 5 best clips
> `https://youtube.com/watch?v=...`

Inline edits

> Fix the typo in caption 4 of clip 3.

## What's next

- Using Claude.ai? See the Claude Connector.
- Prefer an API-key code package? See the Skill.
- Wondering what changed? See the release notes.
- Need higher limits? Contact sales.
- On a Business plan? Your custom limits live in your contract. Talk to your account manager for details.

This documentation is built and hosted on Mintlify, a developer documentation platform.

## OpusClip MCP server page — https://www.opus.pro/mcp

Page image: https://public.cdn.opus.pro/assets/mcp/clip-mcp-server.webp

OpusClip 4.0 is here. Become a content powerhouse.See what's new

OpusClip homepage My dashboard Sign in Sign up - It’s FREE Join waitlist

## Clip and edit from any agent

- The video MCP server Turns long videos into short, ready‑to‑post clips right inside your AI assistant.
- For developers and agent users Your agent calls OpusClip like any other tool. No custom integration,  no extra app.
- 2-minute setup Connect once and sign in — that's it. Nothing to download or configure.
- Free to start Try it for free, upgrade when you need more. You only pay for what you make.
- Works in Claude, Cursor, ChatGPT, VS Code The same setup runs in every AI tool you already use — no extra steps.

## Six tools your agent can call

Clip viral moments

Score a long video and cut the highest-engagement momentsCaption

Burn in animated, styled subtitlesReframe

Convert to 9:16 / 1:1 / 16:9 with subject trackingEdit

Trim to the millisecond, fix caption text, cut filler wordsRepurpose

Re-edit a clip for TikTok / Reels / Shorts / LinkedInSchedule

Queue finished clips to connected social accounts

- Clip Find highlights and cut short clips from a long video
- Find viral moments Score a video and return the highest-engagement moments
- Caption Burn in animated, styled subtitles
- Reframe Convert to 9:16 / 1:1 / 16:9 with subject tracking
- Repurpose Re-edit a clip for TikTok / Reels / Shorts / LinkedIn
- Schedule Queue finished clips to connected social accounts

## Try it with one prompt

Ask in plain language. Works on podcasts, webinars, sales calls, and livestreams.

- Clip Turn this YouTube video into 10 viral clips.Copy prompt
- Reframe and caption Reframe my webinar to 9:16 and caption it.Copy prompt
- Find viral moments Find the best moment in this podcast and translate it to Spanish.Copy prompt

## What people are building

Try these copy and paste templates for the most popular workflows with our MCP.

 Creator & socialTurn any longform video into an email newsletter, using the OpusClip and beehiiv MCPs Parker Miller Creator & social

 Creator & socialCatch the algorithm reviving an old video and clip it while it's hot Sachin Kumar Creator & social

 Creator & socialClip the moments your live chat exploded Conor Eliot Creator & social

View all templates

## Best video MCP servers

| MCP server | Clipping intelligence | OAuth (no keys) | Free tier | Clients |
| --- | --- | --- | --- | --- |
| OpusClip | Yes (virality scoring) | Yes | Yes | Claude, Cursor, Cline, ChatGPT |
| HeyGen | No (generation / avatars) | Yes | Yes | Claude, Cursor,  ChatGPT |
| VEED | No (generation) | Partial | Trial | MCP clients |
| Submagic | Yes | API key | Trial | Claude, Cursor |
| FFmpeg (DIY) | No — manual | N/A | Self-host | N/A |

## Trusted at scale

The most powerful video editing MCP that works on any video. Built for speed, accuracy, and creative flexibility.

- 1B+ clips generated
- ~90s for 10 clips
- 10x faster than real-time

## Connect your AI agent  to video clipping and editing

The MCP server for turning long video into viral-ready shorts

Connect now View documentation

## Got questions?

### What is the OpusClip MCP server?

It’s a Model Context Protocol server that exposes OpusClip’s video tools — clip, caption, reframe, edit, repurpose, schedule_post to AI agents. Any MCP-compatible client (Claude, Cursor, ChatGPT) can call it to turn long video into short, captioned, vertical clips in one conversation.

### What is a video MCP (and why use one)?

A video MCP server lets an AI agent create or edit video by calling a standard protocol instead of a custom integration. You install it once, and the agent gains video tools it can invoke on command, no separate app, no leaving the chat or editor.

### How do I install the OpusClip MCP server?

Run one command — for Claude Code: ‘claude mcp add --transport http opusclip https://mcp.opus.pro/mcp’ or add the URL in your client’s MCP settings. Sign in with OAuth and you’re done in about two minutes. The same server works across Claude, Cursor, and ChatGPT.

### Which clients and agents are supported?

Claude (Desktop, web, Code), Cursor, and ChatGPT via the Apps SDK, plus any MCP-compatible client. The same tools are available everywhere; only the install step differs per client.

### Do I need an API key?

No, the MCP connection uses OAuth, so you sign in once and your account and credits carry through. API keys (opk_) are only needed if you call the OpusClip REST API directly outside of an MCP client.

### What tools does the OpusClip MCP expose?

29, all prefixed `opusclip_`. The ones agents call most: submit_project (clip a video URL, with captions, reframe, filler-word removal, and brand template as parameters), list_clips (ranked clips with virality scores), get_transcript (per-word timing), get_editing_script and apply_editing_script (frame-level edits: trims, caption fixes, retiming), create_censor_job (profanity censor), export_clip (HD, 4K, or an Adobe Premiere XML project file), create_social_copy_job (titles, descriptions, hashtags), and schedule_publish (queue to connected social accounts). The rest cover projects, collections, brand templates, social accounts, and usage. Agents chain them in one request.

### Is the OpusClip MCP server free?

Yes, there’s a free trial so you can clip videos through the MCP without paying, then a Pro plan for higher volume with metered, per-render-minute pricing and no per-seat fees. You connect with your existing OpusClip account.

### What’s the difference between a video clipping/video editing MCP and generation MCP?

OpusClip is a video clipping and editing MCP that turns existing long video into short, ready-to-post clips with viral-moment detection. A generation MCP (e.g. Agent Opus) creates new video from prompts.

### How is OpusClip’s MCP different from HeyGen’s or VEED’s?

HeyGen and VEED MCPs focus on generating video (avatars, text-to-video). OpusClip’s MCP repurposes video you already have into short clips with virality scoring, captions, and reframing, the ‘turn this long video into shorts’ job, which those generation MCPs don’t do. It also provides video editing capabilities.

### What are the rate limits and pricing?

The free trial covers prototyping, and Pro gives you more credits for production volume. The MCP uses the same credit balance as your OpusClip account. Different jobs use different amounts of credits, and your agent can check your remaining balance before it starts one. Rate limits scale with your plan, and the server returns standard 429s with retry headers so agents can back off gracefully.

### Is my video data private?

Yes. Work is tied to your authenticated OpusClip account, renders are sandboxed, and nothing is published until you approve it. Review OpusClip’s data-handling and retention terms for specifics.

### How do I use the OpusClip MCP in my own agent?

Point your MCP-compatible framework (OpenAI Agents SDK, LangChain, CrewAI, or any client) at https://mcp.opus.pro/mcp and authenticate. The server advertises its tools automatically, so your agent can discover and call clip, caption, reframe, and more.

## Agent Opus — https://www.opus.pro/agent

Page image: https://cdn.prod.website-files.com/6388604483b03a9ecb34d695/6a6b4e67e18e529f8ee644d6_results-fans-3.webp

Agent Opus Get started for free

## From idea to generation

DiscoverGeneratePublish

## Explore viral formats from creators and brands

AI Ads

B-Roll Enhancement

AI Ads

Explainer

AI Ads

Explainer

AI Ads

Explainer

Personal Narrative

Audio to video

Audio to video

AI Ads

Explainer

Explore more

## Make every video drive results for your business

### Reach millions of new viewers

Reach millions of new viewers

Create videos by remixing viral formats proven to drive views, reach millions of new viewers, and grow your audience across every platform.

### Turn viewers into real fans

Turn viewers into real fans

Stay consistent across every platform, grow your presence month over month, and build a brand that people actually recognize.

### Reach your business goals

Reach your business goals

Turn your ideas into videos that drive real results. More leads, more sales, more revenue (without the production costs).

### Scale your ad campaigns

Scale your ad campaigns

Upload your brand assets once and automatically generate new ad variants whenever you need them. Test more, spend smarter, and scale what works.

### Turn your brand into a content machine

Turn your brand into a content machine

Feed in your brand assets, voice, and style once. Every video Agent Opus generates looks and sounds like you, at any scale.

marcus4america

2.9M

lensonlegends

820K

dubairealestateacademy

307K

marcus4america

## Create your first video with Agent Opus

Start with an idea or upload audio Create video See demos

or Upload audio

Get 90 Credits for Free  🎁

No credit card required

Get 90 Credits for Free 🎁 No credit card required

We and our vendors use technology that collects or records personal information about your use of our site so we can improve and personalize our products and services, for analytics and marketing, and to fulfill your requests. We may also share this information with marketing vendors, social media companies, and analytics partners, which may be considered "targeted advertising," "selling," or "sharing" under some state laws. By using our website, you acknowledge and agree to our Terms of Use and Privacy Policy.

## ClipAnything — https://www.opus.pro/clipanything

Page image: https://cdn.prod.website-files.com/6388604483b03a9ecb34d695/66ab65ac507c8f697633d3c6_vlog.webp

OpusClip 4.0 is here. Become a content powerhouse.See what's new

OpusClip homepage My dashboard Sign in Sign Up - It’s Free Join waitlist

## Just type your prompt.

We will clip the right moments for you from any video.

### Source video

 Vlog Sports TV Show Documentary

## What should I use ClipAnything for?

Social media managerGive me the moments most likely to go viral on social media VloggerCreate a summarization of all the steps James Hobson takes to create and test the bionic arm Red carpetFind the red carpet moments of Emma Stone PodcasterFind the most social-worthy Q&A NewsGive me Mark Zuckerberg's complete opening statement at the senate hearing SportsGive me a Lionel Messi goal

MusicFind me the hook and chorus AnimationFind moments that are most likely to attract kid viewers ProducerCreate a teaser for the 2022 Oscar featuring Will Smith smacking Chris Rock GamerGive me the scene where the player kills the enemy with a stone Food vloggerClip my exciting reactions to tasting shawarma

Red carpetFind the red carpet moments of Emma Stone PodcasterFind the most social-worthy Q&A NewsGive me Mark Zuckerberg's complete opening statement at the senate hearing Social media managerGive me the moments most likely to go viral on social media SportsGive me a Lionel Messi goal VloggerCreate a summarization of all the steps James Hobson takes to create and test the bionic arm

### Find a specific moment

Use prompts to find a scene, action, character, event, emotional moment, social-worthy topic, and more.

### Create a teaser

Create an engaging teaser to direct more traffic to your original video.

### Clip non-talking videos

Our powerful visual, audio, and sentiment analysis makes it possible to clip videos with little to no dialogue.

### Compile a highlight reel

Our AI seamlessly stitches together scenes from different parts of the video to highlight a specific theme.

### Turn long videos into short & mid-form clips

Create viral short-form or medium-length clips for up to 15 minutes.

### Reframe videos to other formats

Use our AI Reframe to seamlessly turn your videos to 9:16, 1:1, or cinematic 16:9.

## Professional-grade storytelling in every clip. All made possible with multi-modal AI and in collaboration with award-winning producers.

1

### Analyze everything in any video

State-of-the-art video understanding that analyzes each frame through visual, audio, and sentiment cues, identifying objects, scenes, actions, sounds, emotions, texts, and more. Each scene is then rated based on its virality potential.

2

### Clip any video with customized prompts

Whether you want to compile all the scoring from a sports game, or highlight the best scene from your travel vlog, just type your prompts, and we'll personalize your clips and automatically capture key moments to match your vision.

3

### ReframeAnything™️ into social ready clips Alpha

Whether it's a football soaring across the field, a whale gliding through the ocean, or a host speaking in the newsroom, our ReframeAnything™️ identifies key objects and actions, tracks them across frames, and seamlessly reframes your clips to 9:16, 1:1, and cinematic 16:9.

## How to use ClipAnything

### Hands-Free Mode

1. Just drop your video
2. Click "Get clips in 1 click"

Our AI will automatically detect your video genre, and apply the best prompts for your clips.

or

### Custom Mode

1. Drop your video
2. Select your video genre
3. Type your prompt
4. Click "Get clips in 1 click"

We will create clips based on what you want.

## Anything vs Basic

Video type User prompt Visual understanding Audio understanding Sentiment analysis Narratives Reasoning

### ClipAnything

Extending beyond just talking-head videos, ClipAnything can clip any type of video, including but not limited to vlogs, sports, TV shows, behind-the-scenes, news, music, and videos with little to no dialogue.

vs

### ClipBasic

Can only clip talking-head videos well.

### ClipAnything

Users can use natural language prompts (whether sentences or keywords) to find any scene, action, character, event, emotional moment, viral topic, and more.

To learn more about prompts, please visit ClipAnything Prompts Manual.

vs

### ClipBasic

Users can only write prompts using keywords mentioned in the original video.

### ClipAnything

Analyze and understand everything on screen, including but not limited to:

- Objects: Characters, animals, items
- Colors: Yellow flowers, a girl in a purple dress
- Actions: Patrick Mahomes throwing a touchdown, a host reviewing a product
- Text/Overlays: Scoreboards, name cards, logo
- Style

vs

### ClipBasic

Limited capability that only understands speaker positions.

### ClipAnything

Extending beyond understanding conversations, ClipAnything:

- Accurately identifies which speaker is talking.
- Understands a wide range of sounds, including but not limited to: Emotional Sounds: Laughter, cheering, shouting, arguing Environmental Sounds: Bird chirping Sound Effects: Glass shattering, car honking Others: Music and more

vs

### ClipBasic

Relies solely on the transcript to understand spoken words.

### ClipAnything

Powerful sentiment analysis that understands a range of emotions, such as happiness, joy, sorrow, surprise, sadness, couple arguing, and more.

vs

### ClipBasic

No sentiment analysis.

### ClipAnything

Narratives refer to the storylines or the structured progression of events that are conveyed through the video.

ClipAnything has a rich narrative library in collab with award-winning producers, applying the best narratives to your clips based on your video genre.

vs

### ClipBasic

No narratives.

### ClipAnything

ClipAnything excels in video scene analysis, seamlessly integrating text, voice, emotion, and visuals for comprehensive understanding. It performs deep, multimodal reasoning to infer meaning and intent from diverse data.

ClipAnything not only understands in-scene content but also excels at cross-scene analysis, providing insights with remarkable depth and clarity.

vs

### ClipBasic

No reasoning capabilities.

## State-of-the-art Performance

| | ClipAnything-1.0 | Gemini-1.5 | GPT-4V/o | InternVideo | VideoChat2 |
| --- | --- | --- | --- | --- | --- |
| Long-form Video | | | | | |
| Understanding (QA) | | | | | |
| MovieChat-1K | 164 | 121.3 | 110.7 | - | - |
| Mid-Length Video | | | | | |
| Understanding (QA) | | | | | |
| EgoSchema | 69.2% | 63.2% | 72.2% | 41.1% | 54.4% |
| Short-Length Video | | | | | |
| Understanding (QA) | | | | | |
| NeXT-QA | 72.6% | 70.9% | 71.5% | 49.1% | 68.6% |
| Temporal Understanding | | | | | |
| Something-Something-V2 | 75.3% | 74.2% | 71.9% | 77.1% | - |
| Video Repurposing | | | | | |
| Repurpose-10K | 24.9% | 15.7% | 17.7% | 2.7% | 4.2% |

## Also available via API and MCP

### OpusClip API

Run AI editing programmatically. One call sends a video in and returns finished clips, no browser in the loop.

Get an API key API docs

### OpusClip MCP

Give Claude, Cursor or ChatGPT direct access to AI editing. 25 tools in one connector, from clip to scheduled post.

Connect MCP MCP docs

## Got questions?

### What is ClipAnything and how does it work?

ClipAnything is the first-ever multimodal AI video clipping software that lets you clip any moment from any video using visual, audio, and sentiment cues.

ClipAnything uses state-of-the-art video understanding that analyzes each frame through visual, audio, and sentiment cues, identifying objects, scenes, actions, sounds, emotions, texts, and more. Each scene is then rated based on its virality potential.

You can use natural language prompts to instruct ClipAnything AI to find a scene, action, character, event, emotional moment, viral topic, and more. It's truly the best way to clip videos.

### What can I use ClipAnything for?

You can use ClipAnything to clip any video, not just talking-head videos, but also vlogs, sports, TV shows, news, music, and videos with little to no dialogue.

You can use it to create highlights, teasers, BTS, compilations and more. To see more examples of how you can use ClipAnything, please visit this page.

### How to use ClipAnything?

Please follow the steps in this article to use it.

### What are prompts and how do I use prompts to find what I want?

A prompt is a text phrase that the ClipAnything AI interprets to clip your videos. You can type your prompt to find a scene, action, character, event, emotional moment, social-worthy topic, and more. A well-crafted prompt can help our AI find the exact moments you want from your original video.

  To learn more about prompts and its best practices, please go to ClipAnything Prompts Manual.

### What are the differences between ClipAnything vs. ClipBasic?

ClipAnything is the first-ever AI clipping tool that surpasses ClipBasic in all aspects.

ClipAnything has powerful visual understanding, audio understanding, and sentiment analysis that offers a deeper understanding of your content. It supports a wider range of video types compared to ClipBasic, including but not limited to vlogs, sports, TV shows, and videos with little to no dialogue. You can also use natural language prompts to instruct ClipAnything to find a specific moment or character, giving you more precise and tailored clips.

To find more about the differences between ClipAnything and ClipBasic, please visit this page.

### I have more questions!

Please visit our help center to find more FAQs about ClipAnything.

## Use ClipAnything to create professional clips from any video today.

Clip any video now

We and our vendors use technology that collects or records personal information about your use of our site so we can improve and personalize our products and services, for analytics and marketing, and to fulfill your requests. We may also share this information with marketing vendors, social media companies, and analytics partners, which may be considered "targeted advertising," "selling," or "sharing" under some state laws. By using our website, you acknowledge and agree to our Terms of Use and Privacy Policy.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is ClipAnything and how does it work?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ClipAnything is the first-ever multimodal AI video clipping software that lets you clip any moment from any video using visual, audio, and sentiment cues.ClipAnything uses state-of-the-art video understanding that analyzes each frame through visual, audio, and sentiment cues, identifying objects, scenes, actions, sounds, emotions, texts, and more. Each scene is then rated based on its virality potential.You can use natural language prompts to instruct ClipAnything AI to find a scene, action, character, event, emotional moment, viral topic, and more. It's truly the best way to clip videos."
      }
    },
    {
      "@type": "Question",
      "name": "What can I use ClipAnything for?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You can use ClipAnything to clip any video, not just talking-head videos, but also vlogs, sports, TV shows, news, music, and videos with little to no dialogue.You can use it to create highlights, teasers, BTS, compilations and more. To see more examples of how you can use ClipAnything, please visit this page."
      }
    },
    {
      "@type": "Question",
      "name": "How to use ClipAnything?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Please follow the steps in this article to use it."
      }
    },
    {
      "@type": "Question",
      "name": "What are prompts and how do I use prompts to find what I want?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A prompt is a text phrase that the ClipAnything AI interprets to clip your videos. You can type your prompt to find a scene, action, character, event, emotional moment, social-worthy topic, and more. A well-crafted prompt can help our AI find the exact moments you want from your original video.  To learn more about prompts and its best practices, please go to ClipAnything Prompts Manual."
      }
    },
    {
      "@type": "Question",
      "name": "What are the differences between ClipAnything vs. ClipBasic?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ClipAnything is the first-ever AI clipping tool that surpasses ClipBasic in all aspects.ClipAnything has powerful visual understanding, audio understanding, and sentiment analysis that offers a deeper understanding of your content. It supports a wider range of video types compared to ClipBasic, including but not limited to vlogs, sports, TV shows, and videos with little to no dialogue. You can also use natural language prompts to instruct ClipAnything to find a specific moment or character, giving you more precise and tailored clips.To find more about the differences between ClipAnything and ClipBasic, please visit this page."
      }
    },
    {
      "@type": "Question",
      "name": "I have more questions!",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Please visit our help center to find more FAQs about ClipAnything."
      }
    }
  ]
}

```
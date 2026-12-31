# Contributing

Top AI Music Video Generators (2026) holds one YAML file per tool in `entries/tools/`, one per open-source repo in `entries/repos/`, and the shared ids every entry uses in `taxonomy/`. The videos live in [AI Music Videos](https://github.com/aimvgg/awesome-ai-music-videos).

## What gets listed

- **Tools:** anything hosted that people use to make AI music videos: music video generators, video models, song and voice generators, editors, clip search, upscaling, captions.
- **Repos:** open-source code for making them: frameworks, agent skills, templates, engines, MCP servers, or the source of one video. A repo needs 100 or more stars, or 14 or more days of active development.
- Makers may submit their own tool or repo. Say so in `affiliation`, and use no tracking or affiliate links.
- Tools and repos rank by how many listed videos were made with them, so the best way up the list is a video entry that names yours.

## Three ways to submit

On GitHub, click **Add file**, then **Create new file**. Name a tool `entries/tools/<slug>.yml` and a repo `entries/repos/<owner>--<repo>.yml`. Paste an example below, change it, then click **Propose changes**. GitHub forks the repo and opens the pull request.

One entry per pull request.

## Tools

**Minimal tool entry (only the required fields)**, as `entries/tools/your-tool.yml`:

```yaml
# yaml-language-server: $schema=../../schema/tool.json
type: tool
name: Your Tool
category: [music-video-generator]
```

**Full tool entry**, as `entries/tools/your-tool.yml`:

```yaml
# yaml-language-server: $schema=../../schema/tool.json
type: tool
name: Your Tool
slug: your-tool                         # lowercase; the id in URLs and in video entries
url: https://your-tool.example
category: [music-video-generator]       # 1 to 3 ids from taxonomy/tool-categories.yml
tagline: Song in, music video out.      # 80 characters at most
description: |
  What it does in plain words, 600 characters at most. Load a song and a few images,
  get a timed scene plan, reroll the scenes you don't like, export an MP4.
inputs: [song, images, prompt]          # song, images, prompt, lyrics, video, script or url
outputs:
  max_length: full song
  resolution: 2K
  aspects: ["16:9", "1:1", "9:16"]
powered_by: unknown                     # the models behind it, or unknown
models: [seedance-2-5]                  # model ids from taxonomy/models.yml, when known
pricing:
  model: freemium                       # free, freemium, paid or open-weights
  free_tier: three videos a month
  from: $10 a month
  pricing_url: https://your-tool.example/pricing
  checked: 2026-10-13                   # the day you read the pricing page
access:
  web: true
  api: https://your-tool.example/docs/api
  mcp: https://your-tool.example/mcp
  cli: your-tool-cli
platforms: [web, ios]                   # web, ios, android, mac, windows or linux
launched: 2026-09
makers:
  - name: Maker Name
    x: makerhandle
links:
  docs: https://your-tool.example/docs
media:
  logo: https://your-tool.example/logo.png
  demo_video: https://x.com/makerhandle/status/1234567890123456789
why_sota: Cuts generated scenes to a full song with consistent characters.   # 200 characters at most
affiliation: I work on this tool.       # required if you work on or profit from it
```

## Repos

**Minimal repo entry (only the required fields)**, as `entries/repos/your-org--your-repo.yml`:

```yaml
# yaml-language-server: $schema=../../schema/repo.json
type: repo
repo: your-org/your-repo
name: Your Repo
what: skill
summary: Agent skill that turns a song and lyrics into a beat-synced lyric video.
```

**Full repo entry**, as `entries/repos/your-org--your-repo.yml`:

```yaml
# yaml-language-server: $schema=../../schema/repo.json
type: repo
repo: your-org/your-repo                # owner/name; the file is named owner--name.yml
name: Your Repo
what: skill                             # framework, skill, template, engine, toolkit or mcp
summary: Agent skill that turns a song and lyrics into a beat-synced lyric video.   # 140 characters at most
renders_with: [remotion]                # ids from taxonomy/frameworks.yml
works_with_models: [claude-opus-5-5]    # models shown working with it
uses_tools: [ffmpeg, yt-dlp]            # tools it drives: ids from entries/tools/
kind: [lyric-video]                     # ids from taxonomy/kinds.yml
demo_video: https://x.com/yourhandle/status/1234567890123456789   # a video made with it
maintainer_x: yourhandle
notify_maintainer: false
license: MIT
```

## Taxonomy

Kinds, tags, models, frameworks and tool categories are closed lists in `taxonomy/`, so a typo can't create a new one. To add an id, add it to the right file in the same pull request as the entry that uses it:

```yaml
- id: your-model-2
  name: Your Model 2
  org: Your Lab
  kind: video
```

Each `tool-categories.yml` id names the aimv.gg Generators tab its tools rank on: `apps`, `music`, `models` or `tools`.

The first line of every entry points your editor at the JSON Schema in `schema/`. With the YAML extension in VS Code, you get completion and errors as you type.

## How review works

1. **The check.** The aimv-bot GitHub App checks every pull request that changes a YAML file. It reads the files as data (nothing in a pull request is ever run) and checks them against the schema, the ids in `taxonomy/` and the entries already listed. The result is a check named **Entry check** on the pull request: each problem is marked on the line to fix, and the check runs again on every push. A tool or model id that doesn't exist yet is a note for the maintainer, not a failure.
2. **The review.** Nothing merges automatically. A maintainer looks at every entry and merges it, or closes it with a one-line reason.
3. **After the merge.** The entry shows on [aimv.gg](https://aimv.gg) within a minute.

Never edit `README.md`: it is generated from the entries, so changes to it are overwritten.

## Editing an entry

Anyone can fix a tool's pricing, links or description, or a repo's summary. Open its file on GitHub and click the pencil (**Edit this file**), or use **Edit on GitHub** on its aimv.gg page. GitHub forks the repo for you and opens a pull request, which gets the same check.

If you make the tool or maintain the repo, say so in the pull request: `affiliation` on a tool, `maintainer_x` on a repo.

## Removal

Want an entry changed or removed? Open an issue with the link. If it is your work, or you appear in it, it comes down within a day, no questions asked.

# gpt-image

English | [日本語](README.ja.md)

Create, edit, and finish images with GPT Image in [ChatGPT desktop (Codex mode)](#use-in-chatgpt-desktop-codex-mode) or Claude.

The Claude skill uses GPT Image 2.5 (`gpt-image-2.5-sunburst`) by default. Use `--model` to pick the faster `gpt-image-2.5-flare` or another model. GPT Image 2.6 is not the default for now, because it can add a haze to images even with `complexity` set to `low`. To use it, pass `--model gpt-image-2.6-sunburst`.

- Makes drafts at `medium` quality by default
- Generates from your own images, such as a character sheet or a pose reference (`edit`, up to 16 images)
- Ask for a "release" version, and it redraws a `medium` image at `xhigh` quality while keeping the composition
- Runs on the Python standard library only (nothing extra to install)

Want a character in a specific pose? Use it together with [Pose Doll](https://github.com/Sinme52/pose-doll), which uses this skill's `edit`.

## Contents

```
.agents/skills/gpt-image/
└── SKILL.md              # instructions for Codex
gpt-image/
├── SKILL.md              # instructions for Claude
├── scripts/gpt_image.py  # generate / edit / release
└── .env.example
```

## Use in ChatGPT desktop (Codex mode)

The [Codex skill](.agents/skills/gpt-image/SKILL.md) uses built-in image generation within your Codex usage allowance. Sign in with a ChatGPT account that has access to Codex image generation. No API key is required. [Image generation in Codex](https://learn.chatgpt.com/docs/image-generation)

1. Clone this repository.

   ```bash
   git clone https://github.com/Sinme52/gpt-image.git
   ```

2. Sign in with your ChatGPT account in the desktop app. Open the cloned `gpt-image` folder in Codex mode and start a new chat in that folder. Codex discovers the skill under `.agents/skills/`.
3. Select `gpt-image` from the skill picker or try this prompt.

   ```text
   $gpt-image Make one draft illustration of a café on a rainy night.
   ```

Attach an image for a reference-based generation or edit, and explain how to use it. To finish a draft, select or attach the image and ask Codex to polish it while preserving the composition and text. Draft and finish are workflow stages. The Claude skill's `medium` and `xhigh` API settings are unavailable in Codex's built-in tool.

## Install in Claude

Clone this repository and enter the project folder.

```bash
git clone https://github.com/Sinme52/gpt-image.git
cd gpt-image
```

### claude.ai (also loaded automatically in Claude Code cloud sessions)

1. Download [`gpt-image.zip`](https://github.com/Sinme52/gpt-image/raw/main/gpt-image.zip) from this repository, or build it yourself from the `gpt-image` folder:

   ```bash
   zip -r gpt-image.zip gpt-image -x '*/.env' '*/__pycache__/*' '*.DS_Store'
   ```

2. Upload the zip in claude.ai under Settings > Capabilities > Skills.

### Claude Code (local)

```bash
cp -r gpt-image ~/.claude/skills/
```

## Claude API key

The skill looks for the key in this order:

1. The environment variable `OPENAI_IMAGE_API_KEY`
2. A `.env` file in the skill folder
3. A `.env` file in the directory you ran the script from

See `.env.example` for the format. `.env` is excluded by `.gitignore`.

### Claude Code cloud environments

In the cloud environment settings:

- **Environment variables**: `OPENAI_IMAGE_API_KEY=sk-...`
- **Network access**: choose Custom and add `api.openai.com` to Allowed domains (it is not in the default Trusted list)

## Use in Claude

Just ask Claude.

- "Make an illustration of a café on a rainy night" → a draft at `medium`
- "Make this a release version" → finished at `xhigh`

You can also run the script directly.

```bash
# Draft (medium)
python3 gpt-image/scripts/gpt_image.py generate --prompt "..." --size 1536x1024

# Generate from reference images (medium). Refer to the input images in the prompt as IMAGE 1, IMAGE 2, ...
python3 gpt-image/scripts/gpt_image.py edit --image character.png --image pose.png \
  --prompt "Draw the character from IMAGE 1 in the pose of IMAGE 2 ..." --n 2 --release-prompt "a knight walking to the left"

# Release (xhigh). The prompt and size come from the draft's sidecar JSON (for an edit result, the --release-prompt text)
python3 gpt-image/scripts/gpt_image.py release --image gpt-image-outputs/draft-xxxx.png
```

Main options: `--model gpt-image-2.5-flare` (faster), `--complexity low|medium|high` (how much planning the model does before drawing; GPT Image 2.6 only), `--background transparent`, `--n 2`, `release --mode regenerate` (redraw from the prompt without the source image), `release --quality max`.

`complexity` applies only to GPT Image 2.6. With 2.6 it defaults to `low` for `generate`, `edit` and `release`, and changes only when you pass `--complexity`. It is never sent to the default 2.5 (the API returns a 400 error).

If the draft's sidecar records a model, `release` finishes with that model (pass `--model` to use another). A draft made with 2.6 is finished with 2.6.

## Tests

The tests run the CLI against a local server that imitates the API, and check what it sends and saves (no network, no charges).

```bash
python3 -m unittest discover -s tests
```

`gpt-image.zip` must match the `gpt-image/` folder. After changing anything in `gpt-image/`, rebuild and check the zip, then commit it:

```bash
python3 tools/check_zip.py --build
```

GitHub Actions (`.github/workflows/ci.yml`) runs the tests and `python3 tools/check_zip.py` on every push to `main` and every pull request. The zip check fails when the zip is outdated, is missing a file, or contains a `.env` or a key-like string.

## Moving from the old Claude skill

The skill was renamed from `gpt-image-2-5`. After you install the new `gpt-image`, delete the old `gpt-image-2-5` (if both are installed, which one runs is not defined).

## Claude API costs

- API usage is billed to your OpenAI account. `xhigh` takes much more time and costs much more than `medium`.
- We recommend creating a key just for this skill, limiting it to image generation, and setting a budget limit.

## License

[MIT License](LICENSE)

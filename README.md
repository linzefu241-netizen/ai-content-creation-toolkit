# AI Creative Prompt Builder

A lightweight, bilingual prompt-building web app for independent creators. It assembles structured prompts from editable templates for text-to-image and image-to-video workflows.

## Features

- English interface with English and Simplified Chinese output
- Text-to-image and image-to-video modes
- Subject, visual style, environment, lighting, color, framing, camera angle, lens and aspect ratio controls
- Video-specific subject actions, camera movement, pacing and suggested duration
- Model-oriented writing templates for Grok Imagine, ComfyUI/FLUX/Qwen Image, Wan and general workflows
- Three ready-to-edit presets, optional negative prompts, live preview and clipboard copying
- Responsive design; no API keys, backend, build tools or dependencies

## Run locally

Open `index.html` in a modern browser. For local development, optionally run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Use

1. Choose Text to Image or Image to Video.
2. Select the target workflow and enter your subject. For a fully bilingual result, enter both English and Chinese text; the app does not translate arbitrary input.
3. Choose visual and camera settings. Video mode also provides motion controls.
4. Optionally add custom direction and a negative prompt.
5. Click **Generate prompts** (the preview also updates as inputs change).
6. Copy an individual prompt or all visible prompts, then paste into your chosen generation tool.

If browser clipboard permissions are restricted, select and copy the output manually. Aspect ratio and duration are suggestions; set the actual values in your image or video workflow. Some generators do not support negative prompts.

## Deploy with GitHub Pages

1. Upload `index.html` and this `README.md` to the root of your repository's `main` branch.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/(root)`. Save.
4. When deployment completes, open the published URL displayed in Pages settings.

No build step is required.

## Implementation

All HTML, CSS and JavaScript are contained in `index.html`. A bilingual option dictionary and small rule-based assembly function generate the text. User input is inserted as text, not HTML. No user content is transmitted to a server by the application.

## Project status and roadmap

Version 1 is a working static prototype. It does not call Grok, generate images or videos, translate arbitrary text or include any official model integration. Model names indicate intended writing styles only.

Potential future work includes editable custom templates, local preset storage and optional API integration, subject to the relevant service requirements.

This is an independent project and is not affiliated with or endorsed by xAI or other referenced model providers.

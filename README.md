# Cinematic Stylized 3D Story Video

A Claude Agent Skill for planning and producing cinematic, vertical 3D animated story videos with Blender (`bpy`) and FFmpeg.

It focuses on stylized, blocky/R6-inspired characters with detailed materials, layered outfits, expressive faces, cinematic environments, camera movement, VFX, sound design, subtitles, and a practical production pipeline.

> **Important:** This skill is a set of instructions, not a video-rendering application. Actual rendering depends on the tools, software, hardware, assets, and permissions available in the environment where it is used.

## What it helps with

- Planning short-form 3D stories across comedy, horror, fantasy, sci-fi, mystery, and other genres.
- Creating shot plans, character specifications, environments, lighting moods, and camera choreography.
- Structuring Blender Python (`bpy`) scene-generation scripts.
- Planning voiceover, sound effects, music, and optional subtitles.
- Checking render settings and exported video files with FFmpeg and `ffprobe`.
- Adapting quality settings to the available computer instead of assuming high-end hardware.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── ASSET_CREDITS.md
└── cinematic-stylized-3d-story-video/
    └── SKILL.md
```

## Install / use

### Claude.ai

1. Download this repository as a ZIP.
2. Extract it.
3. Keep the `cinematic-stylized-3d-story-video` folder intact. It must contain `SKILL.md`.
4. Import the skill folder or its ZIP using the Skills interface available in your Claude account.
5. Enable the skill and ask Claude to create a stylized 3D animated story video.

The exact import steps and availability may vary by Claude plan and product version. Check Anthropic's current Skills documentation if the interface differs.

### Claude Code

Place the skill folder in the appropriate skills directory for your project or user setup, then start a new Claude Code session or reload the session if needed. Consult the current Claude Code documentation for the supported skills directory and discovery behavior.

## Requirements

The skill's production workflow may use:

- Blender with a compatible Python API (`bpy`)
- FFmpeg and `ffprobe`
- Python modules required by optional helper scripts
- Fonts, textures, models, sound effects, and music with appropriate usage rights

The skill includes a preflight stage because versions and available features differ. It should check the actual environment before attempting a render.

## Output targets

The default target is vertical 9:16 video, commonly 1080×1920 at 30 fps. These are targets, not guarantees: final settings should be adapted to the available hardware, project needs, and platform requirements.

## Safety, privacy, and asset licensing

- Do not commit API keys, access tokens, passwords, private URLs, or personal information.
- Use environment variables or a local `.env` file for secrets. Never commit the real `.env`.
- Use original, user-provided, or properly licensed assets.
- Record third-party asset sources and license details in `ASSET_CREDITS.md`.
- Review scripts and commands before running untrusted code.

## Limitations

- This repository does not include Blender, FFmpeg, models, textures, music, or a hosted rendering service.
- It does not guarantee viral performance, a specific render quality, or compatibility with every device.
- Some advanced effects and settings may need to be simplified on low-powered hardware.

## Contributing

Issues and pull requests are welcome. Useful contributions include:

- Fixes for Blender-version compatibility.
- Tested workflow improvements.
- Clearer examples and reusable helper scripts.
- Corrections to technical guidance.

Please include the Blender and FFmpeg versions used when reporting technical problems.

## License

The project instructions are distributed under the MIT License. Third-party assets, fonts, models, and audio are not covered unless their individual licenses explicitly say so.

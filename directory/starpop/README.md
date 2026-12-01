# Starpop

Starpop makes ads with your agent. Import a brand and its products from a website, search proven ads for ideas, then generate on-brand images, videos, voiceovers, and music, replicate a reference video's format, and edit the results into finished ads. Starpop's skills, loaded in their latest version as the agent needs them, carry its production rules and ad formats, such as podcast ads, explainers, and animated characters. For marketers, founders, and agencies who make paid-social and short-form video ads. Requires a Starpop account; it works with the brands, products, and media saved in that account's organizations.

## What it connects to

- **Starpop's MCP server** at https://starpop.ai/api/mcp. You sign in to Starpop in your browser, and the agent works only in the Starpop organizations you allow for it. Your requests, and the media you choose to use, go to Starpop to generate and edit ads. Generations use your organization's Starpop credits.
- **Starpop's file host**, files.starpop.org, where finished images, videos, and audio are downloaded from.

The plugin itself contacts no other service.

## Local files

The plugin runs no scripts. In coding agents with file access, Starpop asks the agent to save each finished file under `./starpop/<project>/` in your working directory.

## Skills

Starpop's skills aren't installed with the plugin. They are updated without a new plugin release, so the agent lists them with `list_skills` and reads the current version with `get_skill` when it needs one.

## Support

- Help and contact: https://starpop.ai/docs/integrations/mcp#setup-help or support@starpop.ai
- Privacy policy: https://starpop.ai/privacy
- Terms of service: https://starpop.ai/terms

See LICENSE for the terms of use.

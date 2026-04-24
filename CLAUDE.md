# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Hugo static site using the [Blowfish theme](https://blowfish.page/) (installed as a git submodule). The site appears to be for a GameDev course at Cphbusiness.

## Common Commands

```bash
# Start development server with live reload
hugo server

# Start dev server including draft posts
hugo server -D

# Build the site for production (outputs to public/)
hugo

# Create new content (uses archetypes/default.md template)
hugo new posts/my-new-post.md

# Update theme submodule
git submodule update --remote themes/blowfish
```

## Architecture

### Configuration Structure
Configuration is split across multiple TOML files in `config/_default/`:
- `hugo.toml` - Core Hugo settings (theme, pagination, taxonomies)
- `params.toml` - Theme parameters (appearance, homepage layout, article settings)
- `languages.en.toml` - Language-specific settings and author info
- `menus.en.toml` - Navigation menu configuration
- `markup.toml` - Markdown rendering settings (goldmark, syntax highlighting)

The root `hugo.toml` contains minimal settings and can be deleted once `config/_default/hugo.toml` is properly configured.

### Content Organization
- `content/` - Markdown content files organized by section
- `archetypes/` - Templates for new content
- `static/` - Static assets (images, CSS, JS) copied directly to output
- `assets/` - Assets processed by Hugo Pipes
- `layouts/` - Custom template overrides (takes precedence over theme)
- `data/` - Data files (JSON, YAML, TOML) accessible in templates
- `i18n/` - Translation files

### Theme (Blowfish)
The Blowfish theme is at `themes/blowfish/` as a git submodule. To customize:
- Override templates by creating matching files in `layouts/`
- Override theme params in `config/_default/params.toml`
- Custom CSS can be added to `assets/css/custom.css`

Minimum Hugo version required: 0.141.0

## Key Theme Features
- Multiple homepage layouts: page, profile, hero, card, background, custom
- Dark/light mode with auto-switching
- Built-in search (Fuse.js)
- Taxonomies: tags, categories, authors, series
- Shortcodes: Gallery, Timeline, GitHub cards, Carousels, Mermaid diagrams, Chart.js
- Mathematical notation with KaTeX

## Theme Documentation
Full theme docs: https://blowfish.page/docs/

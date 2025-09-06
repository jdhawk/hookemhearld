# Hookem Herald 🤘

A Hugo-based parody sports website that transforms college football news into Texas Longhorn-centered content.

## Overview

The Hookem Herald automatically monitors RSS feeds from college football sources (like GigemGazette) and ESPN, then uses AI to create parody articles that spin the news in favor of the Texas Longhorns.

## Tech Stack

- **Hugo**: Static site generator
- **GitHub Pages**: Hosting and deployment
- **n8n**: Workflow automation
- **Claude/Anthropic**: AI content generation
- **GitHub Actions**: CI/CD pipeline

## Features

- ✅ Custom UT Austin-themed Hugo theme (Burnt Orange #BF5700)
- ✅ Responsive design optimized for mobile
- ✅ RSS and JSON feeds for automation
- ✅ SEO-optimized with meta tags and sitemaps
- ✅ Automated deployment via GitHub Actions
- ✅ Content templates for consistent formatting
- ✅ Parody disclaimer system

## Project Structure

```
HookemHerald/
├── content/
│   ├── posts/          # Article content
│   └── about/          # About page
├── themes/longhorn/    # Custom UT-themed Hugo theme
├── automation/         # n8n workflow documentation
├── static/            # Static assets
├── .github/workflows/ # GitHub Actions
└── hugo.toml          # Site configuration
```

## Local Development

1. Install Hugo: `brew install hugo`
2. Run development server: `hugo server -D`
3. View at: http://localhost:1313

## Content Creation

### Manual Creation
```bash
hugo new posts/article-name.md
```

### Automated Creation (via n8n)
- Monitor RSS feeds for new content
- Use Claude API to generate parody versions
- Create articles via GitHub API
- Auto-deploy via GitHub Actions

## Deployment

The site automatically deploys to GitHub Pages when changes are pushed to the `main` branch.

## Automation Setup

See `/automation/README.md` for detailed instructions on setting up n8n workflows for automated content creation.

## Contributing

This is a parody site - all content should maintain the satirical tone while being respectful and entertaining.

## Disclaimer

This is a parody publication. All articles are satirical reinterpretations of real college football news, presented through a pro-Longhorn perspective.

---

**Hook 'em Horns!** 🤘
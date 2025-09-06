# Automation Guide for Hookem Herald

This directory contains templates and documentation for automating content creation via n8n workflows.

## File Structure for Automation

### New Article Creation

To add new articles via automation, create markdown files in `/content/posts/` with the following naming convention:

```
YYYY-MM-DD-article-slug.md
```

### Required Front Matter

Each article must include this front matter structure:

```yaml
---
title: "Article Title Here"
date: 2025-01-01T10:00:00-06:00
draft: false
description: "Brief description for SEO and social media"
author: "Hookem Herald Staff"
categories: ["News"]  # ["News", "Rankings", "Recruiting", "Game Recap"]
tags: ["Texas", "Opponent Team"]  # Relevant tags
teams: ["Texas"]  # Teams mentioned in article
original_source: "Source Name"  # Original source that inspired the parody
original_url: "https://original-article-url.com"  # Optional
espn_game_id: "401234567"  # For game-related articles
game_date: "2025-01-01"  # For game-related articles
---
```

### API Integration Points

#### GitHub API for Content Creation

Use GitHub's REST API to create new files:

```
POST /repos/[username]/HookemHerald/contents/content/posts/[filename].md
```

Required headers:
- `Authorization: token [github_token]`
- `Content-Type: application/json`

Payload:
```json
{
  "message": "Add new article: [title]",
  "content": "[base64_encoded_markdown_content]",
  "branch": "main"
}
```

#### Automatic Deployment

The GitHub Actions workflow will automatically:
1. Build the Hugo site
2. Deploy to GitHub Pages
3. Update the RSS feed
4. Generate JSON feed for n8n consumption

### n8n Workflow Structure

#### 1. RSS Feed Monitor
- Monitor GigemGazette RSS feed for new articles
- Monitor ESPN RSS feeds for relevant college football news

#### 2. Content Analysis
- Use Claude/Anthropic API to analyze source content
- Generate parody angle focused on Texas Longhorns
- Extract relevant metadata (teams, categories, tags)

#### 3. Content Generation
- Use AI to generate full parody article
- Apply standard Hookem Herald tone and perspective
- Include proper front matter with all required fields

#### 4. Content Publishing
- Create markdown file via GitHub API
- Commit to main branch
- Automatic deployment via GitHub Actions

### Content Categories

Use these categories for proper site organization:

- **News**: General college football news with Texas angle
- **Rankings**: Polls, rankings, and analysis
- **Recruiting**: Player recruitment and transfers
- **Game Recap**: Post-game analysis and recaps
- **Conference**: Conference news and realignment
- **Coaching**: Coaching changes and analysis

### Team Tags

Always include relevant team tags. Common teams to monitor:

- Texas (always include for our articles)
- Texas A&M (primary rivalry)
- Oklahoma (Big 12 rivalry)
- Arkansas, LSU, Alabama (SEC opponents)
- Other Big 12 teams as relevant

### Automation Best Practices

1. **Rate Limiting**: Respect GitHub API limits (5000/hour)
2. **Error Handling**: Include retry logic for failed API calls
3. **Content Validation**: Verify front matter is properly formatted
4. **Duplicate Prevention**: Check existing articles to avoid duplicates
5. **Content Quality**: Ensure generated content maintains parody standards

### Testing

Use the sample article structure for testing automation workflows before deploying live content.
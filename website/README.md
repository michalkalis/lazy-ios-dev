# Lazy iOS Dev - Website

Curated iOS content for senior developers who don't have time to search.

## Overview

This website aggregates and curates high-quality iOS development content from 50+ trusted sources, filtering out noise and providing context for each article.

## Tech Stack

- **Framework:** Astro 4.x (static site generator)
- **Styling:** Tailwind CSS
- **Content:** JSON files (articles, sources, categories)
- **Hosting:** Can be deployed to Vercel, Netlify, or any static host

## Project Structure

```
website/
├── src/
│   ├── components/      # Reusable UI components
│   │   └── ArticleCard.astro
│   ├── layouts/         # Page layouts
│   │   └── BaseLayout.astro
│   └── pages/           # Routes (file-based routing)
│       ├── index.astro  # Homepage
│       ├── categories.astro
│       ├── sources.astro
│       └── about.astro
├── content/             # Content data (JSON)
│   ├── articles/        # Curated articles
│   ├── sources/         # Source metadata
│   └── categories/      # Category definitions
├── public/              # Static assets
├── astro.config.mjs     # Astro configuration
├── tailwind.config.mjs  # Tailwind configuration
└── package.json
```

## Development

### Prerequisites

- Node.js 18+
- npm or pnpm

### Installation

```bash
cd website
npm install
```

### Local Development

```bash
npm run dev
```

Visit http://localhost:4321

### Build for Production

```bash
npm run build
```

Output will be in `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

## Content Management

### Adding a New Article

1. Open `content/articles/articles.json`
2. Add a new article object with the following structure:

```json
{
  "id": "unique-article-id",
  "title": "Article Title",
  "source_id": "source-id",
  "url": "https://...",
  "author": "Author Name",
  "published_date": "2026-01-15",
  "discovered_date": "2026-01-16",
  "categories": ["category-id"],
  "summary": "Brief summary",
  "why_matters": "Why this article matters for senior iOS devs",
  "what_you_learn": [
    "Key point 1",
    "Key point 2"
  ],
  "read_if": "Specific use case or reader profile",
  "target_audience": "senior",
  "quality_score": 8,
  "tags": ["tag1", "tag2"],
  "is_featured": false
}
```

### Adding a New Source

1. Open `content/sources/sources.json`
2. Add a new source object:

```json
{
  "id": "source-id",
  "name": "Source Name",
  "type": "blog",
  "url": "https://...",
  "rss_feed": "https://.../feed",
  "author": "Author Name",
  "twitter": "@handle",
  "frequency": "weekly",
  "quality_score": 9,
  "focus": ["swift", "swiftui"],
  "description": "Brief description"
}
```

### Adding a New Category

1. Open `content/categories/categories.json`
2. Add a new category object:

```json
{
  "id": "category-id",
  "name": "Category Name",
  "slug": "category-slug",
  "description": "Category description",
  "icon": "🔥",
  "priority": 11,
  "keywords": ["keyword1", "keyword2"]
}
```

## Quality Criteria

Articles must meet these criteria to be included:

- ✓ Written by recognized iOS authorities
- ✓ Proven in production (2+ years) or clear evolution of stable patterns
- ✓ Practical focus (solves real problems)
- ✓ No marketing or vendor content
- ✓ Technical depth appropriate for senior developers
- ✓ Long-term value (relevant in 3-5 years)

## Deployment

### Vercel

```bash
npm install -g vercel
vercel
```

### Netlify

```bash
npm install -g netlify-cli
netlify deploy --prod
```

### Manual Static Host

Build the site and upload the `dist/` directory to any static host.

## Roadmap

- [x] Phase 1: Static website with curated articles
- [ ] Phase 2: Weekly email newsletter
- [ ] Phase 3: Search functionality
- [ ] Phase 4: RSS feed
- [ ] Phase 5: iOS app for offline reading

## Contributing

This is a curated platform. If you have suggestions for high-quality articles or sources:

1. Ensure the source meets quality criteria
2. Open an issue with the article/source details
3. Include why it's valuable for senior iOS developers

## License

Content curation and presentation: MIT
Linked articles: Copyright their respective authors

# Lazy iOS Dev

Curated iOS development content for senior developers who don't have time to search.

## Mission

Save 5-10 hours/week of iOS research by providing high-signal, curated content from 50+ trusted sources. No hype. No fluff. Just proven, production-tested knowledge.

## What This Is

A knowledge platform (website + future newsletter + future iOS app) that:
- Monitors 50+ iOS newsletters, blogs, conferences, and official sources
- Filters content based on strict quality criteria
- Provides context for each article (why it matters, what you'll learn, when to read it)
- Organizes content by topic category
- Targets senior iOS developers who value proven solutions over experimental patterns

## Repository Structure

```
lazy-ios-dev/
├── website/              # Astro static site (production-ready)
│   ├── src/              # UI components and pages
│   ├── content/          # Curated articles, sources, categories (JSON)
│   └── README.md         # Website-specific documentation
├── scripts/              # Future: automation tools for content discovery
└── README.md             # This file
```

## Quick Start

### Website Development

```bash
cd website
npm install
npm run dev
```

Visit http://localhost:4321

### Build for Production

```bash
cd website
npm run build
```

## Content Philosophy

1. **No hype** - Avoid experimental or short-lived patterns
2. **Practical over novel** - Explain why something matters
3. **Elementary but not basic** - Assume Swift/UIKit/SwiftUI knowledge
4. **Longevity** - Prioritize concepts valid in 3-5 years

## Target Audience

- Senior and staff iOS developers
- Developers maintaining legacy or long-lived apps
- Teams supporting older iOS versions
- Anyone who wants to stay current without daily research

## Current Status

- ✅ Website (Astro + Tailwind CSS)
- ✅ 16 curated articles across 10 categories
- ✅ 20 trusted sources documented
- ✅ Category system with AI coding, architecture, SwiftUI, testing, performance, etc.
- 🚧 Weekly newsletter (planned)
- 📱 iOS app (future)

## Content Categories

1. 🤖 **AI-Powered Coding** - Claude Code, Cursor, Copilot workflows
2. 🏗️ **Architecture & Patterns** - MVVM, Clean Architecture, Coordinators
3. 🎨 **SwiftUI vs UIKit** - Production reality in 2026
4. ⚡ **Swift Concurrency** - async/await, actors, migration strategies
5. 🧪 **Testing** - Swift Testing vs XCTest
6. 🚀 **Performance & Optimization** - Instruments, profiling
7. 💾 **Data & Persistence** - Core Data, SwiftData
8. 🛠️ **Tools & Workflow** - Xcode, SPM, CI/CD
9. 🎤 **WWDC & Conferences** - Session highlights
10. 🌟 **Older but Gold** - Timeless techniques

## Sources Tracked

### Newsletters
- iOS Dev Weekly (46K subscribers)
- SwiftLee Weekly (27K+ subscribers)
- Fatbobman's Swift Weekly
- iOS Goodies
- Indie iOS Focus Weekly
- Point-Free

### Blogs
- SwiftLee, Hacking with Swift, NSHipster
- Swift by Sundell, Ole Begemann, objc.io
- Sarunw, Vadim Bulavin, Michael Tsai

### Video
- Sean Allen, Stewart Lynch (YouTube)

### Official
- Apple Developer, WWDC, Swift.org

[See full source list](./website/content/sources/sources.json)

## Quality Criteria

Articles must meet these standards:

- ✓ Written by recognized iOS authorities
- ✓ Proven in production (2+ years) OR clear evolution of stable patterns
- ✓ Practical focus solving real problems
- ✓ No marketing or vendor content
- ✓ Technical depth for senior developers
- ✓ Long-term value (relevant in 3-5 years)

## Roadmap

### Phase 1: Website ✅
- Static site with curated articles
- Category browsing
- Source directory
- Mobile-responsive design

### Phase 2: Newsletter 🚧
- Weekly email digest
- 3-5 must-read articles
- Themed deep dives
- Conference highlights

### Phase 3: Automation
- RSS feed monitoring
- Automated discovery (human curation)
- Duplicate detection
- Broken link checking

### Phase 4: iOS App 📱
- Offline reading
- Bookmarks and favorites
- Push notifications for new content

## Contributing

This is a curated platform with strict quality standards. To suggest content:

1. Ensure it meets quality criteria above
2. Open an issue with article/source details
3. Explain why it's valuable for senior iOS developers

No pull requests for content additions yet - manual curation ensures quality.

## Tech Stack

- **Website:** Astro, Tailwind CSS, TypeScript
- **Content:** JSON files (git-versioned)
- **Hosting:** Static (Vercel/Netlify-ready)
- **Future:** Python scripts for RSS parsing, web scraping

## License

Content curation and presentation: MIT
Linked articles: Copyright their respective authors
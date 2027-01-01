# Mosiur Rahman Portfolio Site

Personal portfolio, blog, and research showcase for **Md. Mosiur Rahman**.
Live at [mosiuropu.github.io](https://mosiuropu.github.io).

Built with Next.js 14 (static export), React 18, and Tailwind CSS. It deploys to GitHub Pages automatically.

## Local development

```bash
npm ci        # install exact dependency versions
npm run dev   # http://localhost:3000
npm run build # static export (out/)
```

Requires Node.js 18+.

## Deploy

Push to `main`. The GitHub Actions workflow `.github/workflows/deploy.yml` builds the site and publishes `out/` to GitHub Pages. No manual step is needed.

```bash
git add .
git commit -m "Add new blog post"
git push origin main
```

## Update content

| Section | Where to edit |
|---------|---------------|
| Hero, about, research, contact | `src/app/page.js` |
| Research statement | `src/app/research/page.js` |
| Portfolio projects | `src/app/portfolio/page.js` |
| Publications | `src/app/publications/page.js` |
| Blog posts | Add `.md` files to `content/blog/` |
| Navbar links | `src/components/Navbar.js` |
| Footer | `src/components/Footer.js` |
| Colours and fonts | `src/app/globals.css` |

### New blog post

Create `content/blog/your-post-title.md`:

```markdown
---
title: "Your Post Title Here"
date: "2025-01-15"
excerpt: "One sentence summary of your post."
tags: "Molecular Breeding, Personal"
readTime: "5 min read"
---

Your content starts here. Write in normal Markdown.
```

### New project

Open `src/app/portfolio/page.js` and add an entry to the `projects` array:

```javascript
{
  slug: 'your-project-slug',
  category: 'Molecular Breeding', // or Floriculture, Genomics, Fruit Physiology
  title: 'Your Project Title',
  description: 'One paragraph description of the project.',
  tags: ['Tag1', 'Tag2', 'Tag3'],
  year: '2025',
  status: 'Published', // or 'Publication Ready', 'In Progress'
  icon: '🌱',
},
```

### New publication

Open `src/app/publications/page.js` and add an entry to the `publications` array:

```javascript
{
  year: '2025',
  title: 'Full title of paper',
  authors: 'Rahman MM, et al.',
  journal: 'Journal Name',
  status: 'Published', // or 'Under Review', 'Manuscript in preparation'
  doi: '10.1234/your-doi',
  type: 'Journal Article',
},
```

### Contact email

Open `src/app/page.js` and replace `mosiuropu@gmail.com` with your email.

### Design colours

In `src/app/globals.css`:

- Light mode accent: `--accent: #1a6b3c;`
- Dark mode accent: `--accent: #30d068;`

## Project structure

```
mosiuropu.github.io/
├── content/
│   └── blog/              # Blog posts (.md)
├── src/
│   ├── app/
│   │   ├── page.js        # Home page
│   │   ├── blog/          # Blog list and post pages
│   │   ├── portfolio/     # Portfolio grid
│   │   ├── publications/  # Publications list
│   │   ├── research/      # Research statement
│   │   └── globals.css    # Theme, colours, fonts
│   ├── components/        # Navbar, Footer, ThemeScript
│   └── lib/markdown.js    # Markdown reader
├── .github/workflows/deploy.yml
├── next.config.js         # output: 'export'
└── package.json
```

## License

MIT License — see [LICENSE](LICENSE). Personal content is all rights reserved.

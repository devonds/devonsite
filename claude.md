# Devon's Personal Website

## Project Overview
A professional portfolio website for a data science leader with 10+ years experience spanning academic research (PhD, field research in Mexico, applied research at UN Food and Agriculture Organization) and startup data science . The site positions research methodology and startup execution as complementary strengths.

**Design Philosophy**: Simple, timeless, and distinctive. Not slick like a new AI startup - more like a well-designed book or Edward Tufte's approach to information design. Playful in the details, serious about substance. **Embraces color** - vibrant but purposeful, not corporate or restrained.

## Target Audience
- Hiring managers for Staff Data Scientist and Data Science Manager roles
- Startup founders seeking advisory/consulting work
- Professional network (data science community)

## Key Messages
"I bridge rigorous research methodology with fast-moving startup execution"
"I build exeptional data teams"

## Domain
**devonsampson.net** - configure CNAME for GitHub Pages deployment

## Tech Stack
- **Framework**: Pelican (Python static site generator)
- **Templating**: Jinja2
- **Styling**: Custom CSS (no framework - hand-coded for uniqueness)
- **Package Management**: uv (fast, modern Python package manager)
- **Deployment**: GitHub Pages
- **Content**: Markdown with YAML frontmatter

## Design Principles

### Visual Aesthetic
- **Typography-first**: Excellent readability, thoughtful font pairings
- **Generous white space**: Let content breathe
- **Bold, purposeful color**: Not afraid of vibrant color - use it to create energy and delight
- **Subtle data viz elements**: Hand-coded SVGs or matplotlib-generated graphics
- **Color philosophy**: Simple structure + bold color choices = distinctive without chaos

### Playfulness Through Details
- Custom CSS animations (subtle, not gratuitous)
- Unique project card layouts that break grid conventions thoughtfully
- Hand-drawn or data-generated visual elements
- Personal voice in writing (first person, personality)
- Unexpected color choices that create delight
- Interactive elements using vanilla JavaScript (no frameworks)

### Technical Standards
- Semantic HTML5
- Mobile-responsive (mobile-first approach)
- Accessible (WCAG AA compliance - including color contrast)
- Fast loading (<2s, probably <1s with static HTML)

## Site Structure

### Homepage (`index.html`)
- Hero section: Name + positioning statement (large, bold)
- Brief narrative connecting research → startup journey (2-3 paragraphs, personal voice)
- Featured projects (3-4 cards, mixed research + startup)
- Simple CTA to portfolio and contact

### Portfolio (`/portfolio/`)
1. Single page with all projects (filterable via vanilla JS)

**Project categories:**
- **Applied Research & Experimentation**: UN consulting, causal inference, GitHub analysis for VC
- **Analytics Infrastructure**: FastAF, dbt implementations, team building
- **Product & Growth**: VSCO, MileIQ, SaaS metrics
- **Healthcare AI Innovation**: MagicMenu advisory work

**Each project page includes:**
- Title and brief summary
- Problem/research question
- Approach/methodology
- Tools used (not just a list - explain why)
- Impact/outcome (quantified where possible)
- Optional: embedded visualization, code snippet, or artifact

### About (`/about/`)
- Extended bio with narrative arc (PhD research → goat farming → data science)
- What distinguishes my approach
- Current focus (job search + MagicMenu advisory)
- Downloadable resume (PDF)
- Skills organized thematically:
  - Statistical foundations & research design
  - ML/AI systems & experimentation
  - Data infrastructure & team building
  - Stakeholder translation & leadership

### Contact (`/contact/`)
- Email, LinkedIn, GitHub
- Clear CTAs for:
  - Full-time roles (Staff DS, DS Manager)
  - Advisory work
  - Consulting (Polyculture Research)
- Maybe: Simple contact form (Formspree or similar)
- Location: Petaluma, CA (open to remote)

### Optional: Writing/Notes (`/writing/`)
- Blog-style posts (future)
- Case studies showing thinking process
- "What field research taught me about A/B testing"
- "Building data science teams at pre-seed startups"

## Content Priorities
1. Show research and startup work as equally rigorous, not separate tracks
2. Emphasize leadership/team building (managed 5, built functions from scratch)
3. Demonstrate breadth across domains and methods
4. Quantify impact: FastAF (7th employee → $20M), VSCO (team of 5), UN work
5. Personal voice - not corporate speak
6. Narrative over bullet points where possible

## Project Structure
```
devon-website/
├── content/
│   ├── pages/
│   │   ├── about.md
│   │   ├── contact.md
│   │   └── portfolio.md
│   └── articles/          # Future blog posts
├── themes/
│   └── custom/
│       ├── static/
│       │   ├── css/
│       │   │   └── main.css
│       │   └── js/
│       │       └── main.js  # Vanilla JS only
│       └── templates/
│           ├── base.html
│           ├── index.html
│           ├── page.html
│           ├── article.html
│           └── includes/
│               ├── header.html
│               ├── footer.html
│               └── project-card.html
├── output/                # Generated site (gitignored)
├── pelicanconf.py        # Development config (Claude Code will generate)
├── publishconf.py        # Production config (Claude Code will generate)
├── pyproject.toml        # uv project configuration
├── uv.lock               # uv lockfile
├── claude.md             # This file
└── README.md
```

## Design Ideas & Playfulness

### Typography
- **Headers**: Something distinctive but readable (maybe a geometric sans like Work Sans or a humanist serif)
- **Body**: Classic, readable serif for prose (like Georgia or Crimson Text)
- **Code/data**: Monospace for technical elements
- **Scale**: Use a modular scale (1.2 or 1.25 ratio) for hierarchical rhythm

### Color Palette Ideas
**Approach**: Simple structure with bold, vibrant color choices. Not afraid of saturation.

**Potential directions (Claude Code can help refine):**
- **Option 1 - Vibrant & Warm**: 
  - Primary: Deep purple or rich blue
  - Accents: Coral, bright yellow, teal
  - Background: Crisp white or very light warm gray
  
- **Option 2 - Playful & Energetic**:
  - Primary: Navy or charcoal (grounding)
  - Accents: Hot pink, bright orange, electric blue
  - Background: Off-white
  
- **Option 3 - Nature-Inspired but Saturated**:
  - Primary: Forest green or deep teal
  - Accents: Sunflower yellow, burnt orange, sky blue
  - Background: Cream

**Key principle**: Use color boldly but intentionally. Each color should have a purpose (research vs. startup, call-to-action, emphasis, etc.)

### Unique Elements
- **Home page hero**: Large type with vibrant accent color, maybe animated cursor or subtle parallax
- **Project cards**: Not all the same size - vary based on content importance. Each category could have its own color theme
- **Data visualizations**: Generate colorful SVGs with matplotlib showing career timeline, tech stack evolution, or project impact metrics
- **About page**: Timeline visualization of career arc (hand-coded SVG with color coding)
- **Hover states**: Delightful color transitions
- **Section dividers**: Creative use of color blocks or geometric shapes

### Custom Components to Build
- **Project card template**: Reusable Jinja2 macro with variations and color theming
- **Skill tag system**: Colorful visual tags for tools/methods that link to related projects
- **Timeline component**: For career/project chronology with color-coded eras
- **Quote/callout blocks**: For highlighting key insights in project write-ups
- **Image galleries**: For showing work artifacts (dashboards, papers, etc.)

## Python-Generated Assets

Consider using Python to generate:
- **Career timeline SVG**: Using matplotlib with custom color palette
- **Skills network graph**: Showing relationships between tools/domains (colorful nodes)
- **Impact metrics visualizations**: Bar charts, growth curves for projects
- **Custom icons**: Generate SVG icons programmatically with color

## Development Workflow

### Setup with uv
```bash
# Initialize uv project
uv init

# Add Pelican as dependency
uv add "pelican[markdown]"

# If needed, add other dependencies
uv add matplotlib  # for generating visualizations
uv add ghp-import  # for GitHub Pages deployment

# Run commands in uv environment
uv run pelican-quickstart

# Start development server
uv run pelican --autoreload --listen
```

### Writing Content
- Write projects in Markdown with YAML frontmatter
- Include metadata: title, date, category, tools, impact
- Use consistent frontmatter structure for easy templating

### Building & Deploying
```bash
# Build for production
uv run pelican content -s publishconf.py

# Deploy to GitHub Pages
uv run ghp-import -n -p -f output
```

### Daily Development
```bash
# Start dev server with auto-reload
uv run pelican --autoreload --listen

# Add new dependencies
uv add package-name

# Update all dependencies
uv sync
```

## Content to Prepare

### Immediate Needs
1. **Bio sections**:
   - One-line positioning statement
   - 2-3 paragraph narrative for homepage
   - Extended bio for About page

2. **6-8 Project write-ups** with:
   - Title & one-line summary
   - Problem/question (2-3 sentences)
   - Approach (paragraph)
   - Tools & methods
   - Impact/outcome (quantified)
   - Optional: visualizations, code snippets

3. **Assets**:
   - Professional headshot (optional)
   - Resume PDF
   - Any existing project screenshots/dashboards

### Project Examples to Start With
1. **FastAF growth analytics** (7th employee → $20M)
2. **VSCO team leadership** (managing 5 data scientists)
3. **UN consulting work** (research project)
4. **MagicMenu advisory** (healthcare AI, current)
5. **GitHub repository analysis** (VC consulting)
6. **dbt implementation** (infrastructure work)

## Success Metrics
- Site loads in <1 second
- Works perfectly on mobile
- Projects clearly show research + startup breadth
- Visitors understand unique value proposition
- Easy for me to add new projects (just write Markdown)
- Design feels distinctive, not templated
- Reflects my personality and approach
- Color brings energy and delight without overwhelming

## Questions/Decisions Needed
- Exact color palette (need to test combinations)
- How much playfulness? (Some but not silly)
- Blog section from day one or add later? (Later is fine)
- Photo on homepage or just text?

## Getting Started with Claude Code

### Phase 1: Foundation
1. Initialize uv project
2. Set up Pelican project structure
3. Create basic custom theme skeleton
4. Configure for GitHub Pages deployment (devonsampson.net)
5. Build homepage with placeholder content

### Phase 2: Core Pages
1. Create About page template and content
2. Build Portfolio section with project card template
3. Add Contact page
4. Implement basic responsive CSS

### Phase 3: Design & Color
1. Finalize color palette through iteration
2. Refine typography and spacing
3. Add subtle animations/interactions
4. Test color accessibility (contrast ratios)

### Phase 4: Polish & Content
1. Create custom visualizations
2. Write all project descriptions
3. Generate any Python-based visualizations
4. Create resume PDF
5. Test across devices
6. Final copy editing

## Inspirational References
- Edward Tufte's website (information design)
- Gwern.net (deep content, unique presentation)
- Academic personal sites with personality (not sterile)
- Data viz portfolios with custom styling and bold color
- Typography-focused portfolios
- Modern portfolios that use color purposefully (not corporate palettes)

## Technical Notes
- uv handles virtual environments automatically - no need for manual venv creation
- uv.lock ensures reproducible builds
- Pelican generates static HTML - can preview locally without server
- Jinja2 supports template inheritance (base template + child templates)
- Can use includes for repeated components (header, footer, project cards)
- CSS Grid and Flexbox for layouts (no framework needed)
- Vanilla JavaScript for any interactivity (filtering, animations)
- GitHub Pages supports custom domains via CNAME file in output directory
- CNAME file should contain: devonsampson.net

---

## Why This Approach Works for You

1. **Python comfort**: You'll move fast without learning new tooling (uv is Python-native)
2. **Modern tooling**: uv is fast and handles dependencies elegantly
3. **Full control**: Every pixel is yours to customize
4. **Simplicity signals competence**: "I chose the right tool for the job"
5. **Room for personality**: Not constrained by framework conventions - including bold color choices
6. **Timeless architecture**: Will work and look good for years
7. **Portfolio artifact**: The site itself demonstrates your technical judgment
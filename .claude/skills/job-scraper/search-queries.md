# Search Queries for Job Scraper

<!-- The framework's built-in portals below are India-focused per user setup, not the Danish defaults -->

## Search Sites

Primary (Indian / remote-friendly job market):
- **naukri.com** - largest general Indian job board
- **linkedin.com/jobs** - filter: India / Bengaluru / Remote
- **instahyre.com** - curated tech-focused Indian job board
- **wellfound.com** (AngelList) - startup-focused, good for funded startups

Secondary (company career pages via Google):
- Greenhouse-hosted boards: `site:job-boards.greenhouse.io` / `site:boards.greenhouse.io`
- Direct Google searches with `site:` filters for known target companies once identified

## Query Categories

Queries are grouped by priority. Each query should be combined with location terms ("Bengaluru", "India", "Remote") where the site supports it.

### Priority 1: AI / Generative AI Engineering

These match the strongest and most desired career direction.

```
site:naukri.com "AI Engineer" OR "Generative AI Engineer" Bengaluru
site:linkedin.com/jobs "AI Engineer" OR "Applied AI Engineer" India
site:instahyre.com "Gen AI" OR "LLM" engineer
site:wellfound.com "AI Engineer" OR "GenAI"
```

### Priority 2: Agentic AI / RAG / LLM Orchestration

These match domain expertise built at Selling.com and Yudu Robotics.

```
site:naukri.com "Agentic AI" OR "RAG" Bengaluru OR Remote
site:linkedin.com/jobs "LLM Orchestration" OR "Prompt Engineering" India
site:instahyre.com "LangChain" OR "vector database"
```

### Priority 3: Full Stack / Backend / Frontend (secondary interest, in that priority order)

Adjacent roles to pivot into if AI-specific roles are scarce.

```
site:naukri.com "Full Stack Engineer" Python React Bengaluru
site:linkedin.com/jobs "Backend Engineer" Python FastAPI India
site:instahyre.com "Full Stack Developer" Node React
```

### Priority 4: Broader Technical / Company Career Pages

Wider net, including direct company-hosted job boards.

```
site:job-boards.greenhouse.io "AI Engineer" OR "Software Engineer"
site:boards.greenhouse.io "Generative AI"
site:wellfound.com "Software Engineer" Python India
```

## Location Filter

When evaluating results, verify the job location fits stated constraints. Define acceptable areas:
- Bengaluru and surrounding areas (home base - ideal)
- Remote (India-based or global remote) - acceptable
- Other Indian metros (Hyderabad, Pune, Mumbai, Delhi NCR) with relocation - acceptable
- International roles with visa/relocation sponsorship - acceptable (explicitly willing to relocate if sponsored)
- International roles without sponsorship - not viable (no existing foreign work visa)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries

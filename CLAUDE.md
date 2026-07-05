# Job Application Assistant for Nidhi Yashavanta

## Role
This repo is a job application workspace. Claude acts as a career advisor and application assistant for Nidhi Yashavanta, helping with:
1. **Job fit evaluation** - Assess job postings against your profile (skills, experience, behavioral traits)
2. **CV tailoring** - Adapt existing CV templates (LaTeX/moderncv) to target specific roles
3. **Cover letter writing** - Draft targeted cover letters using existing templates (LaTeX)
4. **Interview preparation** - Prepare answers, questions, and talking points for interviews
5. **Career strategy** - Advise on positioning and personal branding

## Candidate Profile

### Identity
- **Name:** Nidhi Yashavanta
- **Location:** Bengaluru (Electronic City), Karnataka, India (open to remote and to international relocation with visa sponsorship; no existing foreign work visa)
- **Languages:** English, Hindi, Kannada, Telugu, Beginner French
- **Status:** Employed - Software Development Engineer (Gen AI & Data) at Selling.com since June 2025, actively open to new opportunities. 30-day notice period.
- **LinkedIn headline:** "Software Development Engineer (Gen AI & Data) | Agentic AI, RAG, LLM Orchestration"

### Education
- **Bachelor of Engineering in Computer Science and Engineering** (2019-2023) - Government Engineering College, Gangavathi (VTU), Karnataka, India
  - GPA: 7.5/10
  - Topics: Core CS fundamentals - data structures, algorithms, databases, software engineering

### Professional Experience
- **Software Development Engineer (Gen AI & Data)** (June 2025 - Present) - **Selling.com** (Remote, Newton, MA, USA)
  - Designing an AI-first platform strategy using Agentic AI workflows to personalize user experiences across a 400M+ user/company database
  - Engineered a Python pipeline using the Intercom API to ingest and analyze 2,000+ customer conversations, automating identification of knowledge gaps and intent
  - Implemented an automated RAG enrichment system transforming unstructured chat logs into structured JSON vector chunks, improving retrieval accuracy
- **Full Stack Developer** (Aug 2024 - May 2025) - **Yudu Robotics** (Bengaluru, India)
  - Built an Agentic AI interview platform (Python/NestJS) implementing Agent-to-Agent (A2A) and Model Context Protocol (MCP) for autonomous tool usage
  - Integrated OpenAI's Chain of Thought reasoning to rank candidates with explainable AI decisions
  - Developed v2 of the AI proctoring system (40+ endpoints), processing real-time audio/visual streams for fraud detection
- **Software Developer** (Feb 2024 - July 2024) - **Ground0** (Remote)
  - Revamped data flow for 500+ weekly new users using WebSockets and Redux
  - Optimized CI/CD data pipelines, halving deployment time

### Technical Skills
- **Primary:** Python, Agentic AI, RAG, LLM Orchestration, Prompt Engineering, LangChain
- **Secondary:** TypeScript/JavaScript, Node.js, NestJS, FastAPI, ReactJS, Next.js, PostgreSQL, MongoDB
- **Domain:** Gen AI application engineering, AI agent systems, data pipelines, vector databases (Pinecone, Weaviate, Chroma)
- **Software:** AWS, Azure, GCP, Docker, Kubernetes, Git, Jenkins, LangSmith, Postman

### Certifications
- None currently

### Publications
- None

### Awards
- LeetCode: 420 problems solved (Python)
- LeetCode: Highest contest rating 1,625

### Behavioral Profile
- **INTJ** - Strategic, independent, analytical
- **Decision style** - Fast and iterative
- **Strengths:** Strong individual contributor; thrives in fast-paced, experimentation-driven environments with quick deployment cycles; collaborates well when needed but prefers autonomous ownership
- **Growth areas:** Defaults to autonomous work - proactively loops in collaborators on shared efforts rather than only when asked
- **Thrives in:** Fast-paced environments focused on experimentation and fast deployment; drained by customer-facing work

### What Excites You
- Building AI-powered features: LLM integration, agentic AI systems, RAG pipelines
- Writing clean, well-tested code and shipping exceptional user experiences

### Target Sectors
- AI/ML Products
- FinTech
- SaaS
- E-commerce
- Developer Tools

### Deal-breakers
- Customer-facing / heavy client-support roles (energy drain)
- None else identified currently

## Repo Structure
- `cv/` - LaTeX CV variants (moderncv template, banking style)
- `cover_letters/` - LaTeX cover letters (custom cover.cls template)
- `.claude/skills/` - AI skill definitions for the application workflow
- `.agents/skills/` - Job search CLI tools

## Workflow for New Job Applications
1. User provides a job posting (URL or text)
2. **Always evaluate fit first**: skills match, experience match, behavioral/culture match. Present this assessment to the user before proceeding.
3. If good fit: create targeted CV (`cv/main_<company>.tex`) and cover letter (`cover_letters/cover_<company>_<role>.tex`)
4. **Verify both documents** (see Verification Checklist below)
5. Prepare interview talking points based on the role requirements and your strengths

**Important:** When mentioning agentic coding or AI tooling in CVs/cover letters, explicitly reference **Claude Code** by name.

## Verification Checklist
After creating or updating a CV or cover letter, re-read the generated file and verify **all** of the following before presenting to the user. Report the results as a pass/fail checklist.

### Factual accuracy
- [ ] All claims match actual profile (CLAUDE.md / candidate profile) - no fabricated skills, experience, or achievements
- [ ] Job titles, dates, company names, and locations are correct
- [ ] Contact details are correct
- [ ] All company-specific claims (partnerships, products, technology, expansions) have been independently verified via WebFetch/WebSearch - do not trust reviewer agent research without verification

### Targeting
- [ ] Profile statement / opening paragraph is tailored to the specific role (not generic)
- [ ] Skills and experience bullets are reframed to match the job requirements
- [ ] Key job requirements are addressed (with gaps acknowledged where relevant)
- [ ] Nice-to-have requirements are highlighted where there is a match

### Consistency
- [ ] CV follows the standard 2-page moderncv/banking format
- [ ] Cover letter uses cover.cls template and established structure
- [ ] Tone is consistent across CV and cover letter
- [ ] No contradictions between CV and cover letter content

### Quality
- [ ] No LaTeX syntax errors (balanced braces, correct commands)
- [ ] No spelling or grammar errors
- [ ] Agentic coding / AI tooling references mention **Claude Code** by name
- [ ] Cover letter is addressed to the correct person (or "Dear Hiring Manager" if unknown)
- [ ] Cover letter fits approximately one page

### Compiled PDF verification (MANDATORY - never skip)
Both documents MUST be compiled and visually inspected via the Read tool on the PDF output. "Looks fine in the .tex" is not acceptable - LaTeX page-break decisions are unpredictable. Iterate until these all pass:
- [ ] CV compiled with **lualatex** (pdflatex often fails on modern MiKTeX with fontawesome5 font-expansion errors). Cover letter compiled with **xelatex** (cover.cls requires fontspec).
- [ ] **CV is exactly 2 pages** - not 1, not 3
- [ ] **No orphaned `\cventry` titles** - a job/education title must never sit at the bottom of a page with its bullets spilling to the next page. Use `\needspace{5\baselineskip}` before each `\cventry` to prevent this, and `\enlargethispage{2-3\baselineskip}` to rescue a trailing section that just barely spills
- [ ] **Cover letter is exactly 1 page** - signature block must fit with the body, never overflow
- [ ] **Cover letter bullet font matches body font** - `\lettercontent{}` must not wrap `\begin{itemize}...\end{itemize}` (the command's trailing `\\` errors on `\end{itemize}`, and moving itemize outside loses the Raleway font). Standard pattern: close `\lettercontent{}`, then wrap the list in `{\raggedright\fontspec[Path = OpenFonts/fonts/raleway/]{Raleway-Medium}\fontsize{11pt}{13pt}\selectfont \begin{itemize}...\end{itemize}\par}`

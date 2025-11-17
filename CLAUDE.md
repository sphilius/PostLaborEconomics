# CLAUDE.md - AI Assistant Guide for Post-Labor Economics Repository

**Last Updated:** November 17, 2025
**Repository:** PostLaborEconomics
**Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Repository Structure](#repository-structure)
3. [File Organization](#file-organization)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Working with Research Papers](#working-with-research-papers)
7. [Working with Charts](#working-with-charts)
8. [Git Workflow](#git-workflow)
9. [Community Guidelines](#community-guidelines)
10. [Common Tasks](#common-tasks)
11. [Research Navigation](#research-navigation)
12. [Best Practices](#best-practices)

---

## Repository Overview

### Purpose
This repository is a **research collection** focused on post-labor economics—the study of economic, social, and technological implications of automation-driven transitions away from labor-based economies. It serves as:

- Source material for multiple books on post-labor economics
- Public knowledge base for researchers, policymakers, and educators
- Discussion platform for dialectical exploration of PLE frameworks
- Educational resource on automation's economic impacts

### Key Characteristics

- **Content Type:** Research repository (not a software project)
- **Primary Format:** PDF research papers + TXT conversions + data visualizations
- **License:** CC0 1.0 Universal (public domain)
- **Maintenance Model:** Single-author, zero pull requests accepted
- **Research Method:** Machine-assisted, human-directed via Deep Research tools
- **Scale:** 43 papers (~500,000 words), 37 visualizations, 72 MB total

### Critical Policies

⚠️ **ZERO PULL REQUEST TOLERANCE** ⚠️
- Do NOT create, suggest, or encourage pull requests
- Repository owner has zero-tolerance policy for PRs
- Violators will be banned
- All changes must come from repository owner only

✅ **Encouraged Interactions:**
- Opening Issues for errors or missing content
- Starting Discussions for PLE framework topics
- Forking for personal use
- Using in NotebookLM or other analysis tools

---

## Repository Structure

### Directory Layout

```
PostLaborEconomics/
│
├── Research/                          # Core research content
│   ├── [43 PDF papers]               # Original research papers
│   ├── [43 TXT papers]               # Text-extracted versions
│   └── convert_pdfs_to_txt.py        # Conversion utility
│
├── Charts/                            # Data visualizations
│   └── [37 PNG/JPG images]           # Economic charts and graphs
│
├── README.md                          # Repository overview
├── LICENSE                            # CC0 1.0 license
├── PLE banner.jpg                    # Project banner
├── UPDATES.md                         # Repository status report
└── CLAUDE.md                          # This file (AI assistant guide)
```

### Directory Purposes

| Directory | Purpose | File Count | Primary Format |
|-----------|---------|------------|----------------|
| `/Research` | Research papers and conversion tools | 87 | PDF, TXT, PY |
| `/Charts` | Data visualizations and graphics | 37 | PNG, JPG |
| `/` (root) | Documentation and meta files | 5 | MD, JPG |

---

## File Organization

### Research Papers (`/Research`)

**Naming Convention:** Descriptive titles with topic focus

**File Pairs:** Each research topic has TWO files:
- `Topic Name.pdf` - Original formatted research paper
- `Topic Name.txt` - PyPDF2 text extraction

**Example Pairs:**
```
AI and Humanoid Robotics: An Era of Exponential Acceleration.pdf
AI and Humanoid Robotics: An Era of Exponential Acceleration.txt
```

**Important Notes:**
- TXT files may contain extraction artifacts (formatting remnants)
- TXT files preserve raw extraction for maximum information retention
- Some formatting may be lost in TXT conversion
- Both formats contain same core content

### Charts (`/Charts`)

**Naming Convention:** Topic-focused descriptive names

**Categories:**
- Economic trend charts (wages, labor share, wealth distribution)
- Employment metrics (participation rates, manufacturing jobs)
- Automation forecasts (job displacement, humanoid robots)
- AI/technology trends (cost curves, adoption rates)
- Policy visualizations (sovereign wealth funds, urban space)

**Format:** PNG and JPG images optimized for readability

### Utility Scripts

**`convert_pdfs_to_txt.py`**
- **Purpose:** Batch convert PDFs to TXT format
- **Dependencies:** PyPDF2
- **Usage:** Run in Research/ directory to convert all PDFs
- **Behavior:** Creates .txt file for each .pdf file
- **Error Handling:** Continues on failures, reports errors

---

## Development Workflows

### Primary Workflow (Research Repository)

This is **NOT a traditional software project**. There is no build process, test suite, or deployment pipeline.

**Standard Workflow:**
1. Research papers are generated via Deep Research tools
2. Papers saved as PDFs in `/Research`
3. PDFs converted to TXT via conversion script
4. Charts created and saved to `/Charts`
5. Changes committed to git with descriptive messages
6. Repository synchronized with remote

### No Traditional Development Tasks

❌ **Not Applicable:**
- No code to compile or build
- No tests to run
- No dependencies to install (except PyPDF2 for conversion)
- No deployment process
- No continuous integration
- No code review process (single author)

✅ **Applicable Tasks:**
- Adding new research papers
- Creating visualizations
- Updating documentation
- Organizing existing content
- Creating indexes or catalogs
- Improving discoverability

---

## Key Conventions

### File Naming

**Research Papers:**
- Descriptive titles matching content
- Title case with proper punctuation
- Colons used for subtitles
- Spaces in filenames (not underscores)

**Charts:**
- Lowercase with spaces or underscores
- Descriptive of data content
- No special encoding of metadata

### Commit Messages

**Style:** Concise, action-oriented

**Examples from history:**
```
adding more research
updating research
preparing for public launch
adding charts and more research
adding txt versions
```

**Pattern:**
- Present tense verbs
- Lowercase
- Brief descriptions
- No conventional commit prefixes (feat:, fix:, etc.)

### Documentation Style

- Markdown for all documentation
- Clear headers and structure
- Tables for organized data
- Bullet lists for readability
- Emoji for visual categorization (✅ ❌ ⚠️ 🎯)

---

## Working with Research Papers

### Research Paper Themes

Papers are organized conceptually into **8 major themes:**

#### 1. Core Post-Labor Economy Theory
Papers exploring foundational models, frameworks, and mechanisms for post-labor economies.

**Key Papers:**
- Modeling a Five-Tier Income Hierarchy in a Post-Labor Economy (2060)
- Universal Basic Income in a Post-Labor Economy: Necessary but Not Sufficient
- Distributed & Decentralized Dividend Mechanisms for a Post-Labor Economy
- How to Avoid Elite Capture in a Post-Labor World

#### 2. Automation & Technology Impact
Papers analyzing technological change, automation acceleration, and labor displacement.

**Key Papers:**
- AI and Humanoid Robotics: An Era of Exponential Acceleration
- Better, Faster, Cheaper, Safer: The March of Labor-Saving Technology
- Zero-Labor Enterprises: Automation and the "Optimal" Workforce of Zero
- Technology, Automation, and the Erosion of Labor Demand in Developed Economies

#### 3. Labor Market Analysis
Papers examining historical and contemporary labor market dynamics.

**Key Papers:**
- Long-Term Decline in U.S. Labor Demand (1950–Present)
- The Structural Decline of Labor's Share in the Age of Automation
- Labor's Pendulum: Scarcity, Glut, and Power Through World History
- Measuring the Great Decoupling: How Institutions Are Tracking Collapsing Wages

#### 4. Economic & Social Systems
Papers exploring alternative economic models and ownership structures.

**Key Papers:**
- Participatory Ownership Models in a Post-Labor Economy
- Dividends for the Age of Automation: How Economies Are Preparing
- Capital Endowment Programs: Direct Asset Grants to Individuals
- From Labor Power to Digital Commons: Evolution of Collective Economic Leverage

#### 5. Historical & Policy Context
Papers providing historical context and policy analysis.

**Key Papers:**
- Implementing Grand Economic Change: A 150-Year Narrative
- Evolution of Social Contracts: From Ancient Kingdoms to Modern Nation-States
- Government Responses to Unemployment and Economic Crises: 1920s–Present
- Industrial Transformation and National Missions: From the Great Depression to the AI Era

#### 6. Emerging Technologies & Governance
Papers examining new technologies and governance models.

**Key Papers:**
- Blockchain and the State: Functions, Opportunities, and Constraints
- Decentralized and Productive: DAOs Building Real-World Value by 2025
- Toward a New Digital Social Contract: Global Survey of Key Technologies

#### 7. Philosophy & Well-Being
Papers exploring human well-being, purpose, and philosophical foundations.

**Key Papers:**
- The First Principles of Human Well-Being
- The Great Disconnect: Economic Growth and the Despair Beneath the Numbers
- The Human Advantage in an Automated Age
- Strange Attractors for a Solarpunk Future

#### 8. Housing & Community Models
Papers focused on residential and community structures.

**Key Papers:**
- Resident-Owned Housing: A New Path to Affordable Communities in a Post-Labor Economy

### Reading Research Papers

**For PDF Reading:**
- Use standard PDF viewers
- Papers are formatted for readability
- Include citations and references
- May include embedded charts/graphs

**For TXT Analysis:**
- Text extracted via PyPDF2
- Preserves content but loses formatting
- May include page breaks, headers, footers
- Optimized for AI/ML text processing
- Useful for keyword search and analysis

**For AI Analysis:**
- Repository owner recommends NotebookLM
- Can import PDFs for conversational analysis
- TXT files enable bulk text processing
- ~500,000 words total across all papers

---

## Working with Charts

### Chart Categories

**Economic Trends (8 charts):**
- Economic output vs. wages
- Labor share of income
- Real wage value of minimum wage
- Top 1% wealth share
- Income distribution graphs
- PLE pyramid of income

**Employment Metrics (6 charts):**
- Civilian employment (seasonally adjusted)
- Civilian labor force participation
- Prime-age male labor force participation
- Manufacturing employment
- Union density
- Youth unemployment across industrial revolutions

**Automation Forecasts (6 charts):**
- Estimated annual jobs displaced (base + acceleration scenarios)
- Cumulative job displacement
- Projected demand for human labor
- Humanoid robot ramp-up projections
- Household automation targets

**AI & Technology (6 charts):**
- Cost vs. utility per token
- Adoption S-curve of Computer Use Agents
- AI deflation 2025-2045
- Decline of AI acceleration (jerk)
- Total utility of AI projected

**Infrastructure & Policy (4 charts):**
- Sovereign wealth fund size requirements
- Urban office space decline forecast
- Credential inflation over centuries

**Generated Images (9 charts):**
- ChatGPT-generated conceptual images (May-June 2025)

**Reference Images (2 charts):**
- External reference charts (GsQyLKGaMAIqSat.jpg, Korinek-chart1.jpg)

### Using Charts

**Linking Charts to Research:**
- Charts support research paper arguments
- Cross-reference charts with related papers
- Many charts referenced in multiple papers
- No formal linking system (manual correlation needed)

**Chart Formats:**
- PNG: High-quality, lossless compression
- JPG: Photographic/complex images

**Data Sources:**
- Charts based on various economic datasets
- Sources typically cited in related research papers
- Some charts are projections/models
- Reference charts from external sources credited

---

## Git Workflow

### Branch Strategy

**Primary Branch:** `main` (or `master`)
- Contains stable, published research
- Public-facing content
- Protected from force pushes

**Claude Branches:** `claude/[task-description]-[session-id]`
- Used for AI assistant work
- Example: `claude/document-repo-status-01LawVCCqUrxQLK6sNd3ivKR`
- Should be pushed to remote when work complete
- Should create PR to main when ready (owner will merge)

**Important:** Repository owner does NOT accept PRs from external contributors, but Claude branches are internal workflow.

### Commit Conventions

**Style:**
- Lowercase, present tense
- Brief and descriptive
- Action-oriented verbs
- No issue references (none exist)

**Good Examples:**
```bash
git commit -m "adding more research"
git commit -m "updating readme"
git commit -m "preparing for public launch"
git commit -m "adding charts and more research"
git commit -m "adding txt versions"
```

**Avoid:**
- Conventional commit prefixes (feat:, fix:, docs:)
- Issue/PR references (#123)
- Multi-paragraph commit messages
- Technical jargon

### Push Strategy

**Standard Push:**
```bash
git push -u origin <branch-name>
```

**Network Retry Logic:**
- Retry up to 4 times on network failures
- Exponential backoff: 2s, 4s, 8s, 16s
- HTTP 403 errors indicate branch naming issues (must be claude/* pattern)

---

## Community Guidelines

### Encouraged Engagement

✅ **Issues** - Use for:
- Reporting factual errors in research
- Identifying missing research areas
- Suggesting additional topics
- Pointing out broken links or files

✅ **Discussions** - Use for:
- Dialectical exploration of PLE concepts
- Theoretical debates
- Research methodology questions
- Future research directions
- Cross-paper synthesis discussions

✅ **Forking** - Encouraged for:
- Personal analysis and annotation
- Building on research for own projects
- Creating derivative works (CC0 license permits)
- Educational use in courses

### Prohibited Actions

❌ **Pull Requests** - Never create PRs
- Zero tolerance policy
- Instant ban for submitters
- Repository is single-author by design
- Owner has full editorial control

❌ **Unauthorized Changes**
- Do not commit to main without authorization
- Do not modify existing research papers
- Do not delete or rename files without permission

### Citation and Usage

**License:** CC0 1.0 Universal (Public Domain)
- No permission needed for any use
- No attribution legally required
- Attribution appreciated but not mandatory
- Can be used commercially, academically, personally

**Recommended Citation:**
```
[Author], "Post-Labor Economics Research Collection"
GitHub Repository: https://github.com/[owner]/PostLaborEconomics
Accessed: [Date]
```

---

## Common Tasks

### Task 1: Adding a New Research Paper

**If you are the repository owner or authorized:**

```bash
# 1. Add PDF to Research directory
cp "New Paper.pdf" Research/

# 2. Convert to TXT
cd Research/
python convert_pdfs_to_txt.py

# 3. Verify conversion
ls -la "New Paper.txt"

# 4. Commit changes
git add Research/"New Paper.pdf" Research/"New Paper.txt"
git commit -m "adding new research paper"
git push -u origin main
```

**If you are an AI assistant:**
- Do NOT add papers without explicit owner instruction
- If requested, follow above process
- Always verify owner authorization first

### Task 2: Adding a Chart

```bash
# 1. Add chart to Charts directory
cp chart_name.png Charts/

# 2. Commit
git add Charts/chart_name.png
git commit -m "adding chart for [topic]"
git push -u origin main
```

### Task 3: Updating Documentation

```bash
# 1. Edit documentation file
nano README.md  # or UPDATES.md, CLAUDE.md, etc.

# 2. Commit
git add README.md
git commit -m "updating readme"
git push -u origin main
```

### Task 4: Creating a Research Index

**Purpose:** Help users discover and navigate research

**Approach:**
1. Create `RESEARCH_INDEX.md` in root directory
2. List all 43 papers with brief abstracts
3. Organize by theme
4. Add keyword tags
5. Include reading time estimates
6. Suggest reading paths

**Template:**
```markdown
# Research Paper Index

## Core Post-Labor Economy Theory

### 1. Modeling a Five-Tier Income Hierarchy in a Post-Labor Economy (2060)
**Keywords:** income hierarchy, economic models, 2060 projections
**Reading Time:** ~25 minutes

This paper explores a five-tier income structure for post-labor economies,
examining how automation dividends, UBI, and other mechanisms could stratify
society in 2060 and beyond.

**Related Papers:** UBI in Post-Labor Economy, Elite Capture, Dividend Mechanisms
```

### Task 5: Analyzing Research Content

**For thematic analysis:**
1. Read TXT versions for full-text search
2. Use grep/search tools to find keywords
3. Cross-reference related papers
4. Synthesize findings across papers

**For NotebookLM import (recommended by owner):**
1. Select relevant PDFs
2. Import to NotebookLM
3. Query conversationally
4. Generate summaries or insights

### Task 6: Creating Metadata Files

**Purpose:** Enhance discoverability without modifying original research

**Suggested Files:**
- `research_metadata.json` - Structured data about papers
- `chart_metadata.json` - Structured data about visualizations
- `keywords.json` - Keyword index
- `cross_references.json` - Paper relationships

**Example metadata structure:**
```json
{
  "papers": [
    {
      "title": "AI and Humanoid Robotics: An Era of Exponential Acceleration",
      "filename": "AI and Humanoid Robotics: An Era of Exponential Acceleration",
      "theme": "Automation & Technology Impact",
      "keywords": ["AI", "robotics", "automation", "exponential growth"],
      "word_count": 12500,
      "reading_time_minutes": 30,
      "related_papers": [
        "Zero-Labor Enterprises",
        "Technology, Automation, and the Erosion of Labor Demand"
      ],
      "related_charts": [
        "humanoid robot ramp up.png",
        "estimated annual jobs displaced forecast.png"
      ]
    }
  ]
}
```

---

## Research Navigation

### Recommended Reading Paths

#### Path 1: Foundation (For Newcomers)
**Goal:** Understand core concepts

1. "The First Principles of Human Well-Being" - Philosophy foundation
2. "Better, Faster, Cheaper, Safer: The March of Labor-Saving Technology" - Tech context
3. "Long-Term Decline in U.S. Labor Demand (1950–Present)" - Empirical evidence
4. "Universal Basic Income in a Post-Labor Economy: Necessary but Not Sufficient" - Policy intro
5. "Modeling a Five-Tier Income Hierarchy in a Post-Labor Economy (2060)" - Future models

#### Path 2: Historical Context (For Historians/Academics)
**Goal:** Understand historical precedents

1. "Evolution of Social Contracts: From Ancient Kingdoms to Modern Nation-States"
2. "Labor's Pendulum: Scarcity, Glut, and Power Through World History"
3. "Labor Power in Chinese History: From Imperial Abundance to Modern Transitions"
4. "Implementing Grand Economic Change: A 150-Year Narrative"
5. "Industrial Transformation and National Missions: From the Great Depression to the AI Era"

#### Path 3: Technology Focus (For Technologists)
**Goal:** Deep dive into automation and AI

1. "AI and Humanoid Robotics: An Era of Exponential Acceleration"
2. "From S-Curves to New Frontiers: The Pace of Tech Adoption"
3. "The "Labor Substitution Fallacy": Technology, Employment, and the Future of Work"
4. "Zero-Labor Enterprises: Automation and the "Optimal" Workforce of Zero"
5. "The Long-Term Impact of Automation on U.S. Employment"

#### Path 4: Policy Makers (For Government/Think Tanks)
**Goal:** Understand policy options and implementation

1. "Government Responses to Unemployment and Economic Crises: 1920s–Present"
2. "Dividends for the Age of Automation: How Economies Are Preparing"
3. "Capital Endowment Programs: Direct Asset Grants to Individuals"
4. "Participatory Ownership Models in a Post-Labor Economy"
5. "Blockchain and the State: Functions, Opportunities, and Constraints"

#### Path 5: Economic Models (For Economists)
**Goal:** Technical economic analysis

1. "The Structural Decline of Labor's Share in the Age of Automation"
2. "Measuring the Great Decoupling: How Institutions Are Tracking Collapsing Wages"
3. "Towards an Economic Agency Index: Income Composition in a Post-Neoliberal Era"
4. "Market-Based Solutions for Economic Inclusion in a Post-Work Future"
5. "Distributed & Decentralized Dividend Mechanisms for a Post-Labor Economy"

### Search Strategies

**By Keyword:**
```bash
# Search all TXT files for keyword
grep -r "universal basic income" Research/*.txt

# Search for multiple keywords
grep -r -E "automation|robotics|AI" Research/*.txt

# Case-insensitive search
grep -ri "labor share" Research/*.txt
```

**By Theme:**
- See "Research Paper Themes" section above
- Papers grouped conceptually
- Cross-reference related papers

**By Chart:**
- Review Charts/ directory
- Match chart topics to paper themes
- Look for chart references in papers

---

## Best Practices

### For AI Assistants Working with This Repository

#### 1. Respect Repository Policies
- ⚠️ Never suggest creating pull requests
- ⚠️ Never commit changes without explicit owner authorization
- ✅ Focus on analysis, organization, and documentation
- ✅ Suggest improvements via Issues (if appropriate)

#### 2. Understand Repository Type
- This is a RESEARCH repository, not a software project
- No code to build, test, or deploy
- Focus is on content organization and accessibility
- Value lies in research quality and comprehensiveness

#### 3. Working with Research Content
- Read TXT files for text analysis
- Reference PDF files as authoritative source
- Don't modify research content without authorization
- Can create supplementary documentation freely

#### 4. Documentation Tasks
- Creating indexes is valuable
- Metadata enhances discoverability
- Cross-references help navigation
- Summaries aid comprehension

#### 5. Git Hygiene
- Use descriptive commit messages matching repository style
- Work on claude/* branches
- Push changes when complete
- Follow retry logic for network issues

#### 6. Community Interaction
- Issues for errors/omissions
- Discussions for theoretical topics
- No PRs ever
- Respect single-author model

### For Repository Owner

#### 1. Adding New Research
- Follow established naming conventions
- Create both PDF and TXT versions
- Commit with descriptive messages
- Update any relevant indexes

#### 2. Adding Charts
- Use descriptive filenames
- Consider creating Charts/README.md
- Link charts to related papers
- Include data sources when possible

#### 3. Maintaining Documentation
- Keep README.md current
- Update UPDATES.md periodically
- Maintain CLAUDE.md as repository evolves
- Consider adding research index

#### 4. Community Management
- Respond to Issues constructively
- Engage in Discussions
- Enforce no-PR policy firmly
- Encourage proper use of repository

---

## Technical Reference

### Repository Statistics (Current)

```
Total Size: 72 MB
Total Files: 126 (excluding .git)
  - PDF: 43 files (~35 MB)
  - TXT: 43 files (~5 MB)
  - Images: 38 files (~30 MB)
  - Scripts: 1 file
  - Docs: 4 files

Research Content:
  - Papers: 43
  - Total Words: ~500,000
  - Themes: 8 major categories
  - Time Span: Ancient to 2060+

Visualizations:
  - Charts: 37
  - Categories: 6 major types
  - Format: PNG, JPG
```

### File Extensions

```
.pdf  - Research papers (original format)
.txt  - Research papers (text extraction)
.png  - Charts and visualizations (lossless)
.jpg  - Charts and photos (compressed)
.py   - Python utility scripts
.md   - Documentation (Markdown)
```

### Dependencies

**For PDF Conversion:**
```bash
pip install PyPDF2
```

**For Basic Use:**
- None (all content readable without dependencies)

### Useful Commands

**Count research words:**
```bash
wc -w Research/*.txt
```

**List all papers:**
```bash
ls -1 Research/*.pdf
```

**Find papers by keyword:**
```bash
grep -l "keyword" Research/*.txt
```

**Check repository size:**
```bash
du -sh .
```

**View recent changes:**
```bash
git log --oneline -10
```

---

## Troubleshooting

### Common Issues

**Issue:** TXT file has formatting artifacts
- **Cause:** PyPDF2 extraction preserves layout
- **Solution:** Normal behavior, use PDF for clean reading

**Issue:** Can't find specific research topic
- **Cause:** No index exists
- **Solution:** Create RESEARCH_INDEX.md or use grep search

**Issue:** Chart not linked to paper
- **Cause:** No formal linking system
- **Solution:** Manual cross-reference or create metadata file

**Issue:** Git push fails with 403
- **Cause:** Branch name doesn't match claude/* pattern
- **Solution:** Use correct branch naming convention

**Issue:** Conversion script fails
- **Cause:** Missing PyPDF2 dependency
- **Solution:** `pip install PyPDF2`

---

## Future Enhancements

### Potential Improvements

**High Value:**
- [ ] Research paper index with abstracts
- [ ] Chart documentation and categorization
- [ ] Cross-reference system between papers
- [ ] Keyword/tag system for discovery

**Medium Value:**
- [ ] Metadata JSON files
- [ ] Reading path recommendations
- [ ] FAQ document
- [ ] Citation guide

**Lower Value:**
- [ ] Automated quality checks
- [ ] BibTeX citations
- [ ] Interactive exploration tools
- [ ] API for research access

---

## Contact and Support

### Repository Information
- **License:** CC0 1.0 Universal (Public Domain)
- **Primary Use:** Research foundation for book writing
- **Community Model:** Open reading, closed authorship
- **Engagement:** Issues and Discussions welcome

### For AI Assistants
- Follow guidelines in this document
- Respect repository policies
- Focus on organization and documentation
- Seek authorization before committing changes

### For Users
- Read research freely (public domain)
- Open Issues for errors
- Start Discussions for theoretical topics
- Fork for personal use
- Do NOT submit PRs

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-17 | Initial CLAUDE.md creation with comprehensive repository documentation |

---

## Appendix: Complete Research Paper List

### All 43 Research Papers (Alphabetical)

1. AI and Humanoid Robotics: An Era of Exponential Acceleration
2. Automation's Impact on Developed Economies
3. Better, Faster, Cheaper, Safer: The March of Labor-Saving Technology
4. Blockchain and the New Civic Contract in a Post-Labor Economy
5. Blockchain and the State: Functions, Opportunities, and Constraints
6. Capital Endowment Programs: Direct Asset Grants to Individuals
7. Cultural Upheaval in the Age of Industry
8. Decentralized and Productive: DAOs Building Real-World Value by 2025
9. Distributed & Decentralized Dividend Mechanisms for a Post-Labor Economy
10. Dividends for the Age of Automation: How Economies Are Preparing for a Post-Labor Future
11. Economic Agency and Upheaval: A Historical Narrative
12. Evolution of Social Contracts: From Ancient Kingdoms to Modern Nation-States
13. Evolving Role of Labor Unions in a Post-Labor Future
14. From Labor Power to Digital Commons: Evolution of Collective Economic Leverage
15. From S-Curves to New Frontiers: The Pace of Tech Adoption
16. Global Survey of Urban Wealth Funds and Community Trusts
17. Government Responses to Unemployment and Economic Crises: 1920s–Present
18. How to Avoid Elite Capture in a Post-Labor World
19. Implementing Grand Economic Change: A 150-Year Narrative
20. Industrial Transformation and National Missions: From the Great Depression to the AI Era
21. Labor Power in Chinese History: From Imperial Abundance to Modern Transitions
22. Labor's Pendulum: Scarcity, Glut, and Power Through World History
23. Long-Term Decline in U.S. Labor Demand (1950–Present)
24. Market-Based Solutions for Economic Inclusion in a Post-Work Future
25. Measuring the Great Decoupling: How Institutions Are Tracking Collapsing Wages in the Age of Automation
26. Mobilizing for Technological Revolutions: Lessons from History
27. Modeling a Five-Tier Income Hierarchy in a Post-Labor Economy (2060)
28. Participatory Ownership Models in a Post-Labor Economy
29. Post-Labor Lifestyles Across Cultures and History
30. Resident-Owned Housing: A New Path to Affordable Communities in a Post-Labor Economy
31. Shared Wealth: Participatory Ownership Models in the 21st Century
32. Strange Attractors for a Solarpunk Future: Shifting Civilizational Path Dependency
33. Technology, Automation, and the Erosion of Labor Demand in Developed Economies
34. The "Labor Substitution Fallacy": Technology, Employment, and the Future of Work
35. The First Principles of Human Well-Being
36. The Great Disconnect: Economic Growth and the Despair Beneath the Numbers
37. The Human Advantage in an Automated Age
38. The Long-Term Impact of Automation on U.S. Employment
39. The Structural Decline of Labor's Share in the Age of Automation
40. Toward a New Digital Social Contract: Global Survey of Key Technologies
41. Towards an Economic Agency Index: Income Composition in a Post-Neoliberal Era
42. Universal Basic Income in a Post-Labor Economy: Necessary but Not Sufficient
43. Zero-Labor Enterprises: Automation and the "Optimal" Workforce of Zero

---

**End of CLAUDE.md**

*This document should be updated as the repository evolves. AI assistants should consult this file before performing any operations on the repository.*

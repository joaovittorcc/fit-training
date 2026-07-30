# Graph Report - C:\Users\Evojota\Documents\GitHub\demo clientes\fit training  (2026-07-29)

## Corpus Check
- Corpus is ~22,879 words - fits in a single context window. You may not need a graph.

## Summary
- 72 nodes · 134 edges · 6 communities
- Extraction: 77% EXTRACTED · 19% INFERRED · 4% AMBIGUOUS · INFERRED: 25 edges (avg confidence: 0.87)
- Token cost: 15,200 input · 6,400 output

## Community Hubs (Navigation)
- Entregaveis da Landing Page
- Identidade de Marca e Conversao
- Tipografia e Tokens de Layout
- Navegacao e Secoes Ausentes
- Secao Sobre e Cards
- Prova Social e Camadas Tonais

## God Nodes (most connected - your core abstractions)
1. `Fit Training Landing Page (HTML Export)` - 13 edges
2. `11 Required Sections` - 13 edges
3. `Fit Training Design System` - 10 edges
4. `Dangling Nav Anchors` - 9 edges
5. `Electric Cyan Primary` - 8 edges
6. `Deep Navy Surface (#12284D)` - 7 edges
7. `Tailwind Theme Config` - 7 edges
8. `Navbar Section` - 7 edges
9. `Sobre / A Estrutura Section` - 7 edges
10. `Fit Training Academia Project` - 7 edges

## Surprising Connections (you probably didn't know these)
- `PRD Palette Spec` --semantically_similar_to--> `Fit Training Design System`  [AMBIGUOUS] [semantically similar]
  RESUMO_PROJETO.md → DESIGN.md
- `Hero Barbell Visual` --implements--> `High-Contrast Kinetic Aesthetic`  [INFERRED]
  screen.png → DESIGN.md
- `Hero Barbell Visual` --implements--> `Absolute Black Base (#0A0A0A)`  [INFERRED]
  screen.png → DESIGN.md
- `Desktop Landing Page Screenshot` --conceptually_related_to--> `Dangling Nav Anchors`  [INFERRED]
  screen.png → code.html
- `PRD Palette Spec` --semantically_similar_to--> `Electric Cyan Primary`  [INFERRED] [semantically similar]
  RESUMO_PROJETO.md → DESIGN.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **11-Section Landing Page Structure** — resumo_projeto_navbar, resumo_projeto_hero, resumo_projeto_prova_social, resumo_projeto_sobre, resumo_projeto_modalidades, resumo_projeto_grade_horarios, resumo_projeto_planos, resumo_projeto_depoimentos, resumo_projeto_localizacao, resumo_projeto_cta_final, resumo_projeto_rodape [EXTRACTED 1.00]
- **High-Contrast Kinetic Visual Identity** — design_absolute_black, design_electric_cyan, design_bright_yellow, design_deep_navy, design_anton_headlines, design_zero_border_radius [EXTRACTED 1.00]
- **WhatsApp Conversion Flow** — resumo_projeto_whatsapp_conversion, code_whatsapp_cta_navbar, code_navbar, resumo_projeto_cta_final, code_footer [INFERRED 0.85]

## Communities (6 total, 0 thin omitted)

### Community 0 - "Entregaveis da Landing Page"
Cohesion: 0.16
Nodes (18): Tailwind and Google Fonts CDN Dependencies, Fade-In Entrance Animation, Footer Section, Hero Section, Hero Headline SUA META NOSSA MISSAO, Fit Training Landing Page (HTML Export), CTA Final (spec), Depoimentos (spec) (+10 more)

### Community 1 - "Identidade de Marca e Conversao"
Cohesion: 0.22
Nodes (15): Brand Color Tokens, Navbar WhatsApp CTA, Absolute Black Base (#0A0A0A), Bright Yellow Secondary, Button Component Spec, Chip and Badge Component Spec, Electric Cyan Primary, Fit Training Design System (+7 more)

### Community 2 - "Tipografia e Tokens de Layout"
Cohesion: 0.21
Nodes (12): Global 0px Border Radius Override, Tailwind Theme Config, Anton All-Caps Headlines, Caveat Emphasis Accent, Inter Body Text, Mobile Headline Reflow, Progress Bar Component Spec, 8px Spacing Scale (+4 more)

### Community 3 - "Navegacao e Secoes Ausentes"
Cohesion: 0.27
Nodes (12): Dangling Nav Anchors, Mobile Menu Button Without Handler, Nav Link Underline Effect, IntersectionObserver Nav Active State, Navbar Section, Smooth Scroll Anchor Handler, 11 Required Sections, Grade de Horarios (spec) (+4 more)

### Community 4 - "Secao Sobre e Cards"
Cohesion: 0.25
Nodes (9): Card Hover Yellow Border, Three Differentiators, Sobre / A Estrutura Section, Card Component Spec, Fixed 12-Column Grid, Intentional Density Layout Philosophy, Border-Change Interaction Depth, Sobre / A Academia (spec) (+1 more)

### Community 5 - "Prova Social e Camadas Tonais"
Cohesion: 0.47
Nodes (6): Social Proof Metrics Band, Deep Navy Surface (#12284D), Workout List Component Spec, Tonal Layers and Bold Borders Elevation, Prova Social (spec), Metrics Row Render

## Ambiguous Edges - Review These
- `Fit Training Design System` → `PRD Palette Spec`  [AMBIGUOUS]
  RESUMO_PROJETO.md · relation: semantically_similar_to
- `Caveat Emphasis Accent` → `Tailwind Theme Config`  [AMBIGUOUS]
  code.html · relation: implements
- `Fit Training Landing Page (HTML Export)` → `CTA Final (spec)`  [AMBIGUOUS]
  RESUMO_PROJETO.md · relation: conceptually_related_to
- `Fit Training Landing Page (HTML Export)` → `Depoimentos (spec)`  [AMBIGUOUS]
  RESUMO_PROJETO.md · relation: conceptually_related_to
- `Sobre / A Estrutura Section` → `Card Hover Yellow Border`  [AMBIGUOUS]
  code.html · relation: conceptually_related_to
- `Footer Section` → `Next Step: Real Pricing and Schedule`  [AMBIGUOUS]
  code.html · relation: conceptually_related_to

## Knowledge Gaps
- **4 isolated node(s):** `Chip and Badge Component Spec`, `Three Differentiators`, `Fade-In Entrance Animation`, `Mobile Menu Button Without Handler`
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `Fit Training Design System` and `PRD Palette Spec`?**
  _Edge tagged AMBIGUOUS (relation: semantically_similar_to) - confidence is low._
- **What is the exact relationship between `Caveat Emphasis Accent` and `Tailwind Theme Config`?**
  _Edge tagged AMBIGUOUS (relation: implements) - confidence is low._
- **What is the exact relationship between `Fit Training Landing Page (HTML Export)` and `CTA Final (spec)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Fit Training Landing Page (HTML Export)` and `Depoimentos (spec)`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Sobre / A Estrutura Section` and `Card Hover Yellow Border`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `Footer Section` and `Next Step: Real Pricing and Schedule`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `Fit Training Landing Page (HTML Export)` connect `Entregaveis da Landing Page` to `Identidade de Marca e Conversao`, `Tipografia e Tokens de Layout`, `Navegacao e Secoes Ausentes`, `Secao Sobre e Cards`, `Prova Social e Camadas Tonais`?**
  _High betweenness centrality (0.364) - this node is a cross-community bridge._
# Examples: Collection Features

Sample files for the **Collection Features** feature.

---

## `bug-css-overflow.md`

```markdown
---
title: Bug - CSS Overflow no Mobile
status: completed
priority: medium
tags:
  - bug
  - frontend
  - css
assignee: Ana
progress: 100
due: 2026-02-05
created: 2026-01-28
---

# Bug: CSS Overflow no Mobile

Sidebar causando scroll horizontal em telas < 375px.

## Fix
Adicionado `overflow-x: hidden` no container principal e ajustado breakpoint do sidebar.

```

---

## `bug-login-timeout.md`

```markdown
---
title: Bug - Login Timeout
status: active
priority: critical
tags:
  - bug
  - backend
  - auth
assignee: Diego
progress: 40
due: 2026-02-20
created: 2026-02-10
---

# Bug: Login Timeout

Usuarios reportando timeout no login apos update do OAuth provider.

## Investigacao
- Token refresh esta falhando silenciosamente
- Retry logic nao implementada no client

```

---

## `bug-triage.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('bug')"
    - "status != 'completed'"

formulas:
  urgency: "if(priority == 'critical', 4, if(priority == 'high', 3, if(priority == 'medium', 2, 1)))"
  severityBadge: "badge(priority, if(priority == 'critical', 'red', if(priority == 'high', 'orange', 'gray')))"
  urgencyColor: "color(if(priority == 'critical', 'CRITICAL', if(priority == 'high', 'HIGH', if(priority == 'medium', 'MED', 'LOW'))), if(priority == 'critical', 'red', if(priority == 'high', 'orange', 'yellow')))"
  hasEstimate: "if(file.hasProperty('estimated_hours'), badge('Yes', 'green'), badge('No', 'gray'))"

properties:
  file.name:
    displayName: Bug
  formula.severityBadge:
    displayName: Severity
  formula.urgencyColor:
    displayName: Urgency
  formula.hasEstimate:
    displayName: Estimated?
  assignee:
    displayName: Assigned To

views:
  - type: table
    name: By Urgency
    order:
      - file.name
      - formula.severityBadge
      - formula.urgencyColor
      - assignee
      - formula.hasEstimate
      - estimated_hours
    sort:
      - column: formula.urgency
        direction: DESC
    columnSize:
      file.name: 250
      priority: 100

```

---

## `calendar-deadlines.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('projeto')"

properties:
  file.name:
    displayName: Project
  status:
    displayName: Status
  assignee:
    displayName: Owner

views:
  - type: calendar
    name: Deadlines
    dateProperty: due
    weekStartDay: 1
    sort:
      - column: due
        direction: ASC

```

---

## `calendar-events.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('evento')"

properties:
  file.name:
    displayName: Event
  location:
    displayName: Location

views:
  - type: calendar
    name: Events
    dateProperty: start-date
    endDateProperty: end-date
    weekStartDay: 0

```

---

## `calendar-recent-edits.view`

```
_visible: false
_open_in_editor: true
filters: 'file.folder.endsWith("/collection-features")'
properties:
  file.name:
    displayName: Note

views:
  - type: calendar
    name: Recent Edits
    dateProperty: file.mtime
    weekStartDay: 1
    limit: 50

```

---

## `collection-display-functions.md`

```markdown
# Test: Display Functions — badge(), progress(), color()

%%
COMO TESTAR:
- Abra este arquivo no vault junto com os arquivos collection-examples/
- Cada bloco ```collection deve renderizar uma tabela com elementos visuais
- badge() → pill colorida
- progress() → barra de progresso com percentual
- color() → texto colorido
%%

## 1. badge() — Colored Pill

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  statusBadge: "badge(status, if(status == 'active', 'green', if(status == 'completed', 'blue', if(status == 'planning', 'purple', 'gray'))))"
  priorityBadge: "badge(priority, if(priority == 'critical', 'red', if(priority == 'high', 'orange', 'yellow')))"

properties:
  formula.statusBadge:
    displayName: Status
  formula.priorityBadge:
    displayName: Priority

views:
  - type: table
    name: Badges
    filters: "status != null"
    order:
      - file.name
      - formula.statusBadge
      - formula.priorityBadge
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Coluna Status: pills coloridas (green=active, blue=completed, purple=planning)
- Coluna Priority: pills coloridas (red=critical, orange=high, yellow=medium)
- Cores: blue, green, red, orange, purple, yellow, gray
%%

## 2. progress() — Progress Bar

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  bar: "if(progress != null, progress(progress, 100), '')"
  barRed: "if(progress != null, progress(progress, 100, 'red'), '')"

properties:
  formula.bar:
    displayName: "Progress (green)"
  formula.barRed:
    displayName: "Progress (red)"

views:
  - type: table
    name: Progress Bars
    filters: "progress != null"
    order:
      - file.name
      - progress
      - formula.bar
      - formula.barRed
    sort:
      - column: progress
        direction: DESC
```

%%
ESPERADO:
- Coluna "Progress (green)": barra visual verde com percentual
- Coluna "Progress (red)": mesma barra mas vermelha
- Valores: projeto-alpha=75%, projeto-beta=20%, projeto-gamma=100%
- Sintaxe: progress(value, max) ou progress(value, max, color)
%%

## 3. color() — Colored Text

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  coloredPriority: "color(priority, if(priority == 'critical', 'red', if(priority == 'high', 'orange', if(priority == 'medium', 'yellow', 'gray'))))"
  coloredStatus: "color(status, if(status == 'active', 'green', if(status == 'completed', 'blue', 'purple')))"

properties:
  formula.coloredPriority:
    displayName: Priority
  formula.coloredStatus:
    displayName: Status

views:
  - type: table
    name: Colored Text
    filters: "priority != null"
    order:
      - file.name
      - formula.coloredPriority
      - formula.coloredStatus
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Coluna Priority: texto colorido (red=critical, orange=high, yellow=medium)
- Coluna Status: texto colorido (green=active, blue=completed, purple=planning)
- Cores disponiveis: blue, green, red, orange, purple, yellow, gray
%%

## 4. link() — Clickable Links

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  noteLink: "file.asLink()"
  externalLink: "if(url != null, link(url, 'Open'), '')"

properties:
  formula.noteLink:
    displayName: Note Link
  formula.externalLink:
    displayName: External

views:
  - type: table
    name: Links
    filters: "status != null"
    order:
      - formula.noteLink
      - status
      - formula.externalLink
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Coluna Note Link: wikilink clicavel para a nota
- Coluna External: link clicavel "Open" para URL (se existir no frontmatter)
- Sintaxe: link(href, displayText), file.asLink()
%%

## 5. icon() — Inline Lucide Icons

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  statusIcon: "if(status == 'active', icon('rocket'), if(status == 'completed', icon('check-circle'), icon('circle')))"

properties:
  formula.statusIcon:
    displayName: ""
  file.name:
    displayName: Item

views:
  - type: table
    name: With Icons
    filters: "status != null"
    order:
      - formula.statusIcon
      - file.name
      - status
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Coluna vazia (sem header): icone Lucide renderizado (rocket, check-circle, circle)
- Sintaxe: icon(lucide-icon-name)
%%

## 6. html() and escapeHTML()

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  richStatus: "html('<strong>' + escapeHTML(status) + '</strong>')"

properties:
  formula.richStatus:
    displayName: Rich Status

views:
  - type: table
    name: HTML
    filters: "status != null"
    order:
      - file.name
      - formula.richStatus
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Coluna Rich Status: texto em negrito via HTML
- escapeHTML previne XSS em valores do frontmatter
- Sintaxe: html(content), escapeHTML(text)
%%

## 7. Combined — All Functions Together

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  statusBadge: "badge(status, if(status == 'active', 'green', if(status == 'completed', 'blue', 'gray')))"
  progressBar: "if(progress != null, progress(progress, 100), '')"
  coloredPriority: "color(if(priority == 'critical', 'CRITICAL', if(priority == 'high', 'HIGH', if(priority == 'medium', 'MED', 'LOW'))), if(priority == 'critical', 'red', if(priority == 'high', 'orange', 'yellow')))"

properties:
  file.name:
    displayName: Item
  formula.statusBadge:
    displayName: Status
  formula.progressBar:
    displayName: Progress
  formula.coloredPriority:
    displayName: Priority

views:
  - type: table
    name: Dashboard
    filters: "status != null"
    order:
      - file.name
      - formula.statusBadge
      - formula.coloredPriority
      - formula.progressBar
    sort:
      - column: file.name
        direction: ASC
```

%%
ESPERADO:
- Tabela combinando badge (Status), color (Priority), e progress (Progress)
- Demonstra que as 3 funcoes funcionam lado a lado na mesma view
%%

```

---

## `collection-display-names.md`

```markdown
---
title: Collection - Display Names e Colunas Custom
tags:
  - collection
  - exemplo
---

# Display Names e Colunas Custom

## 1. Renomear colunas com displayName

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: Custom Columns
    order:
      - file.name
      - status
      - assignee
      - progress
      - due
properties:
  file.name:
    displayName: Note
  assignee:
    displayName: Owner
  progress:
    displayName: "Progress (%)"
  due:
    displayName: Deadline
```

## 2. Apenas metadados de arquivo

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: File Metadata
    order:
      - file.name
      - file.folder
      - file.ext
      - file.size
properties:
  file.name:
    displayName: File
  file.folder:
    displayName: Folder
  file.ext:
    displayName: Extension
  file.size:
    displayName: Size (bytes)
```

```

---

## `collection-edge-cases.md`

```markdown
---
title: Collection - Edge Cases
tags:
  - collection
  - exemplo
---

# Edge Cases

## 1. Filtro que nao retorna nada

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('tag-que-nao-existe')"
views:
  - type: table
    name: Empty Result
    order:
      - file.name
      - status
```

## 2. View com filtro especifico da view (alem do global)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "status != 'backlog'"
views:
  - type: table
    name: Active Non-Bugs
    filters: "!file.hasTag('bug')"
    order:
      - file.name
      - status
      - priority
```

## 3. Bloco collection vazio (deve mostrar erro)

```collection
```

## 4. YAML invalido (deve mostrar erro sem crashar)

```collection
views: not-an-array
```

## 5. View sem type (deve mostrar erro)

```collection
views:
  - name: Missing Type
    order:
      - file.name
```

## 6. Views vazio (deve mostrar erro)

```collection
views: []
```

```

---

## `collection-filtros-avancados.md`

```markdown
---
title: Collection - Filtros Avancados
tags:
  - collection
  - exemplo
---

# Filtros Avancados

## 1. Filtro com tag especifica (frontend)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('frontend')"
views:
  - type: table
    name: Frontend Items
    order:
      - file.name
      - status
      - priority
      - assignee
```

## 2. Filtro AND composto (objetos)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "status == 'active'"
    - "priority == 'high'"
views:
  - type: table
    name: High Priority Active
    order:
      - file.name
      - assignee
      - progress
      - due
```

## 3. Filtro OR (bugs ou tasks)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
  or:
    - "file.hasTag('bug')"
    - "file.hasTag('task')"
views:
  - type: table
    name: Bugs & Tasks
    order:
      - file.name
      - status
      - priority
      - assignee
    sort:
      - column: status
        direction: ASC
```

## 4. Filtro NOT (excluir pessoal)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
  not:
    - "file.hasTag('pessoal')"
views:
  - type: table
    name: Work Items Only
    order:
      - file.name
      - status
      - tags
```

## 5. Filtro com expressao (progress > 50)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "progress > 50"
views:
  - type: table
    name: More Than Half Done
    order:
      - file.name
      - progress
      - status
```

```

---

## `collection-formulas.md`

```markdown
---
title: Collection - Formulas e Campos Calculados
tags:
  - collection
  - exemplo
---

# Formulas e Campos Calculados

## 1. Campo calculado simples (remaining %)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "progress != null"
formulas:
  remaining: "100 - progress"
views:
  - type: table
    name: Progress Tracker
    order:
      - file.name
      - progress
      - formula.remaining
      - status
properties:
  formula.remaining:
    displayName: Remaining %
```

## 2. Campo calculado condicional (status emoji)

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  statusLabel: "if(status == 'completed', 'Done', if(status == 'active', 'In Progress', if(status == 'planning', 'Planning', 'Backlog')))"
views:
  - type: table
    name: Status Labels
    order:
      - file.name
      - formula.statusLabel
      - priority
properties:
  formula.statusLabel:
    displayName: Status
```

## 3. Formula com prioridade numerica (para sort)

```collection
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  priorityScore: "if(priority == 'critical', 4, if(priority == 'high', 3, if(priority == 'medium', 2, 1)))"
views:
  - type: table
    name: By Priority Score
    order:
      - file.name
      - priority
      - formula.priorityScore
      - status
    sort:
      - column: formula.priorityScore
        direction: DESC
properties:
  formula.priorityScore:
    displayName: Score
```

```

---

## `collection-projetos-ativos.md`

```markdown
---
title: Collection - Projetos Ativos
tags:
  - collection
  - exemplo
---

# Projetos Ativos

Filtra apenas notas com status "active" e ordena por prioridade.

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "status == 'active'"
views:
  - type: table
    name: Active Items
    order:
      - file.name
      - priority
      - assignee
      - progress
      - due
    sort:
      - column: priority
        direction: ASC
```

```

---

## `collection-sorting-limit.md`

```markdown
---
title: Collection - Sorting e Limit
tags:
  - collection
  - exemplo
---

# Sorting e Limit

## 1. Sort simples (por nome A-Z)

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: Alphabetical
    order:
      - file.name
      - status
      - priority
    sort:
      - column: file.name
        direction: ASC
```

## 2. Sort multiplo (status ASC, priority DESC)

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: Status + Priority
    order:
      - file.name
      - status
      - priority
      - progress
    sort:
      - column: status
        direction: ASC
      - column: priority
        direction: DESC
```

## 3. Limit (top 3 por progress)

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: Top 3 Progress
    order:
      - file.name
      - progress
      - status
    sort:
      - column: progress
        direction: DESC
    limit: 3
```

## 4. Limit com filtro (2 bugs mais recentes)

```collection
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('bug')"
views:
  - type: table
    name: Latest Bugs
    order:
      - file.name
      - priority
      - assignee
      - status
    sort:
      - column: file.mtime
        direction: DESC
    limit: 2
```

```

---

## `collection-todos-os-itens.md`

```markdown
---
title: Collection - Todos os Itens
tags:
  - collection
  - exemplo
---

# Todos os Itens (Apenas Filtro de Pasta)

Lists every note in this example folder with basic info. The folder filter keeps it from listing the whole vault when the folder is copied into another vault.

```collection
filters: 'file.folder.endsWith("/collection-features")'
views:
  - type: table
    name: All Notes
    order:
      - file.name
      - status
      - priority
      - tags
```

```

---

## `daily-2026-02-14.md`

```markdown
---
title: Daily Note - 2026-02-14
status: active
priority: medium
tags:
  - daily
  - log
assignee: Diego
progress: 50
created: 2026-02-14
mood: focused
---

# Daily Note - 2026-02-14

## Morning
- Review PR do Projeto Alpha
- Fix do bug de login (em progresso)

## Afternoon
- Pair programming com Carlos no Beta
- Testar collection feature do Kokobrain

```

---

## `evento-annual-retreat.md`

```markdown
---
title: Annual Company Retreat
tags:
  - evento
  - team
category: work
location: Gramado
start-date: 2026-09-15
end-date: 2026-09-19
---

# Annual Company Retreat

Five-day retreat for strategy planning, team building, and relaxation.

## Schedule
- Mon-Tue: Strategy sessions
- Wed: Free day / activities
- Thu: Workshops
- Fri: Wrap-up and action items

```

---

## `evento-birthday-party.md`

```markdown
---
title: Birthday Party
tags:
  - evento
  - pessoal
category: personal
location: Home
start-date: 2026-08-12
end-date: 2026-08-12
---

# Birthday Party

Surprise birthday party at home.

```

---

## `evento-design-workshop.md`

```markdown
---
title: Design Workshop
tags:
  - evento
  - design
category: conference
location: Curitiba
start-date: 2026-02-15
end-date: 2026-02-17
---

# Design Workshop

Three-day intensive design workshop with UI/UX experts.

## Topics
- Design systems
- Accessibility
- Motion design

```

---

## `evento-hackathon.md`

```markdown
---
title: Internal Hackathon
tags:
  - evento
  - team
category: work
location: Office
start-date: 2026-05-18
end-date: 2026-05-20
---

# Internal Hackathon

48-hour hackathon focused on developer tooling improvements.

## Rules
- Teams of 2-4
- Must be a working prototype by Sunday
- Judging Monday morning

```

---

## `evento-product-launch.md`

```markdown
---
title: Product Launch v2.0
tags:
  - evento
  - produto
category: work
location: Online
start-date: 2026-04-01
end-date: 2026-04-01
---

# Product Launch v2.0

Launch event for version 2.0 with live demo and Q&A.

```

---

## `evento-rust-meetup.md`

```markdown
---
title: Rust Meetup
tags:
  - evento
  - tech
category: conference
location: Online
start-date: 2026-05-08
end-date: 2026-05-08
---

# Rust Meetup

Monthly Rust community meetup with lightning talks.

```

---

## `evento-sprint-review.md`

```markdown
---
title: Sprint Review Q1
tags:
  - evento
  - team
category: work
location: Online
start-date: 2026-01-28
end-date: 2026-01-28
---

# Sprint Review Q1

End-of-sprint review and demo session.

```

---

## `evento-summer-vacation.md`

```markdown
---
title: Summer Vacation
tags:
  - evento
  - pessoal
category: personal
location: Florianópolis
start-date: 2026-06-20
end-date: 2026-07-05
---

# Summer Vacation

Two weeks off in Florianópolis.

```

---

## `evento-svelte-summit.md`

```markdown
---
title: Svelte Summit
tags:
  - evento
  - tech
category: conference
location: Online
start-date: 2026-10-10
end-date: 2026-10-11
---

# Svelte Summit

Annual Svelte community conference with talks from core team members.

```

---

## `evento-team-offsite.md`

```markdown
---
title: Team Offsite
tags:
  - evento
  - team
category: work
location: Rio de Janeiro
start-date: 2026-03-10
end-date: 2026-03-12
---

# Team Offsite

Quarterly team offsite for planning and team building.

## Agenda
- Strategy review
- OKR planning
- Team activities

```

---

## `evento-tech-conference.md`

```markdown
---
title: Tech Conference 2026
tags:
  - evento
  - tech
category: conference
location: São Paulo
start-date: 2026-03-20
end-date: 2026-03-22
---

# Tech Conference 2026

Annual tech conference with talks on Svelte, Rust, and AI.

## Schedule
- Day 1: Workshops
- Day 2: Keynotes
- Day 3: Hackathon

```

---

## `evento-year-end.md`

```markdown
---
title: Year-End Celebration
tags:
  - evento
  - team
category: personal
location: Restaurant
start-date: 2026-12-18
end-date: 2026-12-18
---

# Year-End Celebration

Team dinner and celebration to wrap up the year.

```

---

## `ideia-graph-3d.md`

```markdown
---
title: Ideia - Graph View 3D
status: backlog
priority: low
tags:
  - ideia
  - frontend
  - experimental
assignee: Diego
progress: 0
created: 2026-02-12
---

# Ideia: Graph View 3D

Explorar Three.js ou WebGPU para uma visualizacao 3D do graph de notas.

## Refs
- https://threejs.org
- Force-directed graph em 3D
- Poderia usar WebWorker para calculo de physics

```

---

## `linear-calendar-events.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('evento')"

properties:
  file.name:
    displayName: Event
  category:
    displayName: Category

views:
  - type: linear-calendar
    name: Year Overview
    dateProperty: start-date
    endDateProperty: end-date
    colorProperty: category

```

---

## `meeting-kickoff-beta.md`

```markdown
---
title: Meeting - Kickoff Projeto Beta
status: completed
priority: medium
tags:
  - meeting
  - projeto
  - backend
assignee: Carlos
progress: 100
due: 2026-02-01
created: 2026-01-30
participants:
  - Diego
  - Carlos
  - Ana
---

# Meeting: Kickoff Projeto Beta

## Decisoes
- Stack: Rust + Axum + SQLx
- Database: PostgreSQL
- Deploy: Docker + Fly.io

## Action Items
- Carlos: setup do repo
- Diego: CI/CD pipeline
- Ana: documentar API spec

```

---

## `project-tracker.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasTag('projeto')"

formulas:
  daysLeft: "if(due != null, number((date(due) - today()) / 86400000), null)"
  statusBadge: "badge(if(status == 'completed', 'Done', if(status == 'active', 'In Progress', 'Planned')), if(status == 'completed', 'green', if(status == 'active', 'blue', 'gray')))"
  progressBar: "if(progress != null, progress(progress, 100), '')"

properties:
  file.name:
    displayName: Project
  formula.daysLeft:
    displayName: Days Left
  formula.statusBadge:
    displayName: Phase
  formula.progressBar:
    displayName: Progress
  assignee:
    displayName: Owner

views:
  - type: table
    name: Overview
    order:
      - file.name
      - formula.statusBadge
      - assignee
      - formula.progressBar
      - formula.daysLeft
    sort:
      - column: progress
        direction: DESC
    columnSize:
      file.name: 220
      formula.statusBadge: 120

  - type: table
    name: Active Only
    filters: "status == 'active'"
    order:
      - file.name
      - assignee
      - progress
      - due
    sort:
      - column: due
        direction: ASC

  - type: table
    name: Completed
    filters: "status == 'completed'"
    order:
      - file.name
      - assignee
      - progress
    sort:
      - column: file.name
        direction: ASC

```

---

## `projeto-alpha.md`

```markdown
---
title: Projeto Alpha
status: active
priority: high
tags:
  - projeto
  - frontend
  - svelte
assignee: Diego
progress: 75
due: 2026-03-15
created: 2026-01-10
---

# Projeto Alpha

Rebuild do frontend usando Svelte 5 com runes.

## Tasks
- [x] Setup inicial
- [x] Componentes base
- [ ] Testes E2E
- [ ] Deploy

```

---

## `projeto-beta.md`

```markdown
---
title: Projeto Beta
status: planning
priority: medium
tags:
  - projeto
  - backend
  - rust
assignee: Carlos
progress: 20
due: 2026-06-01
created: 2026-02-01
---

# Projeto Beta

API em Rust com Axum para o novo microservico.

## Tasks
- [x] Definir schema
- [ ] Implementar endpoints
- [ ] Testes de carga

```

---

## `projeto-gamma.md`

```markdown
---
title: Projeto Gamma
status: completed
priority: low
tags:
  - projeto
  - docs
assignee: Ana
progress: 100
due: 2026-01-30
created: 2025-12-15
---

# Projeto Gamma

Documentacao interna da API e onboarding guide.

Finalizado e publicado na wiki.

```

---

## `receita-bolo-chocolate.md`

```markdown
---
title: Receita - Bolo de Chocolate
status: completed
priority: low
tags:
  - pessoal
  - receita
rating: 5
servings: 12
created: 2026-01-05
---

# Bolo de Chocolate

## Ingredientes
- 2 xicaras de farinha
- 1 xicara de cacau em po
- 3 ovos
- 1 xicara de leite

## Modo de Preparo
Misturar tudo e assar a 180C por 40 min.

Resultado: excelente!

```

---

## `recent-activity.view`

```
_visible: false
_open_in_editor: true
filters: 'file.folder.endsWith("/collection-features")'
formulas:
  lastModified: "file.mtime.format('YYYY-MM-DD')"
  modifiedAgo: "file.mtime.relative()"
  createdDate: "if(created != null, date(created).format('MMM DD'), 'Unknown')"

properties:
  file.name:
    displayName: Note
  formula.lastModified:
    displayName: Last Modified
  formula.modifiedAgo:
    displayName: How Long Ago
  formula.createdDate:
    displayName: Created
  status:
    displayName: Status

views:
  - type: table
    name: Recently Modified
    order:
      - file.name
      - formula.modifiedAgo
      - formula.lastModified
      - status
    sort:
      - column: file.mtime
        direction: DESC
    limit: 5
    columnSize:
      file.name: 240
      formula.modifiedAgo: 140

  - type: table
    name: All Notes by Date
    order:
      - file.name
      - formula.lastModified
      - formula.createdDate
      - status
    sort:
      - column: file.mtime
        direction: DESC

```

---

## `sprint-board.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
  or:
    - "file.hasTag('bug')"
    - "file.hasTag('task')"

formulas:
  progressBar: "if(progress != null, progress(progress, 100), progress(0, 100, 'gray'))"
  deadlineBadge: "if(due != null, badge(if(date(due) < today(), 'Overdue', 'On Track'), if(date(due) < today(), 'red', 'green')), badge('No Deadline', 'gray'))"
  effortBadge: "if(estimated_hours != null, badge(if(estimated_hours > 4, 'Large', if(estimated_hours > 2, 'Medium', 'Small')), if(estimated_hours > 4, 'orange', if(estimated_hours > 2, 'yellow', 'green'))), badge('?', 'gray'))"

properties:
  file.name:
    displayName: Item
  formula.progressBar:
    displayName: Progress
  formula.deadlineBadge:
    displayName: Deadline
  formula.effortBadge:
    displayName: Effort
  priority:
    displayName: Priority
  assignee:
    displayName: Owner

views:
  - type: table
    name: Active Sprint
    filters: "status == 'active'"
    order:
      - file.name
      - priority
      - assignee
      - formula.progressBar
      - formula.deadlineBadge
      - formula.effortBadge
    sort:
      - column: priority
        direction: ASC
      - column: progress
        direction: DESC
    columnSize:
      file.name: 230
      formula.deadlineBadge: 130

  - type: table
    name: Backlog
    filters: "status == 'backlog' || status == 'planning'"
    order:
      - file.name
      - priority
      - formula.effortBadge
      - tags
    sort:
      - column: priority
        direction: ASC

```

---

## `task-refactor-store.md`

```markdown
---
title: Task - Refatorar Settings Store
status: active
priority: high
tags:
  - task
  - frontend
  - refactor
assignee: Diego
progress: 60
due: 2026-02-28
created: 2026-02-08
estimated_hours: 8
---

# Refatorar Settings Store

Migrar de store monolitico para modular (por feature).

## Checklist
- [x] Separar theme settings
- [x] Separar editor settings
- [ ] Separar plugin settings
- [ ] Atualizar todos os consumers

```

---

## `team-workload.view`

```
_visible: false
_open_in_editor: true
filters:
  and:
    - 'file.folder.endsWith("/collection-features")'
    - "file.hasProperty('assignee')"

formulas:
  type: "if(file.hasTag('bug'), 'Bug', if(file.hasTag('projeto'), 'Project', if(file.hasTag('task'), 'Task', 'Other')))"
  tagList: "tags.join(', ')"
  statusLabel: "status.title()"

properties:
  file.name:
    displayName: Item
  formula.type:
    displayName: Type
  formula.tagList:
    displayName: Tags
  formula.statusLabel:
    displayName: Status
  assignee:
    displayName: Owner
  progress:
    displayName: "Done (%)"

views:
  - type: table
    name: All Assignments
    order:
      - assignee
      - file.name
      - formula.type
      - formula.statusLabel
      - progress
    sort:
      - column: assignee
        direction: ASC
      - column: progress
        direction: DESC
    columnSize:
      assignee: 120
      file.name: 220
      formula.type: 100

```


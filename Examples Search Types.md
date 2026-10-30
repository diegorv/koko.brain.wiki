# Examples: Search Types

Sample files for the **Search Types** feature.

---

## `01-daily-standup.md`

```markdown
---
tags: [meeting, standup, engineering]
date: 2025-01-15
---

# Daily Standup — Jan 15

## What I did yesterday
- Fixed the authentication bug in the login flow (#1234)
- Reviewed Maria's PR for the payment gateway integration
- Paired with Lucas on the database migration script

## What I'm doing today
- Continue working on the user profile redesign
- Write unit tests for the new password reset endpoint
- Attend the sprint retrospective at 3pm

## Blockers
- Waiting on DevOps to provision the staging environment
- Need design approval for the new onboarding screens

```

---

## `02-architecture-decision.md`

```markdown
---
tags: [architecture, decision, backend]
date: 2025-01-10
---

# ADR-007: Migrating from REST to GraphQL

## Context
Our current REST API has grown to 47 endpoints. Frontend teams frequently need to make multiple requests to assemble a single view, leading to waterfall loading patterns and over-fetching of data.

## Decision
We will adopt GraphQL as the primary API layer for new features, while maintaining existing REST endpoints for backward compatibility.

## Rationale
- **Reduced network overhead**: Clients request exactly the data they need
- **Stronger typing**: Schema-first development catches errors at compile time
- **Better developer experience**: Auto-generated types from schema, built-in documentation
- **Incremental adoption**: REST and GraphQL can coexist behind the same gateway

## Consequences
- Team needs GraphQL training (estimated 2 weeks ramp-up)
- Additional complexity in the API gateway layer
- Need to implement rate limiting differently (query cost analysis vs endpoint-based)

## Status
Accepted — implementation begins Sprint 14.

```

---

## `03-1on1-with-maria.md`

```markdown
---
tags: [1on1, people, maria]
date: 2025-01-12
---

# 1:1 with Maria — Jan 12

## How are things going?
Maria mentioned she's been feeling overwhelmed with the payment integration project. The scope expanded twice since the initial estimate and she's worried about the deadline.

## Career development
- She's interested in moving into a tech lead role in the next 6 months
- Suggested she start leading the weekly architecture review sessions
- Recommended the "Staff Engineer" book by Will Larson

## Action items
- [ ] Schedule a meeting with PM to re-scope the payment project
- [ ] Set up a mentoring session with Carlos (senior tech lead)
- [ ] Maria to present at next month's engineering all-hands

## Personal notes
Maria seems stressed but motivated. Need to make sure she doesn't burn out. Consider redistributing some of her bug triage duties to free up focus time.

```

---

## `04-project-kickoff.md`

```markdown
---
tags: [project, planning, product]
date: 2025-01-08
---

# Project Kickoff: Mobile App Redesign

## Objective
Modernize the mobile experience to increase user engagement by 25% and reduce churn by 15% over the next quarter.

## Team
- **Product**: Ana (PM), Jorge (Designer)
- **Engineering**: Diego (Lead), Maria, Lucas, Sofia
- **QA**: Roberto

## Timeline
| Phase | Duration | Deliverable |
|-------|----------|------------|
| Discovery | 2 weeks | User research report |
| Design | 3 weeks | Figma prototypes |
| Development | 6 weeks | MVP release |
| Polish | 2 weeks | Bug fixes + performance |

## Key risks
1. Design system components may need significant updates
2. Push notification infrastructure is aging and may need replacement
3. iOS and Android parity — some features only exist on one platform

## Success metrics
- App store rating >= 4.5 stars
- Daily active users +25%
- Session duration +30%
- Crash-free rate >= 99.5%

```

---

## `05-debugging-session.md`

```markdown
---
tags: [debugging, incident, production]
date: 2025-01-14
---

# Debugging: Memory Leak in Worker Service

## Symptoms
- Worker pods restarting every 4-6 hours in production
- Memory usage climbs linearly from 256MB to the 2GB limit
- No errors in application logs, only OOMKilled in Kubernetes events

## Root cause investigation
1. **Heap dump analysis**: Found 847,000 retained `EventListener` objects
2. **Code review**: The `processQueue()` function registers a new listener on each invocation but never removes old ones
3. **Timeline**: Bug introduced in commit `a3f8e2c` (PR #892) — merged 3 days ago

## Fix
```javascript
// Before (leaky)
async function processQueue() {
  emitter.on('job:complete', handleComplete);
  // ...
}

// After (fixed)
async function processQueue() {
  emitter.removeAllListeners('job:complete');
  emitter.on('job:complete', handleComplete);
  // ...
}
```

## Prevention
- Added a metric for event listener count per emitter
- Set up alerting when listener count exceeds 100
- Added to PR checklist: "Are all event listeners properly cleaned up?"

## Impact
- 3 days of degraded performance
- ~200 failed background jobs (all retried successfully)
- No customer-facing impact thanks to retry mechanism

```

---

## `06-recipe-carbonara.md`

```markdown
---
tags: [recipe, cooking, italian]
date: 2025-01-11
---

# Spaghetti Carbonara

## Ingredients (serves 2)
- 200g spaghetti
- 150g guanciale (or pancetta if unavailable)
- 3 egg yolks + 1 whole egg
- 80g Pecorino Romano, finely grated
- Freshly ground black pepper
- Salt for pasta water

## Instructions
1. Bring a large pot of salted water to boil
2. Cut guanciale into small strips or cubes
3. Cook guanciale in a cold pan over medium heat until crispy (8-10 min)
4. While guanciale cooks, mix eggs + pecorino + pepper in a bowl
5. Cook spaghetti 1 minute less than package directions
6. Reserve 1 cup of pasta water before draining
7. Add drained pasta to the guanciale pan (heat OFF)
8. Pour egg mixture over pasta and toss vigorously
9. Add pasta water a splash at a time until creamy
10. Serve immediately with extra pecorino and pepper

## Notes
- **Never** add cream. Real carbonara gets its creaminess from eggs + cheese + pasta water.
- The residual heat cooks the eggs gently. If the pan is too hot, you get scrambled eggs.
- Guanciale is cured pork cheek — it has a different flavor than pancetta or bacon.

```

---

## `07-book-notes.md`

```markdown
---
tags: [books, reading, productivity]
date: 2025-01-09
---

# Book Notes: Deep Work by Cal Newport

## Core thesis
The ability to perform deep work is becoming increasingly rare and increasingly valuable. Those who cultivate this skill will thrive.

## Key concepts

### Deep Work vs Shallow Work
- **Deep work**: Professional activities performed in a state of distraction-free concentration that push your cognitive capabilities to their limit
- **Shallow work**: Non-cognitively demanding, logistical-style tasks, often performed while distracted

### The 4 Rules
1. **Work deeply**: Create rituals and routines that minimize willpower needed to start deep work
2. **Embrace boredom**: Train your brain to resist distraction even outside of work
3. **Quit social media**: Apply the craftsman approach — adopt tools only if benefits substantially outweigh costs
4. **Drain the shallows**: Reduce shallow obligations ruthlessly

## Favorite quotes
> "If you don't produce, you won't thrive — no matter how skilled or talented you are."

> "Two core abilities for thriving in the new economy: the ability to quickly master hard things, and the ability to produce at an elite level."

## How I'm applying this
- Blocked 9am-12pm every day for deep work (no Slack, no email)
- Moved all meetings to afternoon blocks
- Deleted Twitter and Instagram from my phone
- Using a paper notebook for planning instead of digital tools during focus blocks

```

---

## `08-travel-lisbon.md`

```markdown
---
tags: [travel, portugal, vacation]
date: 2025-01-06
---

# Lisbon Trip Planning — February 2025

## Flights
- **Outbound**: Feb 14, GRU → LIS, TAP TP092, departs 22:15
- **Return**: Feb 22, LIS → GRU, TAP TP091, departs 10:30

## Accommodation
Airbnb in Alfama neighborhood — close to Castelo de São Jorge, walking distance to everything. Host: Pedro. Check-in after 3pm.

## Must visit
- [ ] Pastéis de Belém (the original pastel de nata!)
- [ ] Torre de Belém + Mosteiro dos Jerónimos
- [ ] Time Out Market for lunch
- [ ] Tram 28 through the old neighborhoods
- [ ] LX Factory for artsy shops and cafes
- [ ] Day trip to Sintra (Palácio da Pena)
- [ ] Sunset at Miradouro da Graça

## Food & Drink
- Bacalhau à Brás (codfish dish)
- Francesinha if we do a day trip to Porto
- Ginjinha — sour cherry liqueur, try it at A Ginjinha near Rossio
- Bifana — pork sandwich, simple but incredible

## Budget
- Flights: R$4,200 (already booked)
- Accommodation: €85/night × 8 = €680
- Food + activities: ~€100/day × 8 = €800
- Total estimate: ~R$12,000

```

---

## `09-sprint-retro.md`

```markdown
---
tags: [retro, agile, team]
date: 2025-01-15
---

# Sprint 13 Retrospective

## What went well
- Shipped the new search feature on time
- Zero production incidents this sprint
- Code review turnaround improved from 48h to under 24h
- Lucas's tech talk on WebSockets was excellent

## What didn't go well
- Underestimated the complexity of the payment gateway migration
- Too many context switches due to urgent bug fixes mid-sprint
- Documentation fell behind — several PRs merged without updating docs
- Flaky tests in the CI pipeline wasted ~4 hours of debugging time

## Action items
- [ ] **Diego**: Set up a dedicated "interrupt handler" rotation to shield the team from unplanned work
- [ ] **Sofia**: Create a documentation checklist template for PR reviews
- [ ] **Lucas**: Investigate and fix the top 5 flaky tests by next sprint
- [ ] **Team**: Try "no meeting Wednesday" as an experiment for Sprint 14

## Team health check (1-5)
| Category | Score |
|----------|-------|
| Teamwork | 4 |
| Learning | 4 |
| Fun | 3 |
| Delivering value | 4 |
| Mission & purpose | 3 |

Overall morale is good but people want more uninterrupted focus time.

```

---

## `10-fitness-log.md`

```markdown
---
tags: [fitness, health, workout]
date: 2025-01-15
---

# Workout Log — Week 3

## Monday — Upper Body
| Exercise | Sets × Reps | Weight |
|----------|------------|--------|
| Bench Press | 4×8 | 80kg |
| Overhead Press | 3×10 | 40kg |
| Barbell Row | 4×8 | 70kg |
| Dumbbell Curl | 3×12 | 14kg |
| Tricep Pushdown | 3×12 | 25kg |

## Wednesday — Lower Body
| Exercise | Sets × Reps | Weight |
|----------|------------|--------|
| Squat | 4×6 | 110kg |
| Romanian Deadlift | 3×10 | 80kg |
| Leg Press | 3×12 | 180kg |
| Calf Raises | 4×15 | 60kg |

## Friday — Full Body
| Exercise | Sets × Reps | Weight |
|----------|------------|--------|
| Deadlift | 3×5 | 140kg |
| Pull-ups | 4×8 | BW+10kg |
| Incline Bench | 3×10 | 60kg |
| Lunges | 3×10 each | 20kg DBs |

## Notes
- Squat form felt off on Wednesday, need to focus on bracing
- Bench press 80kg for 8 reps is a new PR!
- Sleep has been inconsistent — averaging 6.5h instead of the target 8h
- Protein intake goal: 160g/day, actually averaging closer to 140g

```

---

## `11-investment-notes.md`

```markdown
---
tags: [finance, investing, portfolio]
date: 2025-01-13
---

# Investment Portfolio Review — Q4 2024

## Performance summary
- **Total return (YTD)**: +18.3%
- **Benchmark (IBOV)**: +12.1%
- **Alpha**: +6.2%

## Asset allocation
| Asset class | Target | Actual | Action needed |
|-------------|--------|--------|--------------|
| Brazilian stocks | 40% | 43% | Slight rebalance |
| US stocks (via BDR) | 25% | 24% | On target |
| Fixed income (CDB/LCI) | 25% | 22% | Increase |
| Crypto | 5% | 8% | Take profits |
| Cash | 5% | 3% | Build reserve |

## Key decisions
1. **Sold MGLU3**: After 40% recovery, fundamentals still don't justify holding. Retail sector remains challenging.
2. **Added WEGE3**: Strong industrial company with consistent dividends and export exposure.
3. **Reduced BTC position**: Took 30% profits after the rally. Still bullish long-term but want to lock in gains.

## Lessons learned
- Patience paid off with the WEG position — waited 3 months for the right entry point
- Should have set stop-losses on the small-cap positions earlier
- Dollar-cost averaging into US stocks via BDRs is working well

## Next quarter plan
- Increase fixed income allocation to hedge against Selic rate uncertainty
- Research REITs (FIIs) for passive income generation
- Set up automated monthly contributions to the emergency fund

```

---

## `12-learning-rust.md`

```markdown
---
tags: [learning, programming, rust]
date: 2025-01-07
---

# Rust Learning Notes

## Ownership & Borrowing
The ownership system is Rust's most unique feature. Every value has a single owner, and when the owner goes out of scope, the value is dropped.

```rust
let s1 = String::from("hello");
let s2 = s1; // s1 is MOVED to s2, s1 is no longer valid
// println!("{s1}"); // This would fail to compile!
```

### Borrowing rules
1. You can have **either** one mutable reference OR any number of immutable references
2. References must always be valid (no dangling pointers)

```rust
let mut s = String::from("hello");
let r1 = &s;     // OK: immutable borrow
let r2 = &s;     // OK: another immutable borrow
// let r3 = &mut s; // ERROR: can't borrow as mutable while immutable borrows exist
```

## Error Handling
Rust doesn't have exceptions. Instead it uses `Result<T, E>` for recoverable errors and `panic!` for unrecoverable ones.

```rust
use std::fs::File;

fn read_config() -> Result<String, std::io::Error> {
    let content = std::fs::read_to_string("config.toml")?; // ? propagates errors
    Ok(content)
}
```

## Pattern Matching
`match` is exhaustive — you must handle every possible case.

```rust
enum Command {
    Quit,
    Echo(String),
    Move { x: i32, y: i32 },
}

match command {
    Command::Quit => println!("Quitting"),
    Command::Echo(msg) => println!("{msg}"),
    Command::Move { x, y } => println!("Moving to ({x}, {y})"),
}
```

## What I find hard
- Lifetimes annotation syntax (`'a`) — when do I actually need them?
- The borrow checker fighting me on tree/graph data structures
- Async Rust is significantly more complex than sync code

```

---

## `13-meeting-product-review.md`

```markdown
---
tags: [meeting, product, review]
date: 2025-01-14
---

# Product Review: Dashboard Analytics Feature

## Attendees
Ana (PM), Diego (Eng Lead), Jorge (Design), Carla (Data), Roberto (QA)

## Demo summary
Jorge walked through the new analytics dashboard. It includes:
- Real-time visitor count with sparkline charts
- Conversion funnel visualization (visit → signup → purchase)
- Cohort retention heatmap
- Export to CSV functionality

## Feedback

### What looks great
- The retention heatmap is intuitive and visually compelling
- Loading states and empty states are well-handled
- Mobile responsive layout works surprisingly well for data-heavy screens

### Concerns raised
- **Performance**: Carla flagged that the cohort query takes 12 seconds on large datasets. Need to add pre-aggregation or caching.
- **Accessibility**: Color-only encoding on the heatmap won't work for colorblind users. Add numeric labels.
- **Scope**: Real-time visitor count requires WebSocket infrastructure we don't have yet. Can we defer to v2?

## Decisions
1. Ship v1 without real-time — use polling every 60 seconds instead
2. Add numeric labels to all visualizations for accessibility
3. Carla will create a materialized view for cohort data to fix performance
4. Target release: Sprint 15 (Feb 3)

## Open questions
- Should we gate this behind a premium plan or make it available to all users?
- How do we handle data for accounts with 1M+ events?

```

---

## `14-garden-journal.md`

```markdown
---
tags: [garden, hobby, plants]
date: 2025-01-10
---

# Garden Journal — January 2025

## Current plants

### Balcony herbs
- **Basil**: Growing well, harvested twice this month. Getting leggy — needs pruning.
- **Rosemary**: Thriving. Barely needs watering. Used in the roast chicken last week.
- **Mint**: Invasive as expected. Moved to its own pot to prevent takeover.
- **Cilantro**: Bolted in the heat. Need to replant from seed next month.

### Indoor plants
- **Monstera deliciosa**: New leaf unfurling! Fourth leaf since repotting in October.
- **Pothos**: Propagated 3 cuttings in water. Roots visible after 2 weeks.
- **Snake plant**: Completely maintenance-free. Haven't watered in 3 weeks.
- **Fiddle leaf fig**: Lost two lower leaves. Might be overwatering — switching to bi-weekly.

## Tasks for February
- [ ] Start tomato seedlings indoors (6-8 weeks before last frost)
- [ ] Repot the monstera — roots coming out of drainage holes
- [ ] Order fertilizer for spring growing season
- [ ] Build a simple drip irrigation system for the balcony herbs

## Lessons learned
- Terracotta pots dry out much faster than plastic in summer
- The south-facing balcony gets too hot for lettuce — need shade cloth
- Companion planting basil near tomatoes really does help with pests

```

---

## `15-incident-postmortem.md`

```markdown
---
tags: [incident, postmortem, infrastructure]
date: 2025-01-13
---

# Incident Postmortem: Database Outage — Jan 11

## Summary
Production PostgreSQL primary went offline for 47 minutes due to disk space exhaustion. All write operations failed. Read replicas continued serving cached data.

## Timeline (UTC-3)
| Time | Event |
|------|-------|
| 14:23 | Disk usage alert fires at 90% threshold |
| 14:25 | On-call engineer (Lucas) acknowledges alert |
| 14:31 | Disk hits 100%. PostgreSQL stops accepting writes |
| 14:33 | Customer reports start arriving via support |
| 14:40 | Lucas identifies WAL files consuming 180GB |
| 14:52 | Emergency: archived old WAL files to S3, freed 50GB |
| 14:58 | PostgreSQL resumes normal operation |
| 15:18 | All queued writes processed, full service restored |

## Root cause
The `archive_command` in PostgreSQL was failing silently for 5 days, causing WAL (Write-Ahead Log) files to accumulate instead of being archived and cleaned up. The archive script had a hardcoded path that broke during the last infrastructure migration.

## Impact
- 47 minutes of write unavailability
- ~3,200 failed API requests (all returned 503)
- No data loss — WAL replay recovered everything
- Estimated revenue impact: ~R$8,000 (failed checkout attempts)

## Action items
- [x] Fix archive_command path and verify it works
- [x] Add monitoring for WAL file count and archive lag
- [ ] Implement disk usage alerting at 70%, 80%, 90% thresholds
- [ ] Create runbook for disk space emergencies
- [ ] Schedule quarterly infrastructure config audit
- [ ] Evaluate moving to managed RDS to reduce operational burden

## What went well
- Read replicas kept the site partially functional
- Lucas responded quickly and had good troubleshooting instincts
- No data was lost thanks to WAL design

```

---

## `16-personal-goals.md`

```markdown
---
tags: [personal, goals, planning]
date: 2025-01-01
---

# 2025 Goals

## Professional
- [ ] Get promoted to Senior Engineer by Q3
- [ ] Contribute to at least 2 open-source projects
- [ ] Give a talk at a local tech meetup or conference
- [ ] Complete the AWS Solutions Architect certification
- [ ] Read 12 technical books (1 per month)

## Health & Fitness
- [ ] Reach 85kg body weight (currently 82kg)
- [ ] Bench press 100kg (currently 80kg)
- [ ] Run a 10K race in under 50 minutes
- [ ] Sleep 8 hours per night consistently
- [ ] Cook at home at least 5 days per week

## Financial
- [ ] Build emergency fund to 6 months of expenses
- [ ] Invest 30% of income consistently
- [ ] Pay off the remaining credit card debt by March
- [ ] Start a side project that generates passive income

## Personal
- [ ] Travel to 2 new countries (Portugal + Japan planned)
- [ ] Learn to play guitar — complete beginner course
- [ ] Meditate daily for at least 10 minutes
- [ ] Call family every Sunday
- [ ] Reduce screen time to under 3 hours/day on weekends

## Quarterly review dates
- Q1: April 1
- Q2: July 1
- Q3: October 1
- Q4: December 31

```

---

## `17-burnout-prevention.md`

```markdown
---
tags: [wellbeing, management, culture]
date: 2025-01-11
---

# Recognizing and Preventing Team Exhaustion

## Warning signs to watch for
- Increased cynicism or negativity in standups
- Drop in code review quality — rubber-stamping approvals
- People working late but delivering less
- Skipping social events or team lunches
- Taking fewer risks, avoiding challenging tasks

## Strategies that work
1. **Protect focus time**: Block 4-hour windows where nobody can schedule meetings
2. **Say no to scope creep**: If we add something, we remove something else
3. **Celebrate small wins**: Not just ship dates — also refactors, mentoring, good docs
4. **Rotate on-call fairly**: Nobody should be on-call more than once per month
5. **Encourage actual vacations**: Time off where you truly disconnect, no Slack checking

## Recovery actions
When someone is already showing signs of exhaustion:
- Reduce their workload by 30% for 2-3 sprints
- Pair them with a junior for mentoring (changes pace, builds connection)
- Offer flexible hours or remote days
- Have an honest conversation — acknowledge the situation without judgment

## Resources
- "Burnout" by Emily & Amelia Nagoski
- Manager Tools podcast episodes on workload management
- Company EAP (Employee Assistance Program) for professional support

```

---

## `18-api-design-guidelines.md`

```markdown
---
tags: [engineering, standards, api]
date: 2025-01-09
---

# API Design Guidelines

## Naming conventions
- Use plural nouns for resources: `/users`, `/orders`, `/products`
- Use kebab-case for multi-word paths: `/order-items`, `/user-profiles`
- Avoid verbs in URLs — the HTTP method IS the verb

## HTTP methods
| Method | Purpose | Idempotent? |
|--------|---------|-------------|
| GET | Retrieve a resource | Yes |
| POST | Create a new resource | No |
| PUT | Replace a resource entirely | Yes |
| PATCH | Partially update a resource | No |
| DELETE | Remove a resource | Yes |

## Response format
Always return JSON with consistent structure:
```json
{
  "data": { ... },
  "meta": { "page": 1, "totalPages": 5 },
  "errors": []
}
```

## Error handling
Use standard HTTP status codes:
- `400` — Bad request (validation failure)
- `401` — Not authenticated
- `403` — Authenticated but not authorized
- `404` — Resource not found
- `409` — Conflict (e.g., duplicate email)
- `422` — Unprocessable entity (semantic validation)
- `429` — Rate limited
- `500` — Internal server error (our fault, never intentional)

## Pagination
Use cursor-based pagination for large datasets:
```
GET /users?cursor=abc123&limit=20
```

## Versioning
Prefix all routes with version: `/v1/users`. Never break existing contracts. Deprecate with 6-month notice period.

## Authentication
All endpoints require Bearer token except:
- `POST /v1/auth/login`
- `POST /v1/auth/register`
- `GET /v1/health`

```

---

## `19-music-playlist.md`

```markdown
---
tags: [music, playlist, personal]
date: 2025-01-14
---

# Focus & Coding Playlist

## Lo-fi / Ambient
- Nujabes — Feather
- Tycho — Awake
- Bonobo — Kerala
- Emancipator — First Snow
- Kiasmos — Blurred

## Post-Rock (when I need energy)
- Explosions in the Sky — Your Hand in Mine
- Mogwai — Take Me Somewhere Nice
- God Is an Astronaut — All Is Violent, All Is Bright
- This Will Destroy You — The Mighty Rio Grande

## Jazz
- Bill Evans — Waltz for Debby
- Miles Davis — Blue in Green
- John Coltrane — Naima
- Chet Baker — Almost Blue

## Electronic / Deep Focus
- Jon Hopkins — Immunity (full album)
- Four Tet — Parallel Jalebi
- Aphex Twin — #3 (Selected Ambient Works)
- Brian Eno — Music for Airports

## Rules for the coding playlist
1. No lyrics (or lyrics in a language I don't understand)
2. No sudden volume changes
3. Long tracks preferred (5+ minutes)
4. Tempo between 60-120 BPM

```

---

## `20-docker-cheatsheet.md`

```markdown
---
tags: [devops, docker, reference]
date: 2025-01-05
---

# Docker Quick Reference

## Container lifecycle
```bash
docker run -d --name myapp -p 3000:3000 myimage:latest
docker stop myapp
docker start myapp
docker restart myapp
docker rm myapp          # must be stopped first
docker rm -f myapp       # force remove running container
```

## Images
```bash
docker build -t myapp:v1 .
docker images            # list all images
docker rmi myapp:v1      # remove image
docker pull postgres:16
docker push myregistry/myapp:v1
```

## Debugging
```bash
docker logs myapp -f --tail 100    # follow last 100 lines
docker exec -it myapp /bin/sh      # shell into container
docker inspect myapp               # detailed container info
docker stats                       # live resource usage
```

## Docker Compose
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=postgres://user:pass@db:5432/mydb
    depends_on:
      - db
  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=secret

volumes:
  pgdata:
```

## Common gotchas
- Container filesystem is ephemeral — use volumes for persistent data
- `docker-compose up` doesn't rebuild images. Use `--build` flag.
- Port mapping is `host:container`. `3000:80` means host port 3000 → container port 80
- Use `.dockerignore` to exclude `node_modules`, `.git`, etc. from build context

```

---

## `21-reuniao-planejamento.md`

```markdown
---
tags: [reunião, planejamento, produto]
date: 2025-01-14
---

# Reunião de Planejamento — Q1 2025

## Participantes
Ana (Produto), Diego (Tech Lead), Jorge (Design), Carla (Dados)

## Prioridades do trimestre
1. **Redesign do app mobile** — principal aposta do quarter, expectativa de aumentar retenção em 15%
2. **Dashboard de analytics** — demanda antiga dos clientes enterprise
3. **Migração do banco de dados** — PostgreSQL 14 → 16, necessário antes de escalar

## Capacidade do time
- 4 devs full-time + 1 estagiário
- Ana está dividida com outro projeto até fevereiro
- Lucas vai tirar férias na última semana de fevereiro

## Riscos identificados
- O redesign mobile depende de componentes novos no design system que ainda não existem
- A migração do banco precisa de uma janela de manutenção de 2h — difícil agendar em horário comercial
- Se o dashboard atrasar, comprometemos a apresentação pro cliente Votorantim

## Decisões
- Redesign mobile começa imediatamente com a fase de discovery
- Dashboard analytics será desenvolvido em paralelo por Diego + Sofia
- Migração do banco agendada para o último final de semana de janeiro
- Estagiário vai focar em melhorias de performance e corrigir bugs do backlog

```

---

## `22-anotacoes-terapia.md`

```markdown
---
tags: [pessoal, saúde-mental, terapia]
date: 2025-01-13
---

# Reflexões da Sessão — 13 de Janeiro

## O que conversamos
Falei sobre a sensação de estar sempre correndo atrás do tempo. No trabalho, as demandas parecem infinitas. Em casa, mal consigo relaxar porque fico pensando no que ficou pendente.

## Padrões que identifiquei
- Tenho dificuldade em dizer "não" — aceito mais responsabilidades do que consigo absorver
- Comparo muito meu progresso com o de colegas que estão em contextos completamente diferentes
- Quando estou estressado, meu primeiro impulso é trabalhar mais, não descansar

## O que a terapeuta sugeriu
- Praticar a técnica do "bom o suficiente" — nem tudo precisa ser perfeito
- Separar 30 minutos por dia que são intocáveis, só pra mim
- Escrever 3 coisas que deram certo no dia antes de dormir (diário de gratidão)
- Questionar o pensamento: "Se eu não fizer isso agora, o que realmente acontece?"

## Como me senti depois
Mais leve. Às vezes só verbalizar as coisas já ajuda a tirar o peso. Preciso lembrar que pedir ajuda não é fraqueza.

## Para a próxima sessão
- Tentar implementar os 30 minutos diários
- Observar os momentos em que digo "sim" automaticamente
- Trazer exemplos concretos de situações que me causaram ansiedade na semana

```

---

## `23-receita-feijoada.md`

```markdown
---
tags: [receita, culinária, brasileira]
date: 2025-01-09
---

# Feijoada Completa

## Ingredientes (6-8 pessoas)
- 500g feijão preto (demolhado de véspera)
- 300g costela de porco salgada
- 200g carne seca (charque)
- 200g linguiça calabresa
- 150g paio
- 100g bacon em cubos
- 1 pé de porco salgado (opcional, mas dá sabor)
- 4 dentes de alho picados
- 2 folhas de louro
- 1 cebola grande picada
- Sal e pimenta-do-reino a gosto

## Preparo
1. **Na véspera**: demolhar o feijão em água fria. As carnes salgadas devem dessalgar em água separada (trocar a água 2-3 vezes).
2. **De manhã**: cozinhar o feijão na panela de pressão com o louro por 30 minutos
3. Em uma panela grande, dourar o bacon até ficar crocante
4. Adicionar o alho e a cebola, refogar até dourar
5. Juntar as carnes cortadas em pedaços e selar bem
6. Adicionar o feijão cozido com caldo e as carnes
7. Cozinhar em fogo baixo por pelo menos 1 hora, mexendo de vez em quando
8. Retirar uma concha de feijão, amassar e devolver (engrossa o caldo)
9. Acertar o sal e a pimenta

## Acompanhamentos tradicionais
- Arroz branco soltinho
- Couve refogada com alho
- Farofa de bacon
- Laranja cortada em rodelas
- Vinagrete (tomate, cebola, pimentão, vinagre, azeite)
- Torresmo crocante

## Dicas
- A feijoada é sempre melhor no dia seguinte — o sabor apura
- Não jogar fora o caldo! Quanto mais grosso e escuro, melhor
- Se ficar muito salgada, adicionar mais água e um pouco de açúcar
- Combina perfeitamente com caipirinha de limão

```

---

## `24-diario-viagem-sp.md`

```markdown
---
tags: [viagem, diário, são-paulo]
date: 2025-01-12
---

# Final de Semana em São Paulo

## Sábado
Chegamos cedo no aeroporto de Congonhas. O Uber até a Vila Madalena foi rápido — hotel na Rua Aspicuelta, no meio dos bares e galerias.

### Beco do Batman
Impressionante a quantidade de grafites. Cada parede é uma obra de arte diferente. Tiramos muitas fotos. O bairro inteiro respira cultura — tem ateliê, loja de vinil, café artesanal em cada esquina.

### Almoço no Mercado Municipal
O famoso sanduíche de mortadela do Hocca Bar. Exagerado? Sim. Valeu a pena? Totalmente. Provamos também o pastel de bacalhau, que estava incrível. Compramos queijos e temperos no andar de baixo.

### Avenida Paulista
Caminhamos da FIESP até o MASP. A vista do mirante do Sesc Paulista é linda. A Paulista num sábado à tarde é outra experiência — artistas de rua, skatistas, famílias passeando.

## Domingo
Café da manhã no Padoca do Maní — pão na chapa perfeito e um cafézinho coado.

### Parque Ibirapuera
Corrida de manhã ao redor do lago. O parque tava lotado mas tem espaço pra todo mundo. Visitamos o MAC e a exposição temporária sobre arte digital brasileira.

### Liberdade
Almoço japonês no Aska — melhor lamen que já comi fora do Japão. O bairro tem uma energia especial, mistura de culturas oriental e brasileira. Compramos mochis de presente.

## Gastos
| Item | Valor |
|------|-------|
| Passagens aéreas | R$680 |
| Hotel (2 noites) | R$840 |
| Alimentação | R$520 |
| Uber/transporte | R$180 |
| Compras/lembranças | R$250 |
| **Total** | **R$2.470** |

```

---

## `25-estudos-sistema-distribuido.md`

```markdown
---
tags: [estudos, engenharia, sistemas-distribuídos]
date: 2025-01-08
---

# Notas de Estudo: Sistemas Distribuídos

## Teorema CAP
Em um sistema distribuído, é impossível garantir simultaneamente:
- **Consistency** (Consistência): Todos os nós veem os mesmos dados ao mesmo tempo
- **Availability** (Disponibilidade): Toda requisição recebe uma resposta (sem garantia de ser a mais recente)
- **Partition Tolerance** (Tolerância a Partições): O sistema continua funcionando mesmo com falhas de rede entre nós

Na prática, partições de rede são inevitáveis, então a escolha real é entre **CP** e **AP**.

## Padrões de Consistência

### Consistência Forte
Após uma escrita, qualquer leitura retorna o valor atualizado. Exemplo: banco de dados relacional com transações ACID.

### Consistência Eventual
O sistema garante que, se nenhuma nova escrita for feita, eventualmente todas as leituras retornarão o último valor escrito. Exemplo: DynamoDB, Cassandra.

### CRDT (Conflict-free Replicated Data Types)
Estruturas de dados que podem ser replicadas em múltiplos nós e resolvem conflitos automaticamente. Útil para edição colaborativa em tempo real.

## Padrões Arquiteturais

### Saga
Para transações que envolvem múltiplos serviços:
1. Cada serviço executa sua parte da transação
2. Se um passo falha, executa ações compensatórias nos passos anteriores
3. Duas abordagens: coreografia (eventos) ou orquestração (coordenador central)

### Event Sourcing
Em vez de armazenar o estado atual, armazena todos os eventos que levaram a esse estado. Vantagens:
- Histórico completo de mudanças
- Possibilidade de "rebobinar" para qualquer ponto no tempo
- Facilita auditoria e debugging

## Ferramentas que quero estudar
- [ ] Apache Kafka — streaming de eventos
- [ ] Redis Cluster — cache distribuído
- [ ] etcd — consenso distribuído (usado pelo Kubernetes)
- [ ] CockroachDB — SQL distribuído com consistência forte

```

---

## `26-1on1-com-lucas.md`

```markdown
---
tags: [1on1, pessoas, lucas]
date: 2025-01-14
---

# 1:1 com Lucas — 14 de Janeiro

## Como ele está?
Lucas está animado com o projeto de WebSockets mas frustrado com os testes flaky no CI. Disse que já perdeu quase um dia inteiro essa semana esperando builds passarem.

## Tópicos discutidos

### Carreira
- Lucas quer se especializar em infraestrutura e observabilidade
- Sugeri que ele monte uma proposta de "Observability Guild" — grupo de estudo interno
- Possibilidade de participar do KubeCon em novembro se tiver budget

### Projeto atual
- A implementação dos WebSockets está 70% completa
- Maior desafio: reconexão automática quando o servidor reinicia
- Vamos fazer pair programming na quinta pra resolver o caso de edge de múltiplas abas

### Feedback
- Dei feedback positivo sobre a tech talk dele na semana passada — o time adorou
- Pedi pra ele melhorar a documentação das decisões técnicas — muito conhecimento está só na cabeça dele

## Ações
- [ ] Lucas: criar proposta da Observability Guild até sexta
- [ ] Diego: verificar budget de conferências com o gestor
- [ ] Lucas: documentar a arquitetura de WebSockets no Confluence
- [ ] Diego: priorizar a correção dos testes flaky no próximo sprint

```

---

## `27-retrospectiva-pessoal.md`

```markdown
---
tags: [pessoal, reflexão, retrospectiva]
date: 2025-01-05
---

# Retrospectiva Pessoal — 2024

## O que deu certo
- Consegui a promoção pra pleno! Maior conquista profissional do ano.
- Comecei a fazer academia de forma consistente — 4x por semana desde março
- Li 8 livros (meta era 12, mas tá melhor que os 3 de 2023)
- A viagem pro Chile foi incrível — Atacama é outro mundo
- Economizei 25% da renda (meta era 30%, mas aceitável)

## O que não deu certo
- Não aprendi japonês como planejava — comecei e parei 3 vezes
- Saúde mental oscilou bastante no segundo semestre — trabalho pesou
- Cozinhei menos do que gostaria — delivery dominou nos últimos 3 meses
- Não mantive contato com amigos da faculdade como queria

## Aprendizados principais
1. **Consistência supera intensidade**: ir na academia 4x por semana rendeu mais que os períodos de ir todo dia e depois desistir
2. **Dinheiro não resolve estresse**: mesmo ganhando mais, o que resolveu foi terapia e ajustar limites no trabalho
3. **Dizer não é uma habilidade**: aprendi a recusar projetos que não faziam sentido pro meu crescimento
4. **Saúde vem primeiro**: quando comecei a priorizar sono e exercício, tudo melhorou — foco, humor, produtividade

## Gratidão
- Minha família pelo apoio incondicional
- Maria e Lucas por serem colegas incríveis
- Minha terapeuta por me ajudar a ver as coisas com clareza
- A comunidade open source — aprender em público mudou minha carreira

```

---

## `28-organizacao-mudanca.md`

```markdown
---
tags: [pessoal, casa, organização]
date: 2025-01-11
---

# Planejamento da Mudança — Fevereiro

## Novo apartamento
- Bairro: Vila Mariana
- 65m², 2 quartos, 1 vaga
- Aluguel: R$3.200/mês + R$450 condomínio
- Perto do metrô Ana Rosa (5 min caminhando)

## Lista de tarefas
- [x] Assinar contrato com imobiliária
- [x] Agendar vistoria do apartamento atual
- [ ] Contratar empresa de mudança (pegar 3 orçamentos)
- [ ] Transferir conta de luz e internet
- [ ] Atualizar endereço no banco, trabalho e correios
- [ ] Comprar: cortinas, luminária pro escritório, organizadores
- [ ] Montar o escritório (mesa, cadeira, monitor, iluminação)

## Coisas pra comprar pro AP novo
| Item | Estimativa | Prioridade |
|------|-----------|------------|
| Cortina blackout (quarto) | R$350 | Alta |
| Luminária de mesa | R$200 | Alta |
| Organizador de cabos | R$80 | Média |
| Prateleira flutuante | R$150 | Média |
| Tapete sala | R$400 | Baixa |
| Plantas | R$200 | Baixa |

## Cronograma
- **Semana 1 (1-7 fev)**: Embalar caixas, se desfazer do que não precisa
- **Semana 2 (8-14 fev)**: Mudança no sábado dia 8, montar móveis essenciais
- **Semana 3 (15-21 fev)**: Organizar armários, montar escritório
- **Semana 4 (22-28 fev)**: Ajustes finais, decoração

## Orçamento total da mudança
- Mudança: ~R$1.500
- Compras casa: ~R$1.400
- Depósito caução: R$6.400 (2 meses)
- **Total: ~R$9.300**

```

---

## `README.md`

```markdown
# Search examples

Twenty-eight short notes on unrelated topics (standups, recipes, travel,
therapy, Rust, Docker), in English and Portuguese. They give the three
search modes something to rank: text search finds exact words, semantic
search finds paraphrases and the other language, and hybrid mixes both.
There are no queries in these files; type them in the search panel.

## Inside a large vault

Search covers the whole vault, so results from your own notes appear next
to these. In **text** mode, add `path:search-types` to keep only this
folder:

- `carbonara path:search-types` finds `06-recipe-carbonara.md`.
- `sprint tag:retro path:search-types` combines a tag and the folder.

**Semantic** and **hybrid** modes ignore `path:` (and `tag:`) and always
rank the whole vault. Results from this folder are the ones whose path
contains `search-types/`; try `how to avoid burning out at work` or
`receita brasileira com feijão` and look for `17-burnout-prevention.md` or
`23-receita-feijoada.md` among your own notes. Semantic search returns at
most 20 results, so they show up only if they rank in the top 20.

See [Search and navigation](../../documentation/06-search-and-navigation.md)
for the operators and how each mode works.

```


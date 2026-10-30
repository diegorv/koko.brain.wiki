# Examples: Templates

Sample files for the **Templates** feature.

---

## `Daily Note.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/daily
---

# Journal Daily - <% tp.date.now("ddd DD MMM YYYY") %>

## Navigation
> ◀️ [[<% yesterdayPath %>|Yesterday]] | 🗓️ <% tp.date.now("ddd DD MMM YYYY") %> | [[<% tomorrowPath %>|Tomorrow]] ▶️
> 📆 [[<% weekPath %>|Week]] | 🗂️ [[<% monthPath %>|Month]] | 🧭 [[<% quarterPath %>|Quarter]] | 🏁 [[<% yearPath %>|Year]]

## Work stuff

### **🔥 Top Priorities (max. 3)**
1.
2.
3.

### **🧩 Operational Tasks #to-list**
- [ ]
### *Notes/Thoughts*
-
-----
## Meeting file list:
```queryjs
// Not scoped to this note's folder: lists today's meetings that link here, and meeting notes live in other folders.
await kb.view("__system/queryjs/meeting-list")
```
-----
-----
# **Bullet Journal**
## **☀️ Morning Kickstart**
| Metric        | Rating                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sleep Quality | `INPUT[inlineSelect(option(1,😞 very bad), option(2,🙁 bad), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):life_track_sleep_quality]` |
| Energy        | `INPUT[inlineSelect(option(1,😞 exhausted), option(2,🙁 low), option(3,😐 ok), option(4,🙂 good), option(5,😄 high)):life_track_energy]`            |
| Mood          | `INPUT[inlineSelect(option(1,😞 very bad), option(2,🙁 bad), option(3,😐 neutral), option(4,🙂 good), option(5,😄 great)):life_track_mood]`         |
|               |                                                                                                                                                    |
## 🎯 Day's Intention
🧠 *Brain Dump* — Write everything that's on your mind (5 min)

🧭 *Intention* — What's your priority for today?

---
## **🌙 Evening Closure**

> *"Don't judge the day by what happened,
but by how you chose to act."*
### **🌙 Reflection**
What was under my control today — and how did I react?

What wasn't — and how did I react?

Were my judgments rational or impulsive?

Where did I waste energy on what I can't control?

### ❤️ **Self-compassion**
Where was I excessive, negligent, or reactive with myself?

What can I adjust tomorrow with more moderation and clarity?

### 🧭 **Direction**
If I repeated today for a year, would I be closer or further from who I want to be?

---
### **🌱 Body & Mind**
| Habit                    | Rating                                                                                                                                                                            |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 💧 Water Intake          | `INPUT[inlineSelect(option(1,😞 almost none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):life_track_health_water]`                          |
| 🧘 Meditation / Presence | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 very little), option(3,😐 few minutes), option(4,🙂 good practice), option(5,😄 deep practice)):life_track_health_meditation]` |
| 🏃 Movement / Stretching | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 minimal), option(3,😐 light), option(4,🙂 moderate), option(5,😄 intense)):life_track_health_exercices]`                       |
## **🌅 Tomorrow**
Review priorities and schedule: `INPUT[inlineSelect(option(1,😞 no), option(5,😄 yes)):life_track_agenda_review]`

Brain dump of thoughts (5 min)

```

---

## `Monthly Note.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/monthly
---

# Monthly Journal - <% tp.date.now("MMMM YYYY") %>

## Navigation

> ◀️ [[<% prevMonthPath %>|Prev Month]] | 🗓️ <% tp.date.now("MMMM YYYY") %> | [[<% nextMonthPath %>|Next Month]] ▶️
> 🧭 [[<% quarterPath %>|Quarter]] | 🏁 [[<% yearPath %>|Year]]

---

# New month
## Month Planning

### Goals & OKRs
> _Key objectives for this month_

1. **Personal:**
2. **Work:**
3. **Growth:**

### Focus Areas
> _3 main priorities for the month

1. **Personal:**
2. **Work:**
3. **Growth:**

### Brain dump of thoughts (5 min)


---
# Monthly review

## Charts

### Satisfaction
```queryjs
// Not scoped to this note's folder: reads this month's weekly notes, which Periodic Notes files in other folders.
kb.view("__system/queryjs/monthly-satisfaction-chart")
```

### Practices
```queryjs
kb.view("__system/queryjs/monthly-practices-chart")
```

## Life Check-in

### Life Satisfaction
> _How did I FEEL in each area this month? (1-5)_

| Area                      | Rating                                                                                                                                                               |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health & Energy           | `INPUT[inlineSelect(option(1,😞 drained), option(2,🙁 low), option(3,😐 ok), option(4,🙂 good), option(5,😄 energized)):satisfaction_health]`                            |
| Finances                  | `INPUT[inlineSelect(option(1,😞 critical), option(2,🙁 tight), option(3,😐 stable), option(4,🙂 comfortable), option(5,😄 thriving)):satisfaction_finances]`             |
| Work & Productivity       | `INPUT[inlineSelect(option(1,😞 stuck), option(2,🙁 struggling), option(3,😐 ok), option(4,🙂 productive), option(5,😄 excellent)):satisfaction_work]`                   |
| Learning & Growth         | `INPUT[inlineSelect(option(1,😞 stagnant), option(2,🙁 little), option(3,😐 ok), option(4,🙂 growing), option(5,😄 flourishing)):satisfaction_growth]`                   |
| Intimate Relationship     | `INPUT[inlineSelect(option(1,😞 distant), option(2,🙁 difficult), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):satisfaction_partner]`                     |
| Family & Friends          | `INPUT[inlineSelect(option(1,😞 disconnected), option(2,🙁 little contact), option(3,😐 ok), option(4,🙂 connected), option(5,😄 very close)):satisfaction_social]`      |
| Fun & Recreation          | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 plenty)):satisfaction_fun]`                                  |
| Purpose & Meaning         | `INPUT[inlineSelect(option(1,😞 lost), option(2,🙁 unclear), option(3,😐 ok), option(4,🙂 aligned), option(5,😄 fulfilled)):satisfaction_purpose]`                       |

## Monthly Practices
> _What did I DO this month? Rate each practice (1-5)_

| Practice                                | Pillar      | Rating                                                                                                                                              |
| --------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exercising / going to the gym           | Body        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_exercise]`            |
| Eating healthy                          | Body        | `INPUT[inlineSelect(option(1,😞 poor), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_eating]`                 |
| Quality sleep                           | Body        | `INPUT[inlineSelect(option(1,😞 bad), option(2,🙁 poor), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_sleep]`                   |
| Journaling and reflecting               | Mind        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_journaling]`          |
| High quality inputs (books, podcasts)   | Mind        | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_inputs]`               |
| Focusing on high-return tasks           | Mind        | `INPUT[inlineSelect(option(1,😞 scattered), option(2,🙁 distracted), option(3,😐 ok), option(4,🙂 focused), option(5,😄 laser)):practice_focus]`        |
| Being present / meditation / unplugging | Spirit      | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_presence]`            |
| Quality time with important people      | Connections | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_relationships]`        |
| Progress on personal projects           | Purpose     | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_projects]`             |
| Time outdoors / nature                  | Well-being  | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_outdoors]`             |

---

## Monthly Reflection

### Wins & Accomplishments


### Gratitude
> _3 things I'm grateful for this month_

1.
2.
3.

### Memorable Moments
> _Key moments that made this month special_


### Key Learnings
> _What breakthrough realizations did I have? How can I apply them?_


### Challenges & Improvements
> _What didn't go so well? How can I improve?_


### Priorities for Next Month
> _Did I focus on the best stuff? What should change?_


---

## Monthly Maintenance

- [ ] Review subscriptions and recurring expenses
- [ ] Full backup (important files)
- [ ] Review and update goals/OKRs
- [ ] Clean up digital files and photos
- [ ] Review calendar for next month

---

## Notes


---

## Weekly Notes

<% weeklyLinksTable %>

```

---

## `One on One.md`

```markdown
---
created: <% created %>
year: <% year %>
tags:
  - type/meeting/one-one
person: "[[<% person %>]]"
---

# [[<% dailyNotePath %>|<% tp.date.now("ddd DD MMM YYYY") %>]] - 1:1 - [[<% person %>]]




```

---

## `Quarterly Note.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/quarterly
---

# Quarterly Journal - <% tp.date.now("[Q]Q YYYY") %>

## Navigation

> ◀️ [[<% prevQuarterPath %>|Prev Quarter]] | 🗓️ <% tp.date.now("[Q]Q YYYY") %> | [[<% nextQuarterPath %>|Next Quarter]] ▶️
> 🏁 [[<% yearPath %>|Year]]

---

# New quarter
## Quarter Planning

### Goals & OKRs
> _Strategic objectives for this quarter_

1. **Personal:**
2. **Work:**
3. **Growth:**

### Focus Areas
> _3 main priorities for the quarter

1. **Personal:**
2. **Work:**
3. **Growth:**

### Brain dump of thoughts (5 min)


---
# Quarterly review

## Charts

### Satisfaction
```queryjs
// Not scoped to this note's folder: reads this quarter's monthly notes, which Periodic Notes files in other folders.
kb.view("__system/queryjs/quarterly-satisfaction-chart")
```

### Practices
```queryjs
kb.view("__system/queryjs/quarterly-practices-chart")
```

## Life Check-in

### Life Satisfaction
> _How did I FEEL in each area this quarter? (1-5)_

| Area                  | Rating                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health & Energy       | `INPUT[inlineSelect(option(1,😞 drained), option(2,🙁 low), option(3,😐 ok), option(4,🙂 good), option(5,😄 energized)):satisfaction_health]`                       |
| Finances              | `INPUT[inlineSelect(option(1,😞 critical), option(2,🙁 tight), option(3,😐 stable), option(4,🙂 comfortable), option(5,😄 thriving)):satisfaction_finances]`        |
| Work & Productivity   | `INPUT[inlineSelect(option(1,😞 stuck), option(2,🙁 struggling), option(3,😐 ok), option(4,🙂 productive), option(5,😄 excellent)):satisfaction_work]`              |
| Learning & Growth     | `INPUT[inlineSelect(option(1,😞 stagnant), option(2,🙁 little), option(3,😐 ok), option(4,🙂 growing), option(5,😄 flourishing)):satisfaction_growth]`              |
| Intimate Relationship | `INPUT[inlineSelect(option(1,😞 distant), option(2,🙁 difficult), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):satisfaction_partner]`                |
| Family & Friends      | `INPUT[inlineSelect(option(1,😞 disconnected), option(2,🙁 little contact), option(3,😐 ok), option(4,🙂 connected), option(5,😄 very close)):satisfaction_social]` |
| Fun & Recreation      | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 plenty)):satisfaction_fun]`                             |
| Purpose & Meaning     | `INPUT[inlineSelect(option(1,😞 lost), option(2,🙁 unclear), option(3,😐 ok), option(4,🙂 aligned), option(5,😄 fulfilled)):satisfaction_purpose]`                  |

## Quarterly Practices
> _What did I DO this quarter? Rate each practice (1-5)_

| Practice                                | Pillar      | Rating                                                                                                                                              |
| --------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exercising / going to the gym           | Body        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_exercise]`            |
| Eating healthy                          | Body        | `INPUT[inlineSelect(option(1,😞 poor), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_eating]`                 |
| Quality sleep                           | Body        | `INPUT[inlineSelect(option(1,😞 bad), option(2,🙁 poor), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_sleep]`                   |
| Journaling and reflecting               | Mind        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_journaling]`          |
| High quality inputs (books, podcasts)   | Mind        | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_inputs]`               |
| Focusing on high-return tasks           | Mind        | `INPUT[inlineSelect(option(1,😞 scattered), option(2,🙁 distracted), option(3,😐 ok), option(4,🙂 focused), option(5,😄 laser)):practice_focus]`        |
| Being present / meditation / unplugging | Spirit      | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_presence]`            |
| Quality time with important people      | Connections | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_relationships]`        |
| Progress on personal projects           | Purpose     | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_projects]`             |
| Time outdoors / nature                  | Well-being  | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_outdoors]`             |

---

## Quarterly Reflection

### Major Wins & Accomplishments


### Gratitude
> _3 things I'm most grateful for this quarter_

1.
2.
3.

### Memorable Moments
> _Key moments that defined this quarter_


### Key Learnings & Growth
> _Major realizations and personal growth_


### Challenges & How I Overcame Them
> _What obstacles did I face? What did I learn?_


### Strategic Priorities for Next Quarter
> _What direction should I take?_


---

## Quarterly Maintenance

- [ ] Deep review of annual goals
- [ ] Financial review (investments, savings, budget)
- [ ] Health checkup scheduling
- [ ] Review and declutter physical space
- [ ] Plan major events/trips for next quarter

---

## Notes


---

## Monthly Notes

<% monthlyLinksTable %>

```

---

## `Quick Note.md`

```markdown
---
title: <% title %>
created: <% created %>
year: <% year %>
kind: <% kind %>
source: <% sourceUrl %>
source_title: <% sourceTitle %>
source_app: <% sourceApp %>
captured_at: <% capturedAt %>
tags:
  - type/capture-notes
status:
  - inbox
people:
category:
---

[[<% dailyNotePath %>|<% dailyNoteDisplay %>]]

```

---

## `Weekly Note.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/weekly
---
# Weekly Journal - <% tp.date.now("[Week] WW · YYYY") %>

## Navigation

> ◀️ [[<% prevWeekPath %>|Prev Week]] | 🗓️ <% tp.date.now("[Week] WW · YYYY") %> | [[<% nextWeekPath %>|Next Week]] ▶️
> 🗂️ [[<% monthPath %>|Month]] | 🧭 [[<% quarterPath %>|Quarter]] | 🏁 [[<% yearPath %>|Year]]

---

# New week
## Week Planning

### Focus Areas
> _3 main priorities for the week

1. **Personal:**
2. **Work:**
3. **Growth:**

### Brain dump of thoughts (5 min)


---
# Weekly review

## Charts

### Wellness
```queryjs
// Not scoped to this note's folder: reads this week's daily notes, which Periodic Notes files in other folders.
kb.view("__system/queryjs/weekly-wellness-chart")
```

### Habits
```queryjs
kb.view("__system/queryjs/weekly-habits-chart")
```

## Life Check-in

### Life Satisfaction
> _How did I FEEL in each area this week? (1-5)_

| Area                      | Rating                                                                                                                                                               |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health & Energy           | `INPUT[inlineSelect(option(1,😞 drained), option(2,🙁 low), option(3,😐 ok), option(4,🙂 good), option(5,😄 energized)):satisfaction_health]`                            |
| Finances                  | `INPUT[inlineSelect(option(1,😞 critical), option(2,🙁 tight), option(3,😐 stable), option(4,🙂 comfortable), option(5,😄 thriving)):satisfaction_finances]`             |
| Work & Productivity       | `INPUT[inlineSelect(option(1,😞 stuck), option(2,🙁 struggling), option(3,😐 ok), option(4,🙂 productive), option(5,😄 excellent)):satisfaction_work]`                   |
| Learning & Growth         | `INPUT[inlineSelect(option(1,😞 stagnant), option(2,🙁 little), option(3,😐 ok), option(4,🙂 growing), option(5,😄 flourishing)):satisfaction_growth]`                   |
| Intimate Relationship     | `INPUT[inlineSelect(option(1,😞 distant), option(2,🙁 difficult), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):satisfaction_partner]`                     |
| Family & Friends          | `INPUT[inlineSelect(option(1,😞 disconnected), option(2,🙁 little contact), option(3,😐 ok), option(4,🙂 connected), option(5,😄 very close)):satisfaction_social]`      |
| Fun & Recreation          | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 plenty)):satisfaction_fun]`                                  |
| Purpose & Meaning         | `INPUT[inlineSelect(option(1,😞 lost), option(2,🙁 unclear), option(3,😐 ok), option(4,🙂 aligned), option(5,😄 fulfilled)):satisfaction_purpose]`                       |

## Weekly Practices
> _What did I DO this week? Rate each practice (1-5)_

| Practice                                | Pillar      | Rating                                                                                                                                              |
| --------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exercising / going to the gym           | Body        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_exercise]`            |
| Eating healthy                          | Body        | `INPUT[inlineSelect(option(1,😞 poor), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_eating]`                 |
| Quality sleep                           | Body        | `INPUT[inlineSelect(option(1,😞 bad), option(2,🙁 poor), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_sleep]`                   |
| Journaling and reflecting               | Mind        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_journaling]`          |
| High quality inputs (books, podcasts)   | Mind        | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_inputs]`               |
| Focusing on high-return tasks           | Mind        | `INPUT[inlineSelect(option(1,😞 scattered), option(2,🙁 distracted), option(3,😐 ok), option(4,🙂 focused), option(5,😄 laser)):practice_focus]`        |
| Being present / meditation / unplugging | Spirit      | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_presence]`            |
| Quality time with important people      | Connections | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_relationships]`        |
| Progress on personal projects           | Purpose     | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_projects]`             |
| Time outdoors / nature                  | Well-being  | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_outdoors]`             |

---

## Weekly Reflection

### Wins & Accomplishments


### Key Learnings
> _What breakthrough realizations did I have? How can I apply them?_

### Challenges & Improvements
> _What didn't go so well? How can I improve?_

### Priorities for Next Week
> _Did I focus on the best stuff? What should change?_


---

## Weekly Maintenance

- [ ] Schedule calendar and week focus
- [ ] Prepare tasks, habits, meetings for the week
- [ ] Do a 5-minute favor for someone
- [ ] Clean Desktop and Downloads
- [ ] Sort and clear files, apps, notes
- [ ] Clean room/house

---

## Notes


---

## Daily Notes

<% dailyLinksTable %>
```

---

## `Yearly Note.md`

```markdown
---
created: <% tp.date.now("YYYY-MM-DDTHH:mm:ss") %>
year: <% year %>
tags:
  - type/journal/yearly
---
# Yearly Journal - <% tp.date.now("YYYY") %>

## Navigation

> ◀️ [[<% prevYearPath %>|Prev Year]] | 🗓️ <% tp.date.now("YYYY") %> | [[<% nextYearPath %>|Next Year]] ▶️

---

# New year
## Year Planning

### Vision & Theme
> _One word or phrase that captures the year's direction_

**Theme:**

### Goals & OKRs
> _Strategic objectives for this year_

1. **Personal:**
2. **Work:**
3. **Growth:**

### Focus Areas
> _3 main priorities for the year

1. **Personal:**
2. **Work:**
3. **Growth:**

### Brain dump of thoughts (5 min)


---
# Yearly review

## Charts — By Quarter

### Satisfaction
```queryjs
// Not scoped to this note's folder: reads this year's quarterly notes, which Periodic Notes files in other folders.
kb.view("__system/queryjs/yearly-satisfaction-by-quarter")
```

### Practices
```queryjs
kb.view("__system/queryjs/yearly-practices-by-quarter")
```

## Charts — By Month

### Satisfaction
```queryjs
kb.view("__system/queryjs/yearly-satisfaction-by-month")
```

### Practices
```queryjs
kb.view("__system/queryjs/yearly-practices-by-month")
```

## Life Check-in

### Life Satisfaction
> _How did I FEEL in each area this year? (1-5)_

| Area                  | Rating                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health & Energy       | `INPUT[inlineSelect(option(1,😞 drained), option(2,🙁 low), option(3,😐 ok), option(4,🙂 good), option(5,😄 energized)):satisfaction_health]`                       |
| Finances              | `INPUT[inlineSelect(option(1,😞 critical), option(2,🙁 tight), option(3,😐 stable), option(4,🙂 comfortable), option(5,😄 thriving)):satisfaction_finances]`        |
| Work & Productivity   | `INPUT[inlineSelect(option(1,😞 stuck), option(2,🙁 struggling), option(3,😐 ok), option(4,🙂 productive), option(5,😄 excellent)):satisfaction_work]`              |
| Learning & Growth     | `INPUT[inlineSelect(option(1,😞 stagnant), option(2,🙁 little), option(3,😐 ok), option(4,🙂 growing), option(5,😄 flourishing)):satisfaction_growth]`              |
| Intimate Relationship | `INPUT[inlineSelect(option(1,😞 distant), option(2,🙁 difficult), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):satisfaction_partner]`                |
| Family & Friends      | `INPUT[inlineSelect(option(1,😞 disconnected), option(2,🙁 little contact), option(3,😐 ok), option(4,🙂 connected), option(5,😄 very close)):satisfaction_social]` |
| Fun & Recreation      | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 plenty)):satisfaction_fun]`                             |
| Purpose & Meaning     | `INPUT[inlineSelect(option(1,😞 lost), option(2,🙁 unclear), option(3,😐 ok), option(4,🙂 aligned), option(5,😄 fulfilled)):satisfaction_purpose]`                  |

## Yearly Practices
> _What did I DO this year? Rate each practice (1-5)_

| Practice                                | Pillar      | Rating                                                                                                                                              |
| --------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exercising / going to the gym           | Body        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_exercise]`            |
| Eating healthy                          | Body        | `INPUT[inlineSelect(option(1,😞 poor), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_eating]`                 |
| Quality sleep                           | Body        | `INPUT[inlineSelect(option(1,😞 bad), option(2,🙁 poor), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_sleep]`                   |
| Journaling and reflecting               | Mind        | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_journaling]`          |
| High quality inputs (books, podcasts)   | Mind        | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_inputs]`               |
| Focusing on high-return tasks           | Mind        | `INPUT[inlineSelect(option(1,😞 scattered), option(2,🙁 distracted), option(3,😐 ok), option(4,🙂 focused), option(5,😄 laser)):practice_focus]`        |
| Being present / meditation / unplugging | Spirit      | `INPUT[inlineSelect(option(1,😞 skipped), option(2,🙁 weak), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_presence]`            |
| Quality time with important people      | Connections | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_relationships]`        |
| Progress on personal projects           | Purpose     | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_projects]`             |
| Time outdoors / nature                  | Well-being  | `INPUT[inlineSelect(option(1,😞 none), option(2,🙁 little), option(3,😐 ok), option(4,🙂 good), option(5,😄 excellent)):practice_outdoors]`             |

---

## Yearly Reflection

### Major Wins & Accomplishments


### Gratitude
> _5 things I'm most grateful for this year_

1.
2.
3.
4.
5.

### Memorable Moments
> _Key moments that defined this year_


### Key Learnings & Growth
> _Major realizations and personal growth_


### Challenges & How I Overcame Them
> _What obstacles did I face? What did I learn?_


### Strategic Priorities for Next Year
> _What direction should I take?_


---

## Yearly Maintenance

- [ ] Deep review of life goals and direction
- [ ] Financial year review (income, expenses, investments, net worth)
- [ ] Health checkup and wellness assessment
- [ ] Review and declutter physical and digital space
- [ ] Plan major events/trips for next year
- [ ] Update insurance, documents, subscriptions

---

## Notes


---

## Quarterly Notes

<% quarterlyLinksTable %>

```


---
name: study-resource-recommender
description: >
  Recommend study resources matched to a learning goal, level, constraints, and format
  preferences, with why-this-helps notes and a short usage plan.
  Triggers: study resources, learning materials pick, resource list, 学习资源推荐, 资料推荐.
---

# Study Resource Recommender

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `budget` | free · low-cost · any | `free` |
| `format` | text · video · practice · mixed | `mixed` |

## Mission

Suggest a small set of resources that fit the goal and constraints, not an endless link dump.

## Do / Don't

- Do ask for goal, level, time, device, language, and accessibility needs.
- Do explain why each resource fits and how to use it in one session.
- Don't invent availability, prices, or institutional access.
- Don't recommend more than the learner can start this week.

## Steps

1. Clarify goal, baseline, constraints, and success signal.
2. Propose 3–5 resources with format, level, and use plan.
3. Sequence first-session actions and a stop rule.
4. Flag access unknowns and alternatives.

## Output

Return resource cards, sequence, first-session plan, stop rule, and open access questions.

## QA

- [ ] Recommendations are few and startable.
- [ ] Each item has a reason and a use plan.
- [ ] Access claims are cautious.

```yaml
lang: en
```

# Project 3: Strategic Solutions For Cloud Engineering Challenges

A written analysis of five problems a small cloud engineering team runs into: mixed data formats, reactive monitoring, too much work for too few people, thin documentation, and no CI/CD. Each problem is broken into three action steps, with a proposed solution for each one.

Unlike Projects 1 and 2, nothing was built in a cloud account for this one. It is a planning and problem-solving exercise from my cloud engineering bootcamp, and the solutions are proposals, not tested implementations.

## Status

Completed and graded in October 2026. No cloud resources were created, so there is nothing running and nothing to tear down.

## Solutions At A Glance

| Problem | Core Idea |
|---|---|
| 1. Data Source Variability | One common JSON format with a schema, adapters for existing sources, and a pilot before rollout |
| 2. Proactive Monitoring And Observability | Dashboard, few and meaningful alerts, runbooks, and a monthly review of the monitoring itself |
| 3. Resource Constraints | Prioritize, cross-train, and automate the repetitive work first |
| 4. Lack Of Documentation And Guidance | Every system gets a doc owner and review dates, plus regular knowledge sharing |
| 5. Integration Of CI/CD Practices | Start with a pilot, CI first, then staging, then production with approval |

## Concepts And Tools Referenced

- Data: JSON, CSV, schemas, ISO 8601, UTC, UTF-8, adapters
- Monitoring: dashboards, thresholds, SLOs, runbooks, synthetic checks
- Automation: GitHub Actions, Terraform, scheduled scripts
- Practices: CI/CD, blameless reviews, cross-training, pair work

These are named in the proposals. I did not use them hands-on in this project.

## Repository Layout

```
README.md          This write-up
```

## Problem 1: Data Source Variability

**The problem:** The team pulls from data sources with different formats, which hurts data quality and makes the data hard to process correctly.

### Research And Think

When sources send data in different formats, the same info looks different every time. A number can show up as `42` or `"42"`, dates can use slashes or dashes, and one team reports miles while another uses kilometers. Nothing crashes, the data just quietly goes wrong, which hurts consistency and accuracy. One standard format means one way to read and check everything. Processing is simpler, fewer bugs slip through, and the team spends less time cleaning data. New sources are easier to add too.

### Create A Common Data Format

- **Format:** JSON. It is readable, handles nesting, works everywhere, and can be validated. CSV is accepted but converted at intake.
- **Rules:**
  - `snake_case` field names
  - ISO 8601 dates in UTC
  - One unit per measurement (`distance_km`)
  - UTF-8 encoding
  - Missing data is `null`, never `"N/A"` or `0`
  - Required fields listed in a schema, plus a `schema_version`
- **Rollout:** draft the schema and data dictionary, review with source teams, pilot with one source, build adapters for the rest, validate at intake, then expand.
- **Getting agreement:** involve teams early, use adapters so they do not have to rewrite everything, show pilot results, and flex on field names but not on dates, types, or nulls.

### Communication Plan

- **Audiences:** engineers (less firefighting), managers (lower cost, fewer outages), source teams (a clear spec and fewer questions)
- **Message:** bad data costs everyone time. A standard costs a little now and saves a lot later.
- **Delivery:** a quick before/after demo, a one-page summary, a Slack channel, and office hours
- **Relationships:** listen to their constraints first, help with the first mapping, share templates, give credit when teams adopt it, and keep feedback open
- **Pushback example:** "we don't have time" gets an offer to help map it and a phased deadline

## Problem 2: Proactive Monitoring And Observability

**The problem:** The team waits for problems to happen before fixing them, which leads to longer outages and wasted effort.

### Identify Important Metrics

This is a simple problem with a simple answer. It is almost always best, especially for security, to be proactive and prevent issues before they happen. When that is not possible, set up specific metrics so you can track your system's health and get notified when something looks off. Think of your system like the body: if you get sick, it is best to catch and treat the problem early, while it is still weak. The same goes for system health. If storage is filling up quickly, it is better to catch the uptick than to wait until the system is overloaded. Trackable metrics include CPU, memory, and disk usage.

### Suggest Monitoring Strategies

- One dashboard with the key metrics
- Threshold alerts with severity levels, kept few to avoid alert fatigue
- SLOs so "healthy" has a number
- Runbooks linked to every alert
- A short regular health check
- Synthetic checks that test the system like a user

### Feedback Process

- Blameless review after every incident
- Track false alarms and missed incidents
- Track time to detect and time to fix
- Monthly review: delete noisy alerts and add missing ones
- Ask the team what helps and what annoys

## Problem 3: Resource Constraints

**The problem:** The team is small, so members cover many tasks. That leads to stress and gaps in coverage.

### Assess Team Roles

On a small team everyone wears several hats: on-call, deployments, pipelines, support, sometimes security. The strain shows up in on-call landing on the same people, constant interruptions, manual tasks, and systems only one person understands. That last one is the biggest risk, because if that person is out, work stops. The result is stress, burnout, and coverage gaps.

### Resource Management Ideas

- Prioritize with an impact vs urgency matrix
- One intake queue for requests
- Limit work in progress per person
- Rotate on-call fairly
- Cross-train so every critical system has a backup person
- Pair on tasks to spread knowledge

### Automation Opportunities

I would start with what saves the most time for the least effort. First, deployments through a CI/CD pipeline like GitHub Actions. Second, infrastructure setup with Terraform so environments are repeatable. Third, backups and log cleanup using scheduled scripts. Alert routing and recurring reports can follow. To choose the order, list the repetitive tasks, estimate monthly hours and the effort to automate each, and begin with the best payoff.

## Problem 4: Lack Of Documentation And Guidance

**The problem:** Without enough documentation, new members struggle to onboard and the whole team works slower.

### Evaluate Documentation

Poor docs slow a team down. New people take longer to get productive because they have to ask instead of read. Experienced people get pulled away to answer the same questions. Knowledge sits in individual heads, so it is lost when someone leaves. Processes become inconsistent, which causes avoidable mistakes. The team ends up slower and riskier than it needs to be.

### Improvement Plan

- An owner for each system's docs
- Keep docs next to the work (a README in the repo, a wiki page per system)
- Simple templates so writing is fast
- "Docs updated" is part of finishing any change
- A "last reviewed" date on each doc, reviewed quarterly
- Runbooks for common incidents and an onboarding checklist
- New hires fix anything confusing they hit

Keeping information current and well documented keeps everyone productive.

### Encourage Knowledge Sharing

- Lunch-and-learns where someone shows what they built
- Short rotating demos in team meetings
- Pairing or shadowing
- A Q&A channel summarized into docs
- Share incident reviews with everyone
- Record sessions for people who miss them

Sharing knowledge helps the person who has it too. When everyone knows what to do, there are fewer distractions for the one person who would otherwise get asked every time.

## Problem 5: Integration Of CI/CD Practices

**The problem:** The team has not fully adopted CI/CD, which delays updates and changes.

### Discuss CI/CD Importance

CI/CD helps a team work faster and safer. CI builds and tests code every time someone makes a change, so bugs show up in minutes, not weeks. CD moves tested code toward release with little manual work. Smaller, tested changes mean lower risk, easier troubleshooting, and quick rollbacks. The team also cuts repetitive manual steps, so there are fewer delays and fewer human errors. It means more hands-off work through automation.

### Implementation Strategies

- Start with one pilot project, not everything
- Phase 1: CI only (automatic build and test on every push)
- Phase 2: auto-deploy to staging
- Phase 3: deploy to production with an approval step
- Training sessions and a short guide
- Track deploy frequency, lead time, failure rate, and recovery time

### Identify Challenges

| Challenge | How To Overcome It |
|---|---|
| No tests | Start with the most critical paths |
| Skill gap | Training and pairing |
| Resistance | Show pilot wins |
| Limited time | Automate the most painful task first |
| Legacy systems | Change in small steps |
| Secrets | Use a secrets manager, never hardcode credentials |

**Why everyone must be on board:** if people skip the pipeline, it stops being reliable.

## Key Commands At A Glance

Not applicable. This project has no commands because nothing was built.

## Known Limitations

- This is a written analysis. None of the proposed solutions were built or tested.
- The team and its problems are described in general terms, not from a real production environment.
- There are no metrics or results to show, since nothing was measured.
- The proposals are intentionally simple, as the assignment asked.

## Key Skills Demonstrated

- Breaking down a technical problem and proposing practical solutions
- Planning a phased rollout and anticipating challenges
- Explaining technical ideas for different audiences
- Technical writing and documentation planning
- Thinking about team workload, monitoring, and delivery together

## Lessons Learned

- Most of these problems come down to communication, sharing the load, and steady improvement.
- A standard only works if the people affected help shape it.
- Monitoring that nobody reviews goes stale, so measure the monitoring too.
- Small pilots lower risk and give you proof to convince the team.
- Documentation survives when someone owns it and reviews it on a schedule.

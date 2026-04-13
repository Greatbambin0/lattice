# Review Cadences (Monthly / Quarterly / Annual)

Extended review cycles beyond the weekly rhythm. Each higher cadence reads the output of the cadence below it -- never raw sources.

---

## Monthly Review (First-Friday Extension, +15 min)

**Trigger:** Session Start Step 7 detects first Friday of the month. OR user says "monthly review."

Runs AFTER the 13-step Friday flow completes. The weekly review must be a clean artifact before the monthly layer runs.

### Steps

1. Load last 4 weekly reviews from `Weekly Reviews/`
2. Aggregate: themes that persisted across weeks, commitments that aged, positioning scorecard trend (4 data points), wins pattern by category
3. Role score trends -- 4-week trajectory, flag any dimension with 2+ point dip over the month
4. Commitment velocity for the month -- net open / closed, aging patterns, reliability patterns by person
5. Monthly wins rollup (reference what Friday Step 11 generated)
6. Produce: `Monthly Reviews/YYYY-MM Monthly Review.md`
7. Update context files with month-level perspective (not just week-level)
8. Flag if end-of-quarter is approaching

**Graceful degradation:** If fewer than 4 weekly reviews exist, synthesize from what's available and note gaps.

### Output Structure

1. Executive Summary (3-5 lines)
2. Themes That Persisted
3. Positioning Scorecard Trend (4 weekly data points)
4. Role Score Trajectory (4 data points per dimension)
5. Wins Rollup (categorized, with proof points)
6. Commitment Health (velocity, aging, reliability patterns)
7. What Shifted (strategic changes this month vs last)
8. Next Month Setup (what's coming, what needs prep)

---

## Quarterly Review (Standalone Session, ~30 min)

**Trigger:** User says "quarterly review" OR Session Start flags end of quarter approaching.

### Steps

1. Load last 3 monthly reviews + relevant weekly reviews
2. Strategic recalibration -- are the Big Rocks still the right Big Rocks?
3. Positioning scorecard trajectory (12-13 weekly data points, 3 monthly summaries)
4. Domain knowledge gap audit -- what institutional knowledge was built? What gaps remain?
5. Career / strategic trajectory check against goals (Strategy Context)
6. Relationship map evolution -- stronger, cooler, new allies, lost connections
7. Framework / tool catalog -- what was built this quarter? What shipped?
8. Produce: `Quarterly Reviews/YYYY-QN Quarterly Review.md`

**Graceful degradation:** If fewer than 3 monthly reviews exist, synthesize from available weekly reviews.

### Output Structure

1. Quarter in Review (5 lines)
2. Strategic Trajectory (Big Rocks delivered vs planned)
3. Positioning Scorecard (quarterly trend)
4. Role Score Trajectory (13 data points per dimension)
5. Framework / Tool Catalog (everything built, with impact)
6. Relationship Map (changes in key relationships)
7. Strategic Position Check (vs goals)
8. Domain Knowledge Built
9. Next Quarter Setup

---

## Annual Review (Standalone Session, ~60 min)

**Trigger:** User says "annual review." Typically December or January.

### Steps

1. Load all 4 quarterly reviews + 12 monthly reviews
2. Full year wins packaged for performance review
3. Role score trajectory (52 data points per dimension)
4. Framework / tool catalog for the year
5. Position -- where the user was Jan 1 vs Dec 31
6. Biggest decisions and their outcomes (from Decision Journal)
7. Relationship evolution -- full stakeholder map changes
8. Comprehensive self-assessment across all life dimensions
9. Produce: `Quarterly Reviews/YYYY Annual Review.md`

### Output Structure

1. Year in Review (10 lines)
2. Full Year Wins (categorized, for performance review)
3. Role Score Trajectory (52 data points, trend analysis)
4. Framework Catalog (everything built)
5. Biggest Decisions and Outcomes
6. Strategic Position (Jan 1 vs Dec 31 vs goals)
7. Relationship Evolution
8. Domain Knowledge Built
9. Principles Accumulated (from Principles Log)
10. Next Year Setup

---

## Deconfliction Rules

- Monthly extends Friday. Quarterly and annual are standalone. Never stack all three.
- Each cadence reads the output of the cadence below it. Monthly reads weeklies. Quarterly reads monthlies. Annual reads quarterlies.
- When a quarterly falls in the same month as a monthly, run the monthly first.

Hello, so during my implementation I will be using GPT-6.3 Astra (low) for its reasoning capabilities and advanced code generation. Also, the fact that I do not have any strict token-connected restrictions had a big role :)
As of now main responsibilities of consisted of analyzing requirements and identifying ambiguities, challenging my business assumptions and design decisions.
Watch out for the AI responses, quite a lot of text.

<details>
<summary><strong>Prompt #1 - Requirements Analysis</strong></summary>

I am implementing a small Java library for a Live Football
World Cup Scoreboard as part of a coding exercise.

I want to approach this task using Test-Driven Development,
Clean Code principles and simple, maintainable design. Keep in mind that the code you write should be easily extensible, and consider its scalability

Please analyze the following requirements and identify:

- Explicit functional requirements
- Ambiguous or missing requirements
- Business rules that need clarification
- Potential edge cases
- Questions that would normally be discussed with a product owner

Do not propose an implementation or generate any code yet.
Focus exclusively on understanding the business requirements.

Core Operations (Required)
1. Start a new match
2. Update the score
3. Finish a match
4. Get a summary of matches in progress
   Return the matches in progress ordered by:
   • Total score (descending)
   • If tied → most recently started match first
5. Add exactly one additional operation of your choice
   Add one feature of your own choice to the scoreboard. Include documentation in the README.md
   explaining your feature and why you chose it. Please ensure that there is a distinct git commit that
   introduces the feature.

Example Scenario
If the following matches are started in the specified order and updated with these scores:
• Mexico 0 – Canada 5
• Spain 10 – Brazil 2
• Germany 2 – France 2
• Uruguay 6 – Italy 6
• Argentina 3 – Australia 1

Expected summary ordering:
• Uruguay 6 – Italy 6
• Spain 10 – Brazil 2
• Mexico 0 – Canada 5
• Argentina 3 – Australia 1
• Germany 2 – France 2
<details>
<summary><strong>Prompt #1 - AI response</strong></summary>

# Live Football World Cup Scoreboard — Requirements Analysis

The requirements define the core functionality of the scoreboard and its ordering rules. However, several business decisions remain unspecified, particularly around match identification, validation, lifecycle, and error handling.

For a TDD approach, it is important to distinguish between **explicit requirements, inferred requirements, and assumptions that require confirmation**.

## 1. Explicit functional requirements

### FR-01 — Start a new match

- The scoreboard must allow a new football match to be started.
- A started match must be considered in progress.
- Multiple matches can be in progress simultaneously.
- The order in which matches are started must be reflected in the summary ordering when total scores are equal.

### FR-02 — Update the score

- The scoreboard must allow the score of a match to be updated.
- Each participating team has an individual score.
- The scoreboard must reflect updated scores in subsequent summaries.
- Scores greater than nine must be supported, as demonstrated by the example.

### FR-03 — Finish a match

- The scoreboard must allow a match to be finished.
- A finished match must no longer appear in the summary of matches in progress.

### FR-04 — Get a summary of matches in progress

The scoreboard must return all matches currently in progress, ordered according to the following rules.

| Priority | Ordering criterion | Direction |
|---|---|---|
| 1 | Total score | Descending |
| 2 | Match start order | Most recently started first |

The total score is the sum of both teams' scores, as demonstrated by the example.

The ordering must reflect the current scores of the matches.

### FR-05 — Additional operation

- Exactly one additional operation must be introduced.
- The choice of operation is left to the developer.
- The feature must be documented in `README.md`.
- The documentation must explain what the feature does and why it was chosen.
- The feature must be introduced in a distinct Git commit.

The documentation and Git commit requirements are delivery requirements rather than scoreboard business behavior.

---

## 2. Analysis of the example scenario

The provided example establishes several important business rules.

| Start order | Match | Score | Total score | Expected position |
|---:|---|---|---:|---:|
| 1 | Mexico – Canada | 0–5 | 5 | 3 |
| 2 | Spain – Brazil | 10–2 | 12 | 2 |
| 3 | Germany – France | 2–2 | 4 | 5 |
| 4 | Uruguay – Italy | 6–6 | 12 | 1 |
| 5 | Argentina – Australia | 3–1 | 4 | 4 |

### Business rules confirmed by the example

- Uruguay – Italy precedes Spain – Brazil because both have a total score of 12, but Uruguay – Italy started later.
- Argentina – Australia precedes Germany – France because both have a total score of 4, but Argentina – Australia started later.
- Mexico – Canada precedes Argentina – Australia despite starting earlier because its total score is higher.
- Draws are permitted.
- A team can have zero goals.
- Double-digit scores are permitted.
- Goal difference does not determine the ordering.
- The score of an individual team does not determine the ordering.

### Business rules not confirmed by the example

- Whether matches start at 0–0.
- Whether scores can decrease.
- Whether duplicate matches are permitted.
- Whether a team can participate in multiple simultaneous matches.
- How invalid operations should be handled.
- Whether finished matches are retained.
- Whether match start order must remain distinguishable when matches start simultaneously.

---

## 3. Ambiguous or missing requirements

### 3.1. Starting a match

| ID | Ambiguity | Why it matters |
|---|---|---|
| A-01 | What is the initial score? | Determines the state of a newly started match. |
| A-02 | Does a match always consist of exactly two teams? | Defines what constitutes a valid match. |
| A-03 | Are home and away teams distinguished? | Affects match identity and score interpretation. |
| A-04 | Can a team play against itself? | Determines participant validation rules. |
| A-05 | Can the same match be started twice? | Determines duplicate match behavior. |
| A-06 | Can a team participate in multiple active matches? | Determines exclusivity rules. |
| A-07 | Can previously finished teams play each other again? | Determines rematch behavior. |
| A-08 | Can a match be added after it has already started in reality? | Determines whether non-zero initial scores are permitted. |

### 3.2. Team identification and validation

The requirements use country names, but do not define what constitutes a valid team.

| ID | Ambiguity |
|---|---|
| A-09 | Can a team name be null, empty, or contain only whitespace? |
| A-10 | Are team names case-sensitive? |
| A-11 | Should leading and trailing whitespace be significant? |
| A-12 | Are special characters, accents, and non-Latin characters permitted? |
| A-13 | Must teams belong to an official list of World Cup participants? |
| A-14 | Is there a maximum team name length? |
| A-15 | Are alternative names for the same country considered equivalent? |

For example, it is unclear whether the following names represent the same team:

- `Mexico`
- `MEXICO`
- `mexico`
- ` Mexico `
- `México`

This decision affects duplicate detection, match identification, and team participation rules.

### 3.3. Match identification

The requirements do not specify how a particular match is identified when updating or finishing it.

Questions include:

- Is a match uniquely identified by its participating teams?
- Does the order of the teams matter?
- Are Mexico – Canada and Canada – Mexico considered the same match?
- Can multiple matches between the same teams exist simultaneously?
- Can a finished match be distinguished from a subsequent rematch?
- Does competition stage or tournament identity affect match identity?

This is one of the most important unresolved areas because multiple operations depend on a clear definition of match identity.

### 3.4. Updating the score

| ID | Ambiguity | Example |
|---|---|---|
| A-16 | Are updates absolute scores or increments? | Updating 2–1 with 3–2 results in 3–2 or 5–3? |
| A-17 | Can a score decrease? | 2–1 → 1–1 after a disallowed goal |
| A-18 | Can scores be negative? | −1–0 |
| A-19 | Must scores be whole numbers? | 1.5–2 |
| A-20 | Is there a maximum permitted score? | 100–100 |
| A-21 | Can both teams' scores change in one update? | 1–0 → 3–2 |
| A-22 | Can the same score be submitted repeatedly? | 2–1 → 2–1 |
| A-23 | Can a nonexistent match be updated? | Updating a match that was never started |
| A-24 | Can a finished match be updated? | Correcting a result after full time |
| A-25 | Should outdated score updates be accepted? | An older score arrives after a newer one |

The distinction between absolute scores and incremental updates is particularly important because it fundamentally changes the meaning of the operation.

### 3.5. Finishing a match

| ID | Ambiguity |
|---|---|
| A-26 | What happens when a nonexistent match is finished? |
| A-27 | What happens when an already finished match is finished again? |
| A-28 | Are finished matches permanently removed or retained as historical results? |
| A-29 | Can a match finish with a 0–0 score? |
| A-30 | Can a match finish in a draw? |
| A-31 | Can a match be finished immediately after starting? |
| A-32 | Can a finished match be reopened? |
| A-33 | Does finishing a match require submitting its final score? |
| A-34 | How should abandoned, suspended, or postponed matches be treated? |

The requirements establish that finished matches disappear from the active summary. Their subsequent lifecycle remains unspecified.

### 3.6. Getting the summary

| ID | Ambiguity |
|---|---|
| A-35 | What should be returned when there are no matches in progress? |
| A-36 | What information must each summary entry contain? |
| A-37 | Is the example's textual formatting mandatory? |
| A-38 | How is start order determined when two matches start simultaneously? |
| A-39 | Does a previously obtained summary reflect later changes? |
| A-40 | Can consumers modify the scoreboard through a returned summary? |
| A-41 | Should repeated summary requests return identical results when nothing has changed? |
| A-42 | Should matches with a score of 0–0 appear in the summary? |

The ordering criteria are clearly specified. The expected behavior of the summary as a result is less clearly defined.

### 3.7. Additional operation

The additional feature introduces its own scope questions:

- Must it operate exclusively on matches in progress?
- Can it introduce historical match information?
- Must it modify the scoreboard, or can it be informational?
- Can it introduce new match states?
- Can it change the behavior of existing operations?
- What qualifies as exactly one additional operation?
- Are there any restrictions on the complexity or scope of the feature?

Feature selection should be treated as a separate requirements decision. No additional operation is proposed at this stage.

---

## 4. Business rules that need clarification

The following are candidate business rules that may appear natural in a football scoreboard domain but are not explicitly established by the exercise.

**They should not yet be treated as accepted requirements.**

| ID | Candidate business rule | Status |
|---|---|---|
| BR-01 | Every new match starts at 0–0. | Unconfirmed |
| BR-02 | A match consists of two distinct teams. | Unconfirmed |
| BR-03 | Every team must have a valid, non-blank name. | Unconfirmed |
| BR-04 | A team can participate in only one active match at a time. | Unconfirmed |
| BR-05 | The same match cannot be started twice while active. | Unconfirmed |
| BR-06 | Scores must be non-negative whole numbers. | Unconfirmed |
| BR-07 | Score updates represent absolute scores. | Unconfirmed |
| BR-08 | Scores can be corrected downwards. | Unconfirmed |
| BR-09 | Only active matches can be updated. | Unconfirmed |
| BR-10 | Only active matches can be finished. | Unconfirmed |
| BR-11 | Updating a score does not change match start order. | Implied by the ordering requirement |
| BR-12 | Finished matches are excluded from the active summary. | Required |
| BR-13 | Teams can participate in a new match after finishing their previous match. | Unconfirmed |
| BR-14 | Newly started matches appear in the summary immediately. | Implied |
| BR-15 | Invalid operations leave the scoreboard unchanged. | Unconfirmed |
| BR-16 | Reading a summary does not change the scoreboard. | Implied |
| BR-17 | Every active match appears exactly once in the summary. | Implied |
| BR-18 | Total score takes precedence over match start order. | Required |

### Particularly important business decisions

#### Team exclusivity

Consider the following active matches:

- Mexico – Canada
- Mexico – Brazil

Real-world football would generally prevent Mexico from participating in both simultaneously. However, the exercise does not explicitly require the scoreboard to enforce that restriction.

#### Score corrections

Consider the following sequence:

1. Spain – Brazil starts.
2. The score becomes 2–1.
3. A goal is disallowed.
4. The score is corrected to 1–1.

Whether this is valid depends on whether the scoreboard represents the current official score or only accepts increases.

#### Match recency

Consider:

1. Mexico – Canada starts.
2. Spain – Brazil starts.
3. Spain – Brazil is updated to 1–1.
4. Mexico – Canada is updated to 2–0.

Both matches have a total score of 2.

According to the stated ordering requirements, Spain – Brazil must appear first because it started more recently, even though Mexico – Canada received the latest update.

This distinction is already supported by the requirements and should be preserved.

---

## 5. Potential edge cases

The following scenarios should eventually inform acceptance criteria and TDD test cases once the relevant business rules have been established.

### 5.1. Starting a match

| Scenario | Expected behavior |
|---|---|
| Start the first match on an empty scoreboard | Match appears in the summary |
| Start multiple distinct matches | All appear in the summary |
| Start a match with identical teams | Requires clarification |
| Start a match with a missing team name | Requires clarification |
| Start a match with a whitespace-only team name | Requires clarification |
| Start an already active match | Requires clarification |
| Start an active match with reversed participants | Requires clarification |
| Start a match involving an already active team | Requires clarification |
| Start a rematch after the original match finishes | Requires clarification |
| Start multiple matches at effectively the same time | Ordering requires clarification |

### 5.2. Updating scores

| Scenario | Expected behavior |
|---|---|
| Update a score to 10–2 | Supported by the example |
| Update a score to a draw | Supported by the example |
| Update a score where one team has zero goals | Supported by the example |
| Update a match that does not exist | Requires clarification |
| Update a finished match | Requires clarification |
| Submit a negative score | Requires clarification |
| Submit an extremely large score | Requires clarification |
| Submit the current score again | Requires clarification |
| Decrease one team's score | Requires clarification |
| Decrease both teams' scores | Requires clarification |
| Update multiple matches to equal total scores | Most recently started match appears first |
| Update a match without changing its total score | Original start order remains relevant |

### 5.3. Finishing matches

| Scenario | Expected behavior |
|---|---|
| Finish the only active match | No active matches remain |
| Finish one of several active matches | Remaining active matches appear in the summary |
| Finish the highest-scoring match | Remaining matches retain the required ordering |
| Finish a match involved in a tie | Remaining tied matches retain start-order priority |
| Finish a match twice | Requires clarification |
| Finish a nonexistent match | Requires clarification |
| Finish a match immediately after starting | Requires clarification |
| Finish a match at 0–0 | Requires clarification |
| Finish all active matches | Summary contains no active matches |

### 5.4. Summary ordering

These scenarios are particularly valuable because most have expected outcomes derived directly from the requirements.

| Scenario | Expected ordering |
|---|---|
| One active match | That match only |
| All matches have different totals | Descending total score |
| Two matches have equal totals | More recently started match first |
| Three or more matches have equal totals | Reverse start order within the tied group |
| All matches have equal totals | Reverse start order |
| All matches are 0–0 | Reverse start order, assuming 0–0 matches are active |
| Two matches have equal totals but different goal differences | More recently started match first |
| An older match receives the latest update and creates a tie | More recently started match first |
| A score update creates a new highest-scoring match | That match moves to first position |
| Multiple independent groups of tied matches | Each group follows its own reverse start order |
| A match's score changes and later returns to its previous value | Original start order remains relevant |

### 5.5. Invalid operations and consistency

An important category of edge cases concerns what happens after an invalid operation.

For example:

1. Start Mexico – Canada.
2. Update the score to 2–1.
3. Attempt to update it to an invalid score.
4. Request the summary.

The requirements do not establish whether the previous valid score must remain unchanged or how the unsuccessful operation is communicated.

Similar questions apply to duplicate starts, invalid team names, and attempts to finish nonexistent matches.

---

## 6. Missing non-functional requirements

Although this is a small Java library, scalability and extensibility depend on understanding the expected operating conditions.

These questions concern observable requirements and business expectations, without prescribing a technical solution.

| Area | Missing requirement |
|---|---|
| Capacity | Maximum number of simultaneously active matches |
| Update frequency | Expected number of score updates per second |
| Read frequency | Expected number of summary requests per second |
| Performance | Acceptable response times for each operation |
| Concurrency | Whether multiple consumers can perform operations simultaneously |
| Consistency | What a summary should contain when a score changes during retrieval |
| Persistence | Whether match information must survive application restarts |
| Isolation | Whether multiple independent scoreboards must be supported |
| Data retention | Whether historical match information must be retained |
| Determinism | Whether identical operation sequences must always produce identical results |
| Localization | Whether international team names and different character sets must be supported |
| Scope | Whether the scoreboard represents one tournament or multiple competitions |

None of these requirements is explicitly defined in the exercise.

Scalability should be considered in the context of actual expected usage. A scoreboard covering a single World Cup has substantially different business needs from a global live-score service.

---

## 7. Questions for the product owner

I would prioritize the following questions according to their impact on the core business behavior.

### Priority 1 — Essential before establishing core acceptance criteria

1. **Should every newly started match have an initial score of 0–0?**
2. **Does updating a score mean providing the new absolute score or adding goals to the existing score?**
3. **How should a match be uniquely identified?**
4. Are home and away teams distinguished, and does their order matter?
5. Can a team participate in more than one active match simultaneously?
6. Can the same match be started more than once?
7. Can a team play against itself?
8. Are score corrections that decrease the score permitted?
9. Are scores restricted to non-negative whole numbers?
10. What should happen when attempting to update or finish a nonexistent match?
11. What should happen when attempting to update or finish an already finished match?
12. Should invalid operations leave the existing scoreboard unchanged?
13. What should the summary return when there are no active matches?

### Priority 2 — Important for consistent business behavior

14. What constitutes a valid team name?
15. Should team names be case-sensitive?
16. Should leading and trailing whitespace affect team identity?
17. Can teams play a rematch after their previous match has finished?
18. Should finished matches be retained as historical results?
19. Can a match be finished without any score updates?
20. Is submitting an unchanged score a valid operation?
21. Is there a maximum permitted score?
22. How should matches started simultaneously be ordered?
23. What information should be included in each summary entry?
24. Should a previously obtained summary remain unchanged after subsequent scoreboard operations?
25. Should consumers be able to modify scoreboard information through the returned summary?

### Priority 3 — Scope and future expectations

26. Should the scoreboard support suspended, postponed, or abandoned matches?
27. Should extra time and penalty shootouts affect the displayed score?
28. Is the scoreboard limited to a single tournament?
29. Should only officially registered World Cup teams be accepted?
30. How many simultaneous matches are expected?
31. Are concurrent score updates and summary requests expected?
32. Must scoreboard information survive application restarts?
33. Are there performance expectations for retrieving summaries?
34. Are there any restrictions on the additional operation?
35. Can the additional operation introduce new business concepts or match states?

---

## 8. Requirements readiness for TDD

From a requirements perspective, the exercise currently has different levels of readiness.

| Business area | Readiness | Reason |
|---|---|---|
| Total score calculation | High | Confirmed by the example |
| Summary ordering | High | Explicitly defined |
| Tie-breaking | High | Explicitly defined |
| Multiple active matches | High | Demonstrated by the example |
| Exclusion of finished matches | High | Follows directly from the summary requirement |
| Starting a match | Medium | Initial conditions remain unspecified |
| Updating scores | Medium | Update semantics remain unspecified |
| Finishing matches | Medium | Repeated and invalid operations remain unspecified |
| Match identification | Low | No identity rules provided |
| Team validation | Low | No validation rules provided |
| Error handling | Low | No expected failure behavior provided |
| Additional operation | Low | Feature has yet to be selected |
| Scalability expectations | Low | No workload requirements provided |

## 9. Conclusion

The exercise provides a clear core objective and a well-defined ordering rule. The largest areas of uncertainty are:

1. **Match identity and uniqueness.**
2. **Initial match state.**
3. **Score update semantics.**
4. **Team and score validation.**
5. **Match lifecycle and invalid operations.**
6. **Summary consistency and ownership.**
7. **Scope of the additional feature.**

For a coding exercise where a product owner may be unavailable, these uncertainties can eventually be resolved through explicitly documented assumptions.

From a TDD perspective, the key distinction is that **a test expressing an unconfirmed assumption effectively introduces a new business requirement**. Such decisions should be deliberate, justified, and distinguishable from the original exercise requirements.


</details>
</details>

<details>
<summary><strong>Prompt #2 - Business Assumptions Review</strong></summary>

Based on the original requirements, I have decided to adopt
the following business assumptions:

- match lifecycle: In progress -> Finished
- each match should be uniquely identified, simple autoincrement id will be enough
- only score is important for us, we ignore time, cards etc...
- what git branching strategy should I use? As it is simple library hence I assume some lightweigh flow with descriptive PR's will be enough, use rebase for clean git history
- keep track of only active games
- initial score is 0-0, even in scenario in which there is some outage on our platform during which a game is started and score changed
- a Team cannot play itself, and it cannot take part in two games at the same time
- Team A can play Team B multiple times
- should we limit maximum number of simultaneous games? I assume no
- do we use only real world cup countries? How do we obtain info about starting matches? Do we obtain it from some 3rd party? I assume all starting matches have correct names
- score is non-negative whole number and  can decrease in case of VAR
- what should happen when attempting to update or finish a nonexistent match? -> error
- what should happen when attempting to update or finish an already finished match? -> error
- should invalid operations leave the existing scoreboard unchanged? -> yes
- what should the summary return when there are no active matches? -> returns an empty collection of matches

Review these assumptions critically.

Identify contradictions, missing business rules, unnecessary
restrictions and assumptions that might introduce unexpected
behaviour.

Challenge my decisions and explain the consequences of
alternative interpretations.

Do not generate implementation code.
<details>
<summary><strong>Prompt #2 - AI response</strong></summary>

Your assumptions establish a reasonable scope for a small Java library. However, several decisions introduce subtle business consequences, and some technical decisions are being mixed with business requirements.

I would evaluate them against four principles:

- **Correctness** — does the assumption preserve the intended business behavior?
- **Simplicity** — does it introduce unnecessary complexity?
- **Consistency** — does it conflict with another assumption?
- **Extensibility** — does it unnecessarily constrain future requirements?

---

# 1. Critical review of your assumptions

## 1.1. Match lifecycle: In progress → Finished

**Verdict: ✅ Agree, with clarification**

A two-state lifecycle is sufficient for the exercise.

There is no explicit requirement to support:

- Scheduled matches
- Postponed matches
- Suspended matches
- Cancelled matches
- Abandoned matches
- Reopened matches

Introducing these concepts would expand the business domain unnecessarily.

However, this assumption interacts with your decision to retain only active matches.

If finished matches are immediately discarded, `Finished` represents a business event and a terminal condition. There is no requirement to retain a finished match's state.

### Questions to resolve

- Can a match finish immediately after starting?
- Can a match finish at 0–0?
- Can a finished match ever be reopened?
- Does finishing a match release both teams for subsequent matches?

### Recommendation

- A match becomes active immediately after starting.
- A match can finish regardless of its current score.
- Finishing a match is irreversible.
- Both teams become available for subsequent matches.
- Finished matches are no longer available through the scoreboard.

---

## 1.2. Each match should be uniquely identified by an auto-incremented ID

**Verdict: 🟡 Agree with the requirement, challenge the technical assumption**

Unique match identification is a reasonable business decision, particularly because you allow rematches.

However, auto-incrementing is a technical decision that does not need to be established as a business requirement.

The important business questions concern the identity guarantees.

### Potential problem — ID reuse

Consider the following scenario:

1. Mexico – Canada starts with ID `1`.
2. The match finishes.
3. Mexico – Canada starts again.
4. The new match receives ID `1`.
5. A delayed score update from the first match arrives.

The update could incorrectly modify the second match.

This problem can also occur if identifiers are reused after all active matches have finished.

### Potential problem — coupling identity to start order

An increasing identifier naturally suggests chronological ordering. However, these are separate business concepts:

- Match identity answers which match is being referenced.
- Match start order answers which match started most recently.

Conflating them creates an implicit dependency that could become problematic if identification requirements change.

This does not prevent a simple auto-incremented ID from satisfying both requirements in the current exercise.

### Recommendation

Define the business guarantees first:

- Every started match receives a unique identifier.
- The identifier remains unchanged throughout the match.
- Identifiers are never reused during the lifetime of a scoreboard instance.
- Starting a rematch produces a new identifier.
- Starting a match makes its identifier available to the caller.
- Score updates and finishing operations refer to that identifier.

A simple auto-incremented identifier is perfectly reasonable within this scope.

There is no demonstrated requirement for globally unique identifiers.

---

## 1.3. Only the score is important — ignore time, cards, etc.

**Verdict: 🟡 Agree, but there is a subtle contradiction**

The original requirements explicitly rely on match start order.

Consequently, you cannot completely ignore the temporal aspect of matches.

You can ignore:

- Match duration
- Kick-off time of day
- Elapsed match time
- Injury time
- Half-time
- Cards
- Substitutions
- Goal scorers
- Individual goal events
- Stadium information

You must preserve:

- The relative order in which matches started.

### Important ambiguity

What does "most recently started" actually mean?

There are two possible interpretations.

| Interpretation | Meaning |
|---|---|
| Real-world start order | When the football match actually kicked off |
| Scoreboard start order | When the match was successfully registered on the scoreboard |

These can produce different results during an outage.

#### Example

| Match | Actual kick-off | Registered on scoreboard |
|---|---|---|
| Mexico – Canada | 18:00 | 18:15 |
| Spain – Brazil | 18:05 | 18:10 |

Assuming equal total scores:

- Real-world ordering places Spain – Brazil first.
- Scoreboard ordering places Mexico – Canada first.

### Recommendation

For this exercise, define recency as **the order in which matches are successfully started on the scoreboard**.

This interpretation is consistent with the provided example and avoids introducing real-world time management.

Explicitly document that the scoreboard does not track actual kick-off times.

---

## 1.4. Lightweight Git branching strategy with descriptive PRs and rebase

**Verdict: ✅ Agree**

This is a development workflow decision, separate from the business requirements.

For a small library developed by one person, I would recommend **GitHub Flow with short-lived branches and a linear history**.

### Suggested workflow

```text
main
  │
  ├── feature/start-match
  │
  ├── feature/update-score
  │
  ├── feature/finish-match
  │
  ├── feature/match-summary
  │
  └── feature/additional-operation
```

Each branch should be created from the latest `main` and merged before starting dependent work.

Avoid introducing unnecessary branches such as `develop`, `release` or `hotfix` for this exercise.

### Recommended practices

- Keep `main` in a working state.
- Use short-lived feature branches.
- Give commits meaningful descriptions.
- Use descriptive PR titles and concise descriptions.
- Rebase feature branches onto `main` where appropriate.
- Preserve meaningful TDD history.
- Keep the additional operation in a distinct commit, as explicitly required.
- Avoid rewriting shared branch history.

### Important consideration regarding TDD

An excessively cleaned-up Git history can remove evidence of your development process.

For a recruitment exercise, meaningful commits can demonstrate:

- Incremental development
- Red–Green–Refactor discipline
- Separation of concerns
- Intentional refactoring
- Progressive handling of edge cases

For example, commit descriptions could follow this pattern:

```text
test: define expected behavior for starting a match
feat: support starting a match with an initial score of zero
test: cover simultaneous team participation
feat: reject matches involving active teams
refactor: simplify match validation
```

Whether to preserve individually failing test commits is a separate choice. Keeping each commit green improves bisectability, while separate red and green commits make TDD progression more visible.

### My recommendation

Use a lightweight workflow with meaningful, independently understandable commits. Avoid squashing the entire exercise into one commit.

For the additional operation, ensure that its introduction remains clearly identifiable in the final Git history.

---

## 1.5. Keep track of active games only

**Verdict: ✅ Agree, but this creates an important limitation**

The exercise concerns a live scoreboard, and historical results are outside its explicit scope.

Retaining only active matches is consistent with that objective.

However, this decision affects error handling.

### Contradiction with distinguishing finished and nonexistent matches

You have specified:

- Updating a nonexistent match produces an error.
- Updating a finished match produces an error.

If the scoreboard retains no historical information, it cannot reliably distinguish these situations.

Consider:

1. Match `42` starts.
2. Match `42` finishes.
3. Match `42` is discarded.
4. Someone attempts to update match `42`.

From the perspective of the active scoreboard, match `42` is unavailable.

The same applies to a match that never existed.

### Alternative interpretations

| Approach | Consequence |
|---|---|
| Treat both situations identically | Simple and consistent with active-only storage |
| Distinguish finished from nonexistent matches | Requires retaining or reconstructing additional information about previous matches |
| Retain complete match history | Expands the scope beyond the exercise |

### Recommendation

Define a single business rule:

> An operation targeting a match that is not currently active must fail.

This covers both finished and nonexistent matches without introducing unnecessary historical requirements.

---

## 1.6. Initial score is always 0–0, including after an outage

**Verdict: 🟡 Agree for the exercise, challenge the outage interpretation**

Starting a match at 0–0 is a natural and reasonable assumption.

However, an outage introduces a distinction between the actual football match and its representation on the scoreboard.

### Example

- Mexico – Canada starts at 18:00.
- The scoreboard is unavailable.
- Mexico scores twice.
- The scoreboard becomes available at 18:20.
- Mexico – Canada is registered with a score of 0–0.

At this point, the scoreboard temporarily displays incorrect information.

The score must subsequently be updated to 2–0.

### Alternative interpretations

| Approach | Advantages | Consequences |
|---|---|---|
| Always start at 0–0 | Simple and predictable | Temporary inaccuracies during recovery |
| Allow an initial score | Supports late registration | Expands the starting operation's responsibilities |
| Restore the previous scoreboard state | Better recovery behavior | Introduces persistence and recovery requirements |

There is also a second problem. An outage could affect matches that were already active before the outage, potentially losing their identifiers and start order.

### Recommendation

Keep the initial score at 0–0.

Explicitly exclude the following from the exercise's scope:

- Outage recovery
- Historical synchronization
- Persistence
- Recovery of actual kick-off order
- Automatic score reconciliation

The caller remains responsible for submitting the current score after starting a match.

There is insufficient justification to expand this library into a recovery system.

---

## 1.7. A team cannot play itself or participate in two simultaneous games

**Verdict: ✅ Agree, subject to team identity rules**

Both restrictions are reasonable within a World Cup scoreboard.

They support realistic football behavior and prevent ambiguous matches.

### However, what constitutes the same team?

Consider:

```text
Mexico – Canada
mexico – Brazil
```

Or:

```text
Germany – France
 Germany  – Argentina
```

Without defined team identity rules, both combinations could bypass the restriction.

The same issue applies to self-matches:

```text
Mexico – MEXICO
```

### Another consideration — team exclusivity subsumes duplicate detection

If a team cannot participate in two active matches, the following are already prohibited:

- Starting an identical active match.
- Starting the reverse fixture.
- Starting a different match involving either active participant.

You do not necessarily need three independent business restrictions when one broader rule covers all of them.

### Extensibility consideration

Team exclusivity could become unnecessarily restrictive if the library eventually supported:

- Multiple competitions
- Men's and women's tournaments
- Youth and senior national teams
- Different tournament editions

That does not invalidate your assumption for the current exercise.

It simply means that the scope of team exclusivity should be explicit.

### Recommendation

> Within a single scoreboard, a team may participate in at most one active match at any given time.

Also establish a clear definition of team identity.

---

## 1.8. Team A can play Team B multiple times

**Verdict: ✅ Agree, with qualification**

This is compatible with the team exclusivity rule as long as the matches do not overlap.

### Valid scenario

1. Mexico – Canada starts.
2. Mexico – Canada finishes.
3. Mexico – Canada starts again.

### Invalid scenario

1. Mexico – Canada starts.
2. Another Mexico – Canada match starts before the first finishes.

### Additional consequences

A rematch should:

- Receive a new unique identifier.
- Start at 0–0.
- Receive a new start order.
- Be independent of the previous result.
- Remain unaffected by operations targeting the previous match.

The following should also be valid:

1. Mexico – Canada finishes.
2. Canada – Mexico starts.

### Recommendation

Explicitly distinguish between the identity of a **fixture's participants** and the identity of an individual **match occurrence**.

The same participants can be involved in multiple distinct matches over time.

---

## 1.9. No maximum number of simultaneous games

**Verdict: ✅ Agree**

There is no explicit requirement for a maximum number of active matches.

Introducing an arbitrary limit would create an unnecessary business restriction.

However, distinguish between:

- No business-defined capacity limit.
- Unlimited technical capacity.

The latter cannot be guaranteed.

### Interaction with other assumptions

If you introduced an official list of eligible countries and retained the team exclusivity rule, there would already be a natural upper bound on simultaneous matches.

For example, a competition with 48 eligible teams could have at most 24 simultaneous matches under that rule.

### Recommendation

> The scoreboard imposes no explicit business limit on the number of active matches.

Scalability should be considered when making subsequent design decisions, without inventing performance targets or capacity restrictions.

---

## 1.10. Assume all starting matches have correct team names

**Verdict: 🟡 Partially agree**

You are combining three separate business questions:

1. Is a team name structurally valid?
2. Does the team exist in the real world?
3. Is the team eligible to participate in the tournament?

These have different responsibilities.

### Structural validity

Examples:

- Missing name
- Empty name
- Whitespace-only name

Accepting these values would undermine the meaning of a match and could interfere with team exclusivity.

### Real-world validity

Examples:

- Whether a country exists.
- Whether a team is internationally recognized.
- Whether a country's official name has changed.

These involve external domain knowledge.

### Tournament eligibility

Examples:

- Whether a team qualified.
- Whether a team was eliminated.
- Whether a particular fixture is scheduled.

These belong to tournament management and scheduling.

### Recommended responsibility boundaries

| Responsibility | Scoreboard responsibility |
|---|---|
| Reject missing team names | Yes |
| Reject blank team names | Yes |
| Prevent self-matches | Yes |
| Enforce active team exclusivity | Yes |
| Verify that a country exists | No |
| Verify World Cup qualification | No |
| Verify official fixtures | No |
| Obtain matches from a third-party provider | No |
| Verify the authenticity of submitted scores | No |

### Team name normalization

You still need to decide how names are compared.

| Policy | Consequence |
|---|---|
| Exact equality | `Mexico` and `mexico` are different teams |
| Case-insensitive equality | Prevents common capitalization inconsistencies |
| Ignore surrounding whitespace | Prevents accidental duplicate identities |
| Accent-insensitive equality | May unintentionally combine distinct names |
| Alias recognition | Requires additional domain knowledge |

### Recommendation

For this exercise:

- Require non-blank team names.
- Ignore surrounding whitespace when determining identity.
- Compare team names case-insensitively using consistent, locale-independent rules.
- Preserve meaningful characters and accents.
- Accept international characters.
- Assume the caller supplies consistent country names.
- Do not validate official tournament eligibility.

There is no requirement for third-party integration.

The library's responsibility begins when a caller requests that a match be started.

---

## 1.11. Scores are non-negative whole numbers and can decrease because of VAR

**Verdict: ✅ Agree, but an essential rule is missing**

Allowing scores to decrease is reasonable. A scoreboard should be capable of reflecting corrections.

However, you have not explicitly defined whether updates contain absolute scores or increments.

### Example

Current score:

```text
Mexico 2 – Canada 1
```

An update arrives:

```text
3 – 2
```

There are two interpretations:

| Interpretation | Result |
|---|---|
| Absolute score | Mexico 3 – Canada 2 |
| Incremental score | Mexico 5 – Canada 3 |

### Recommendation

Use absolute score semantics.

> A score update replaces both teams' current scores with the supplied values.

This naturally supports:

- Goals
- Disallowed goals
- Manual corrections
- Missed intermediate updates
- Recovery following late registration
- Repeated updates containing identical scores

### Additional missing rules

#### Can scores change by more than one goal?

I recommend allowing this.

```text
0–0 → 4–2
```

The scoreboard does not track individual goal events, so there is no justification for requiring sequential goal changes.

#### Can both scores decrease simultaneously?

I recommend allowing this.

```text
4–3 → 2–1
```

The scoreboard is concerned with current scores and does not have enough information to determine whether a correction is legitimate.

#### Can the same score be submitted repeatedly?

I recommend allowing it.

```text
2–1 → 2–1
```

The operation should succeed without changing the observable state.

This gives score updates an **idempotent** behavior when the same score is submitted repeatedly without intervening changes.

#### Should there be a maximum score?

Avoid arbitrary football-specific restrictions such as a maximum of 20 goals.

However, the supported numerical range must eventually be defined, and total score calculations must remain correct throughout that range.

A particularly important edge case is when two individually valid scores produce a total that exceeds the supported numerical range of the calculation.

---

## 1.12. Updating or finishing a nonexistent match produces an error

**Verdict: ✅ Agree**

Failing explicitly is reasonable.

Silently ignoring an invalid match identifier could conceal:

- Incorrect identifiers.
- Integration mistakes.
- Operations targeting outdated matches.
- Unexpected lifecycle transitions.

There is one alternative worth considering.

| Behavior | Advantage | Disadvantage |
|---|---|---|
| Explicit failure | Makes incorrect usage visible | Callers must handle failures |
| Silent no-op | Simplifies repeated requests | Can conceal genuine mistakes |

For a small library, explicit failure is preferable.

### Missing clarification

What constitutes an invalid identifier?

- Missing identifier.
- Negative identifier.
- Zero, if identifiers begin at one.
- An identifier that has never been assigned.
- An identifier belonging to another scoreboard.

The contract should eventually establish which identifiers are valid within a scoreboard.

The precise Java error-reporting mechanism belongs to the design stage.

---

## 1.13. Updating or finishing an already finished match produces an error

**Verdict: ✅ Agree, with a trade-off**

This is consistent with a strict match lifecycle.

However, finishing a match repeatedly introduces an interesting business decision.

### Example

A caller sends a request to finish a match.

The operation succeeds, but the caller does not receive confirmation and retries.

Under your rule:

- The first operation succeeds.
- The second operation fails.

An alternative interpretation would treat repeated finishing as successful because the desired end state has already been achieved.

| Policy | Consequence |
|---|---|
| Strict failure | Makes invalid lifecycle operations visible |
| Repeated finish succeeds | Makes retries easier but may conceal incorrect identifiers |

Because you retain only active matches, treating repeated finishes as successful while rejecting nonexistent matches would require additional identity or history information.

### Recommendation

Keep your strict failure policy.

Treat every operation targeting an inactive or unknown match as unsuccessful, without distinguishing the reason.

---

## 1.14. Invalid operations leave the scoreboard unchanged

**Verdict: ✅ Strongly agree**

This is one of your strongest assumptions and should become a fundamental business invariant.

However, define precisely what unchanged means.

A failed operation must not:

- Add a match.
- Remove an existing match.
- Modify either team's score.
- Change an existing match's identity.
- Change match ordering.
- Change team availability.
- Leave a partially completed operation visible.

### Important edge case — partial score updates

Consider:

```text
Current score: Mexico 2 – Canada 1
Requested score: Mexico 3 – Canada -1
```

The entire update must fail.

The score must remain 2–1.

A resulting score of 3–1 would violate the assumption.

### Important edge case — unsuccessful match start

Consider:

1. Mexico – Canada is active.
2. Someone attempts to start Mexico – Brazil.
3. The operation fails because Mexico is already playing.
4. Someone attempts to start Brazil – Argentina.

The fourth operation must succeed, assuming Argentina is available.

Brazil must not have been accidentally reserved by the unsuccessful operation.

### Should failed starts consume identifiers?

I would avoid requiring consecutive identifiers without gaps.

The business needs unique identifiers. It does not currently require a gap-free sequence.

Requiring gap-free identifiers unnecessarily constrains future technical decisions.

### Recommendation

> Every modifying operation must either succeed completely or leave the observable business state unchanged.

---

## 1.15. An empty summary should return a message that no match is ongoing

**Verdict: 🔴 Disagree**

This is the assumption I would challenge most strongly.

You are developing a reusable Java library. A human-readable message introduces presentation concerns into the scoreboard's business contract.

### Consider different consumers

The library might eventually be used by:

- A command-line application.
- A web application.
- A REST API.
- An Android application.
- An automated reporting system.
- Another Java library.

Each consumer may represent an empty scoreboard differently.

| Consumer | Possible representation |
|---|---|
| CLI | No matches are currently in progress. |
| Web application | An empty-state component |
| REST API | An empty array |
| Reporting system | Zero active matches |
| Polish application | Brak trwających meczów. |

A predefined message introduces unnecessary dependencies on language and presentation.

It also creates inconsistent result semantics if a successful summary normally contains match information but sometimes contains a message.

### Recommendation

> When no matches are in progress, the summary returns an empty collection of matches.

An empty scoreboard is a valid business state.

It should not constitute an error, a missing result, or a special textual response.

Any caller can translate that state into an appropriate user-facing message.

---

# 2. Contradictions and hidden dependencies

Several of your assumptions interact in ways that deserve explicit attention.

| Assumptions | Potential conflict | Recommended resolution |
|---|---|---|
| Ignore time + order by most recently started | Recency requires chronological information | Preserve relative registration order |
| Active matches only + distinguish finished matches | Historical information is unavailable | Treat all inactive matches identically |
| Always start at 0–0 + outage recovery | Temporarily incorrect scores | Exclude recovery guarantees and allow absolute corrections |
| Ignore time + late registration | Real-world kick-off order becomes unknowable | Use scoreboard registration order |
| Correct team names + team exclusivity | Inconsistent names can bypass exclusivity | Define team identity rules |
| Rematches + reusable identifiers | Delayed updates may affect another match | Never reuse identifiers within a scoreboard lifetime |
| No score maximum + total score ordering | Numerical overflow could corrupt ordering | Ensure correct ordering across the supported range |
| Active-only storage + repeated finishing | Cannot reliably distinguish retries from unknown matches | Reject all inactive targets |
| Empty summary message + reusable library | Presentation becomes part of the domain contract | Return an empty summary |
| Automatic IDs + chronological ordering | Identity becomes implicitly coupled to recency | Define the two guarantees independently |

---

# 3. Missing business rules

## 3.1. Home and away team roles

Your assumptions do not establish whether the two participants have distinct roles.

Consider:

```text
Mexico – Canada
```

An update contains:

```text
2 – 1
```

The caller must know which team receives which score.

### Recommendation

- The first team is the home team.
- The second team is the away team.
- These roles remain unchanged throughout the match.
- Scores correspond to those roles.
- Summary entries preserve participant order.

Even at neutral World Cup venues, home and away can serve as logical fixture designations.

---

## 3.2. Score updates must not affect match recency

This is implied by the original requirements but deserves an explicit business rule.

Consider:

1. Mexico – Canada starts.
2. Spain – Brazil starts.
3. Spain – Brazil becomes 2–2.
4. Mexico – Canada becomes 4–0.

Expected ordering:

1. Spain 2 – Brazil 2
2. Mexico 4 – Canada 0

Mexico received the most recent update, but Spain started more recently.

### Recommendation

> Match start order is established once and remains unchanged throughout the match's lifetime.

This applies equally to score corrections and repeated score submissions.

---

## 3.3. Summary consistency and independence

What happens to an already obtained summary after the scoreboard changes?

### Scenario

1. A match starts at 0–0.
2. A consumer obtains a summary.
3. The match is updated to 2–1.
4. The consumer examines the previously obtained summary.

Should it display 0–0 or 2–1?

Both interpretations are possible.

| Interpretation | Consequence |
|---|---|
| Snapshot | Previously obtained results remain stable |
| Live view | Previously obtained results change automatically |

### Recommendation

A summary should represent a snapshot of the scoreboard at the moment it was obtained.

Additionally:

- Retrieving a summary must not change scoreboard state.
- Consumers must not be able to modify scoreboard state through the returned summary.
- Every active match appears exactly once.
- Finished matches never appear in newly requested summaries.
- Repeated requests without intervening changes produce equivalent results.

This creates a predictable contract for library consumers.

---

## 3.4. Handling outdated score updates

Allowing scores to decrease introduces a problem that cannot be resolved using scores alone.

Consider:

1. A match reaches 1–0.
2. The match reaches 2–0.
3. A delayed update containing 1–0 arrives.

Is this:

- A legitimate VAR correction?
- An outdated update?
- A manual correction?

The scoreboard cannot determine that from the supplied score.

### Alternative policies

| Policy | Consequence |
|---|---|
| Accept the latest submitted update | Simple but susceptible to outdated information |
| Accept only increasing scores | Prevents legitimate corrections |
| Validate external event chronology | Requires additional information and complexity |

### Recommendation

> The latest successfully submitted score is authoritative.

The caller is responsible for submitting updates in the intended order.

External event sequencing and reconciliation should remain outside the current scope.

---

## 3.5. Penalty shootouts and extra time

A World Cup match may end with:

```text
Argentina 3 – France 3
Argentina wins 4–2 on penalties
```

Should the scoreboard display:

- 3–3?
- 7–5?
- 3–3, penalties 4–2?

The original exercise does not establish separate scoring categories.

### Recommendation

Treat the supplied pair of scores as authoritative.

The scoreboard does not interpret:

- Regulation time
- Extra time
- Penalty shootouts
- Tournament progression
- Match winners

This avoids introducing additional football rules unrelated to the requested operations.

---

## 3.6. Concurrent operations

Your interest in scalability makes this worth addressing, even though concurrent access is not explicitly required.

Consider two simultaneous requests:

```text
Start Mexico – Canada
Start Mexico – Brazil
```

Both may attempt to start while Mexico is available.

Under your business rules, at most one can succeed.

Another scenario:

```text
Update match to 2–1
Finish the same match
```

The final result depends on which operation takes effect first.

### Recommendation

For a small coding exercise, it is reasonable to declare concurrent access outside the supported scope.

If you decide to support concurrency, explicitly require that business invariants remain valid during concurrent operations.

Avoid making implicit thread-safety guarantees. Supporting concurrency introduces additional correctness and testing responsibilities.

**Scalability and thread safety are related but separate concerns.**

---

## 3.7. Independent scoreboards

Consider two separate scoreboard instances.

Should the following be permitted?

```text
Scoreboard A: Mexico – Canada
Scoreboard B: Mexico – Brazil
```

### Recommendation

Yes.

Each scoreboard should represent an independent set of active matches.

Team exclusivity, match identifiers and start order should apply within the scope of a single scoreboard.

This keeps the identity and lifecycle requirements appropriately bounded.

---

# 4. Unnecessary restrictions to avoid

Given the exercise's scope, I would avoid introducing the following unless explicitly justified.

| Potential restriction | Reason to avoid |
|---|---|
| Maximum number of matches | Arbitrary business limitation |
| Maximum realistic football score | Unnecessary domain assumption |
| Mandatory official country list | External data dependency |
| ASCII-only team names | Excludes legitimate international names |
| Alphabetic-only team names | Excludes spaces, punctuation and other valid characters |
| Mandatory score increases | Prevents VAR corrections |
| Maximum one-goal change per update | Prevents corrections and synchronization |
| Mandatory score update before finishing | Prevents legitimate 0–0 results |
| Prohibition of draws | Outside the exercise's requirements |
| Mandatory real-world timestamps | Relative start order is sufficient |
| Gap-free identifiers | No business justification |
| Globally unique identifiers | No demonstrated cross-scoreboard requirement |
| Historical match retention | Expands the requested scope |
| Mandatory third-party integration | Unrelated to core scoreboard behavior |
| Tournament schedule validation | Belongs to competition management |
| Fixed textual summary formatting | Couples the library to presentation |
| Automatic expiration after 90 minutes | Introduces unrelated time management |
| Mandatory persistence | Introduces recovery and storage concerns |

Extensibility does not require anticipating every possible future feature. It requires avoiding unnecessary constraints that make future changes difficult.

---

# 5. Recommended consolidated business assumptions

Based on your decisions and the analysis above, I would propose the following as a refined requirements baseline.

## Scope

| ID | Business rule |
|---|---|
| BR-01 | A scoreboard manages active football matches only. |
| BR-02 | Each scoreboard is independent. |
| BR-03 | No explicit business limit is imposed on the number of active matches. |
| BR-04 | Match statistics other than scores and relative start order are outside scope. |
| BR-05 | The caller is responsible for providing legitimate fixtures and authoritative scores. |

## Match lifecycle and identity

| ID | Business rule |
|---|---|
| BR-06 | A match becomes active immediately after being successfully started. |
| BR-07 | Every match starts at 0–0. |
| BR-08 | Every started match receives a unique, stable identifier. |
| BR-09 | Match identifiers are never reused during a scoreboard's lifetime. |
| BR-10 | The caller receives the identifier of a successfully started match. |
| BR-11 | Match start order is determined by successful registration order. |
| BR-12 | A match can finish at any valid score, including 0–0. |
| BR-13 | Finishing a match immediately removes it from the active scoreboard. |
| BR-14 | Finishing a match releases both teams for subsequent matches. |
| BR-15 | A finished match cannot be reopened. |
| BR-16 | Rematches are permitted and constitute independent matches. |

## Team rules

| ID | Business rule |
|---|---|
| BR-17 | A match consists of exactly two distinct teams. |
| BR-18 | Home and away team roles remain unchanged throughout a match. |
| BR-19 | Team names must be present and non-blank. |
| BR-20 | Team identity ignores capitalization and surrounding whitespace. |
| BR-21 | The same team cannot participate in multiple active matches within one scoreboard. |
| BR-22 | Official country recognition and tournament eligibility are outside scope. |

## Score rules

| ID | Business rule |
|---|---|
| BR-23 | Each team's score must be a non-negative whole number within the supported numerical range. |
| BR-24 | Score updates supply absolute scores for both teams. |
| BR-25 | Scores may increase or decrease. |
| BR-26 | Both scores may change during a single update. |
| BR-27 | Scores may change by any valid amount. |
| BR-28 | Submitting an unchanged score is permitted. |
| BR-29 | A score update never changes match start order. |
| BR-30 | The latest successful score submission is authoritative. |
| BR-31 | Total score is the mathematical sum of both teams' scores. |

## Summary rules

| ID | Business rule |
|---|---|
| BR-32 | The summary contains every active match exactly once. |
| BR-33 | Matches are ordered by descending total score. |
| BR-34 | Equal total scores are ordered by reverse match start order. |
| BR-35 | An empty scoreboard produces an empty summary. |
| BR-36 | Retrieving a summary does not change scoreboard state. |
| BR-37 | A summary represents a snapshot of the scoreboard when requested. |
| BR-38 | Consumers cannot modify scoreboard state through a returned summary. |
| BR-39 | Summary entries preserve team roles and their corresponding scores. |

## Error handling and consistency

| ID | Business rule |
|---|---|
| BR-40 | Updating a match that is not active must fail. |
| BR-41 | Finishing a match that is not active must fail. |
| BR-42 | Starting a match that violates team participation rules must fail. |
| BR-43 | Submitting invalid scores must fail. |
| BR-44 | Invalid operations must leave the observable scoreboard state unchanged. |
| BR-45 | Unknown and previously finished matches are treated equivalently when targeted by an operation. |

These are proposed refinements. Several go beyond your original assumptions and should be consciously accepted before becoming binding requirements.

---

# 6. Decisions to explicitly document in the README

For a recruitment exercise, I would document the assumptions that meaningfully affect how another developer uses the library.

### Business assumptions

- New matches start at 0–0.
- Score updates contain absolute scores.
- Score corrections are supported.
- Teams cannot participate in multiple simultaneous matches.
- Rematches are permitted.
- Team identity comparison rules.
- Match recency is based on scoreboard registration order.
- Only active matches are retained.
- Finished and unknown matches are treated identically.
- An empty scoreboard returns an empty summary.
- Invalid operations leave the scoreboard unchanged.

### Scope limitations

- No historical match storage.
- No persistence or outage recovery.
- No external data providers.
- No official team eligibility validation.
- No match time tracking.
- No additional football statistics.
- No external event ordering or synchronization.
- Explicitly stated concurrency guarantees or limitations.

### Delivery requirements

- Explanation of the additional operation.
- Justification for choosing that operation.
- A distinct Git commit introducing it.
- Clear instructions for building and testing the library.

---

# 7. Final assessment

Your assumptions are generally appropriate for a small coding exercise. I would make four significant adjustments before proceeding to acceptance criteria and TDD.

| Priority | Decision | Recommendation |
|---|---|---|
| 🔴 High | Empty summary returns a message | Return an empty summary |
| 🔴 High | Score update semantics unspecified | Explicitly establish absolute score updates |
| 🔴 High | Ignore time completely | Preserve relative match registration order |
| 🔴 High | Assume correct team names | Define minimum structural validity and identity rules |
| 🟡 Medium | Finished and nonexistent match errors | Use a common inactive-match business rule |
| 🟡 Medium | Auto-incremented identifiers | Establish uniqueness and non-reuse guarantees |
| 🟡 Medium | Outage behavior | Explicitly exclude recovery guarantees |
| 🟡 Medium | Summary ownership | Establish independent snapshot semantics |
| 🟡 Medium | Concurrency | Establish the supported scope explicitly |
| 🟢 Low | Git branching | Use lightweight, short-lived branches with meaningful history |

**The most important principle for this exercise is to keep the business contract precise while keeping the scope small.**

From a recruitment perspective, demonstrating that you can identify ambiguity, justify assumptions, maintain business invariants and resist unnecessary complexity is likely to be more valuable than introducing sophisticated mechanisms for hypothetical future requirements.


</details>
</details>

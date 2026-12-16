# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: Nice that you also try few-shot; note that you can easily combine few-shot with any of the ROSES, ICIO, ... prompts

## Task 2
- Awarded: 1b
- Commentary: nice report; your coding assistant noticed the line 67 trap; like your minimalistic visualisations; for latency (and other continuous measurements), consider violin plots (combined with a boxplot directly in them)

## Task 3
- Awarded: 1b
- Commentary: classification/retrieval metrics are a fitting choice here; appreciate that the opposing precision and recall are both mentioned as well as the one that balances them (F1); Jaccard is an extra nice touch, I usually see it used as a method of calculating semantic textual similarity; I might be interesting in watching "The Few-Short Redemption" in a cinema :)

## Task 4
- Awarded: 2b
- Commentary: the report is very detailed; the usage of statistical tests are nice (my usual formula is test normality first, then test significance of differences between data sampless)

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: nice that the output document redundantly also contains summary table of the requirements; good that you explain LLM choice for each agent; Jaccard for duplicate detection is a nice idea for deterministic solution to a relatively complex problem; careful about explanation length minimum - you may end up forcing LLM to hallucinate (i.e. to bullshit - check "ChatGPT is bullshit" paper if you're curious); the _is_evergreen_corpus hard-codes your network a bit to this specific task - this is best avoided in any algorithm you ever code
- Breakdown:

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

# Week 05 Designing
- Awarded: 4.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: nice that you went from architecture drivers to architectures; the 'grilling' part is very cool, but the report mentions 5 challenges, but explicitly states only 4 of them; 

## Task 2
- Awarded: 1b
- Commentary: cool that you reiterated on the ADR; you went an extra mile with state diagrams, database schema drafts, and sequence diagram; careful tho - the considered alternatives should have been explained a bit more, with advantages and disadvantages; the ADR should also explain WHY the decision was made as it was - in this case, I take the negatory WHYs of alternatives rejection

## Task 3
- Awarded: 2b
- Commentary: the skill is very nice and specific (e.g. about the grilling questions); I appreciate the quality gates; is the phase overview for the agent or for human reading it? anyway, the human thanks you for it; cool that you observed improvements with the skill; did you also observe any quality drops or something like that?; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on

# Week 06 Implementation
- Awarded: 0b out of 5b
- Commentary: nothing submitted

## Task 1
- Awarded: 0b
- Commentary: 

## Task 2
- Awarded: 0b
- Commentary: 

## Task 3
- Awarded: 0b
- Commentary:

## Task 4
- Awarded: 0b
- Commentary: 

## Task 5
- Awarded: 0b
- Commentary: 

## Bonus 1
- Awarded: 0b
- Commentary:

# Week 08 Dissecting
- Awarded: 0b out of 5b
- Commentary: Nothing Submitted

## Task 1 - System prompt
- Awarded: 0b

## Task 2 - Slash command
- Awarded: 0b

## Task 3 - AGENTS.md
- Awarded: 0b

## Task 4 - Profile / mode
- Awarded: 0b

## Task 5 - Skill
- Awarded: 0b

## Task 6 - Subagents
- Awarded: 0b

## Task 7 - MCP tools
- Awarded: 0b

## Task 8 - Rules
- Awarded: 0b

## Task 9 - Stored configuration
- Awarded: 0b

## Task 10 - Bonus: typical LLM workflow
- Awarded: 0b

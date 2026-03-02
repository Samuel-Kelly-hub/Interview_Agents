# Interview Agents

A multi-agent interview system built with LangGraph that conducts automated three-stage job interviews for a Junior Python Developer position at Meta. Three specialised AI agents — HR, Lead Engineer, and CTO — each conduct their own interview stage with dynamic questioning, real-time web search, and scored evaluation. Human reviewers are present at three checkpoints throughout.

> **Design note:** Built to replicate a real hiring process. After an FT News Briefings podcast with the CEO of Greenhouse, I took their approach of scoring candidates against defined criteria rather than relying on interviewer gut feeling. Every topic is rated 1–10 and stage decisions are driven by score averages against fixed thresholds.

---

## Key Requirements

### 1. State Management

> *Define a GraphState to track conversation history, current interviewer, and candidate performance.*

Implemented in `state.py` as an `InterviewState` TypedDict with custom LangGraph reducers:

- **Conversation history** — `hr_questions`, `engineer_questions`, and `cto_questions` accumulate all questions, answers, scores, and evaluation notes for each stage. The `add_questions` reducer upserts by `question_id`, so follow-up re-evaluations update the original record rather than duplicating it.
- **Current interviewer context** — `hr_current_topic`, `engineer_current_topic`, and `cto_current_topic` track which topic each agent is currently covering.
- **Candidate performance** — `hr_scores`, `engineer_scores`, and `cto_scores` accumulate per-topic scores via an `add_scores` merge reducer. Stage averages (`hr_average_score`, `engineer_average_score`, `cto_average_score`) and pass/fail decisions are stored once computed.

---

### 2. Multi-Agent Workflow

> *Create nodes for different interviewers and a conditional edge to rotate between them.*

Implemented in `graph.py` as a LangGraph `StateGraph` with three fully independent interviewer agents, each with their own set of nodes:

| Agent | Nodes |
|-------|-------|
| **HR** | `hr_topic_selector` → `hr_question_asker` → `hr_answer_evaluator` → `hr_follow_up_asker` → `hr_human_review` |
| **Lead Engineer** | `engineer_topic_selector` → `engineer_question_asker` → `engineer_answer_evaluator` → `engineer_follow_up_asker` → `engineer_human_review` |
| **CTO** | `cto_topic_selector` → `cto_question_asker` → `cto_answer_evaluator` → `cto_follow_up_asker` → `cto_score_adjuster` |

Rotation between agents is handled by conditional edges in `routing/progression_routing.py`. The HR human reviewer's decision routes to either the Lead Engineer stage or `END`; the Engineer human reviewer's decision routes to either the CTO stage or `END`.

---

### 3. Tool Usage

> *Allow agents to use a RAG tool to pull information from a PDF or use a search tool to generate questions.*

Implemented via Tavily web search (`tools/tavily_search.py`), integrated into the Lead Engineer and CTO agents at three points per stage:

- **Question generation** — search results are injected into the question generator prompt as `{search_context}`, grounding questions in current technical references
- **Follow-up generation** — same search context is used when generating follow-up questions
- **Answer evaluation** — search results are injected as `{verification_context}`, allowing the evaluator to fact-check the candidate's answer against live sources

For the CTO's `weak_area_1` and `weak_area_2` topics (the candidate's two lowest-scoring technical topics), the search query resolves to the actual underlying topic name rather than the generic slot name.

---

### 4. Conditional Routing

> *Implement logic to determine when to change interviewers, ask follow-up questions, or conclude the interview based on answers.*

Implemented across four routing modules in `routing/`:

- **Follow-up triggering** — after each answer is evaluated, routing checks if `score < 6` or `unclear_answer is True`. If so, and the per-topic follow-up count is below the maximum (2), the flow goes to the follow-up asker rather than the next topic.
- **Stage completion** — once all topics in a stage are covered, the stage decision (pass/fail and average score) is computed in the evaluator node and written to state. Routing then directs to the human review node for that stage.
- **UK work eligibility gate** — if the candidate is ineligible to work in the UK, routing immediately ends the interview after a polite rejection message, bypassing all subsequent stages and human reviews.
- **CTO auto-reject** — after the summary is generated, `route_after_summary` sends candidates with a CTO average below 5.5 directly to `END` without a final human review. Candidates at or above 5.5 proceed to the final human reviewer.
- **Interview conclusion** — the final human reviewer's approve/reject decision is the last node before `END`.

---

### 5. Feedback and Evaluation

> *At the end, a "Final Evaluation".*

Implemented across two nodes:

**CTO Score Adjuster** (`agents/cto/score_adjuster.py`) — after all CTO topics are complete, this node reviews the entire interview transcript and may revise scores from the HR or technical stages if the CTO interview revealed new evidence (e.g. a candidate who seemed nervous in HR but showed strong communication in the CTO round). Adjustments are recorded in `cto_adjusted_scores` and reflected in the CSV log.

**Summary Generator** (`agents/shared/summary_generator.py`) — produces a structured evaluation containing:
- Overall assessment (2–3 paragraphs)
- Key strengths and weaknesses (bulleted)
- Per-stage narrative summaries (HR, Technical, CTO)
- Full score breakdown by stage and topic
- Final recommendation: *Strong hire*, *Hire*, *Borderline*, or *No hire*

This summary is presented to the final human reviewer before their approve/reject decision.

---

## Guardrails

- **UK eligibility hard gate** — interview terminates immediately if the candidate cannot legally work in the UK; no scoring or further processing occurs
- **Structured outputs with `strict=True`** — every LLM call uses `with_structured_output(schema, strict=True)`, enforcing Pydantic schema validation on all responses and preventing malformed outputs from propagating through state
- **Retry logic with exponential backoff** — all LLM calls go through a `call_llm` helper that retries up to 3 times with delays of 1s, 2s, 4s; on total failure a safe default is used rather than crashing
- **Follow-up cap** — a maximum of 2 follow-up questions per topic prevents infinite loops on persistently vague answers
- **Score threshold gates** — candidates must meet pass thresholds at the HR and Engineer stages to proceed; the CTO stage has a separate auto-reject threshold below which no human review is triggered

---

## Human in the Loop

There are three human review checkpoints, each implemented in `agents/shared/human_review.py`:

1. **After HR** — the reviewer sees every question, answer, topic, and score from the HR stage along with the automated pass/fail decision. They approve or reject before the candidate progresses to the technical interview.
2. **After Technical** — same format for the Lead Engineer stage. A reject here ends the interview; an approve proceeds to the CTO stage.
3. **Final review** — the reviewer sees the complete generated summary (overall assessment, strengths, weaknesses, all scores, recommendation). Their decision is logged as `final_human_decision` and is the definitive hiring outcome.

---

## Project Structure

```
interview_system/
├── agents/
│   ├── hr/                  # HR topic selector, question asker, evaluator, follow-up asker
│   ├── engineer/            # Same four nodes for the technical stage
│   ├── cto/                 # Same four nodes plus score adjuster
│   └── shared/              # human_review, summary_generator, helpers
├── routing/
│   ├── hr_routing.py        # Follow-up and completion routing for HR
│   ├── engineer_routing.py  # Follow-up and completion routing for Engineer
│   ├── cto_routing.py       # Follow-up and completion routing for CTO
│   └── progression_routing.py  # Between-stage and post-summary routing
├── tools/
│   └── tavily_search.py
├── logging_/
│   └── csv_logger.py
├── stream.py                # Entry point
├── graph.py                 # LangGraph StateGraph definition
├── state.py                 # InterviewState TypedDict with custom reducers
├── schemas.py               # Pydantic models for all structured LLM outputs
├── config.py                # Models, thresholds, topic lists, company name
└── prompts.py               # All LLM prompt templates
```

---

## Configuration

All key settings live in `config.py`:

```python
COMPANY_NAME = "Meta"

HR_PASS_THRESHOLD = 6.0
ENGINEER_PASS_THRESHOLD = 6.0
CTO_PASS_THRESHOLD = 6.5
CTO_EDGE_CASE_THRESHOLD = 5.5     # Below this, auto-reject after CTO
FOLLOW_UP_SCORE_THRESHOLD = 6     # Scores below this trigger a follow-up
MAX_FOLLOW_UPS_PER_QUESTION = 2

AGENT_MODELS = {
    "hr_question_generator": "gpt-4o",
    "hr_topic_selector": "gpt-4o-mini",
    # ...
}
```

---

## Prerequisites

- Python 3.10+
- OpenAI API key
- Tavily API key

## Installation

```bash
pip install -r requirements.txt
```

```bash
export OPENAI_API_KEY="your-openai-api-key"
export TAVILY_API_KEY="your-tavily-api-key"
```

## Usage

```bash
cd interview_system
python stream.py
```

---

## Scoring

All topics are scored 1–10 by the evaluating LLM:

| Range | Meaning |
|-------|---------|
| 1–3 | Poor — vague, contradictory, or demonstrates fundamental misunderstanding |
| 4–6 | Adequate — acceptable but lacking depth or conviction |
| 7–8 | Good — solid, well-articulated, demonstrates clear competency |
| 9–10 | Excellent — exceptional insight and communication |

UK work eligibility is not scored — it is a binary pass/fail.

---

## Licence

MIT — see [LICENSE](LICENSE).

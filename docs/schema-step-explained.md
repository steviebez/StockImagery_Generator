# The Schema Step: How Pydantic + LangChain Forces LLMs to Return Valid JSON

## The Problem

LLMs return free-form text. You ask for JSON, you might get:

```
Here are the trends:
1. "Minimalist Corporate" - clean geometric shapes...
```

Or:

```json
{
  "trends": [
    {"name": "Minimalist", "keywords": "minimalist, clean"}  // keywords should be a list, not a string
  ]
  // missing "month" field
}
```

Both are wrong. Your code crashes downstream when it tries to access `result["trends"][0]["keywords"][0]`.

---

## The Solution

Three pieces working together:

```
Pydantic Schema          →  Gets injected into the prompt as instructions
                            ("Return JSON with these exact fields...")

JsonOutputParser         →  Takes the LLM's raw text response and parses it
                            into a Python dict, validating against the schema

Pydantic Model           →  Defines the rules: field names, types, required vs optional,
                            min/max lengths, numeric bounds
```

---

## How It Flows

```python
# 1. DEFINE the schema with Pydantic
class Trend(BaseModel):
    name: str = Field(description="trend name")
    keywords: List[str] = Field(min_length=7, max_length=50)
    category: Literal["photo", "illustration", "vector"]

class TrendReport(BaseModel):
    trends: List[Trend]
    month: str

# 2. CREATE the parser — it reads the schema
parser = JsonOutputParser(pydantic_object=TrendReport)

# 3. BUILD the prompt — inject format instructions from the schema
prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract trends. {format_instructions}"),
    ("human", "{pdf_text}"),
])

# 4. CHAIN them together
chain = prompt | llm | parser
```

**Step by step when you call `chain.invoke()`:**

```
Your input: {"pdf_text": "Shutterstock May 2026 report..."}

         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  PROMPT TEMPLATE                                        │
│                                                         │
│  System: "Extract trends. The output should be          │
│  formatted as a JSON instance that conforms to          │
│  the JSON schema below:                                 │
│  {                                                      │
│    'properties': {                                      │
│      'trends': {'items': {'properties': {               │
│        'name': {'type': 'string'},                      │
│        'keywords': {'items': {'type': 'string'},        │
│                     'type': 'array'},                   │
│        'category': {'enum': ['photo','illustration',    │
│                               'vector']}                │
│      }}, 'type': 'array'},                              │
│      'month': {'type': 'string'}                        │
│    },                                                   │
│    'required': ['trends', 'month']                      │
│  }"                                                     │
│                                                         │
│  Human: "Shutterstock May 2026 report..."               │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  LLM (vLLM / Ollama)                                   │
│                                                         │
│  Reads the prompt with schema instructions.             │
│  Tries to return JSON matching the schema.              │
│                                                         │
│  Raw output:                                            │
│  {"trends": [{"name": "Minimalist",                     │
│               "keywords": ["min","clean",...],          │
│               "category": "illustration"}],             │
│   "month": "May 2026"}                                  │
└─────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  JSON OUTPUT PARSER                                     │
│                                                         │
│  1. Parse the raw text as JSON                          │
│  2. Validate against the Pydantic schema:               │
│     - Are all required fields present? ✓                │
│     - Is "keywords" a list of strings? ✓                │
│     - Is "category" one of photo/illustration/vector? ✓ │
│     - Does keywords have 7-50 items?                    │
│  3. If valid → return as Python dict                    │
│  4. If invalid → raise error (or retry)                 │
└─────────────────────────────────────────────────────────┘
         │
         ▼
    Result: {
        "trends": [...],
        "month": "May 2026"
    }
```

---

## What Happens When the LLM Returns Bad JSON

```python
# LLM returns this (missing "month", keywords is a string not a list):
'{"trends": [{"name": "Minimalist", "keywords": "min,clean,geo", "category": "illustration"}]}'

# Parser catches it:
# → ValidationError: field "month" required, "keywords" should be a list

# With retry (built into LangChain):
chain = prompt | llm.with_retry(stop_after_attempt=3) | parser
# LLM gets asked again, this time with the error context
```

---

## Why This Matters for the Stock Image Pipeline

Every step that talks to an LLM needs structured output:

| Step | Schema | Why |
|------|--------|-----|
| PDF parsing | `TrendReport` | Need trends as structured data, not prose |
| Prompt generation | `List[Prompt]` | Each prompt needs `prompt`, `negative_prompt`, `composition_notes` |
| Quality review | `ReviewScores` | Need numeric scores per criterion, pass/fail |
| Auto-tagging | `StockMetadata` | Need `title`, `keywords` (7-50), `category` in exact format |

Without schemas, every step is fragile — one bad LLM response breaks the pipeline. With schemas, bad responses get caught and retried at the point of failure, not 3 steps later.

---

## The Key Insight

The schema does double duty:

1. **In the prompt** — it tells the LLM exactly what structure to produce (the `format_instructions` text)
2. **After the LLM** — it validates that the output actually matches

You define the schema once, and it works in both directions. That's why Pydantic + LangChain's output parsers are the standard pattern for structured LLM output.

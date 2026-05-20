# Pydantic Reference

## What It Is

Pydantic validates data. You define what your data should look like (types, required fields, constraints), and Pydantic enforces it at runtime. If data doesn't match, it raises a clear error instead of silently breaking downstream.

**Why it matters for this project:** LLMs return messy text. Pydantic schemas force that text into structured, validated Python objects. No more `json.loads()` hoping for the best.

---

## Basic Models

```python
from pydantic import BaseModel, Field
from typing import List, Optional

class Trend(BaseModel):
    name: str
    description: str
    keywords: List[str]
    category: str
    style_notes: Optional[str] = None  # optional field, defaults to None

# create an instance
trend = Trend(
    name="Minimalist Corporate",
    description="Clean geometric shapes with muted color palettes",
    keywords=["minimalist", "corporate", "geometric", "clean"],
    category="illustration"
)

print(trend.name)           # "Minimalist Corporate"
print(trend.keywords)       # ["minimalist", "corporate", "geometric", "clean"]
print(trend.style_notes)    # None (optional, not provided)

# convert to dict/JSON
trend.dict()    # {"name": "Minimalist Corporate", ...}
trend.json()    # '{"name": "Minimalist Corporate", ...}'
```

---

## Field Validation with `Field()`

`Field()` adds metadata and constraints to model fields.

```python
from pydantic import BaseModel, Field
from typing import List

class Trend(BaseModel):
    name: str = Field(
        description="The trend name",          # used by LLM to understand the field
        min_length=1,
        max_length=200
    )
    keywords: List[str] = Field(
        description="Search keywords for stock sites",
        min_length=7,       # Shutterstock requires 7-50 keywords
        max_length=50
    )
    quality_score: float = Field(
        ge=0,               # greater than or equal to 0
        le=10               # less than or equal to 10
    )

# valid
trend = Trend(name="Blue Sky", keywords=["a","b","c","d","e","f","g"], quality_score=8.5)

# INVALID — raises ValidationError
trend = Trend(name="", keywords=["a","b"], quality_score=15)
# → 3 errors: name too short, keywords too few, quality_score too high
```

**Field types cheat sheet:**

| Constraint | What it does | Example |
|------------|-------------|---------|
| `description` | Documents the field (LLMs read this) | `Field(description="trend name")` |
| `min_length` / `max_length` | String or list length | `Field(min_length=1, max_length=200)` |
| `ge` / `le` / `gt` / `lt` | Numeric bounds | `Field(ge=0, le=10)` |
| `default` | Value if not provided | `Field(default="unknown")` |
| `pattern` | Regex match | `Field(pattern=r"^[A-Z]")` |

---

## Nested Models

Models can contain other models. Use this for complex structures.

```python
from pydantic import BaseModel, Field
from typing import List

class Trend(BaseModel):
    name: str
    description: str
    keywords: List[str]
    category: str

class TrendReport(BaseModel):
    month: str = Field(description="e.g. 'May 2026'")
    source: str = Field(default="shutterstock")
    trends: List[Trend] = Field(description="list of extracted trends")

# usage
report = TrendReport(
    month="May 2026",
    trends=[
        Trend(name="Minimalist", description="clean lines", keywords=["min","clean","geo"], category="illustration"),
        Trend(name="Bold Color", description="vibrant palettes", keywords=["color","bold","bright"], category="photo"),
    ]
)

print(report.trends[0].name)  # "Minimalist"
```

---

## Parsing Raw Data

Pydantic can parse dicts, JSON strings, and messy data with type coercion.

```python
# from a dict (e.g. after json.loads)
data = {
    "name": "Minimalist Corporate",
    "keywords": "minimalist,corporate,geometric",  # comma string, not a list!
    "quality_score": "8.5"                          # string, not float!
}

# Pydantic coerces types automatically
trend = Trend(**data)
print(trend.keywords)       # ["minimalist", "corporate", "geometric"]  — split into list
print(trend.quality_score)  # 8.5  — converted to float

# from JSON string
json_str = '{"name": "test", "keywords": ["a","b","c","d","e","f","g"], "quality_score": 7}'
trend = Trend.model_validate_json(json_str)
```

---

## Error Handling

Pydantic raises `ValidationError` with detailed messages.

```python
from pydantic import ValidationError

try:
    trend = Trend(name="", keywords=["a"], quality_score=15)
except ValidationError as e:
    print(e)
    """
    3 validation errors for Trend
    name
      String should have at least 1 character [type=string_too_short, ...]
    keywords
      List should have at least 7 items [type=too_short, ...]
    quality_score
      Input should be less than or equal to 10 [type=less_than_equal, ...]
    """

    # access individual errors
    for error in e.errors():
        print(f"Field: {error['loc']}, Issue: {error['msg']}")
```

---

## Model Methods

```python
class Trend(BaseModel):
    name: str
    keywords: List[str]

trend = Trend(name="test", keywords=["a", "b"])

# serialize
trend.dict()                    # {"name": "test", "keywords": ["a", "b"]}
trend.json()                    # '{"name": "test", "keywords": ["a", "b"]}'
trend.model_dump()              # same as .dict() (v2 syntax)
trend.model_dump_json()         # same as .json() (v2 syntax)

# copy with changes
new_trend = trend.model_copy(update={"name": "updated"})

# JSON schema (used by LLMs to understand the structure)
Trend.model_json_schema()
# {"type": "object", "properties": {"name": {"type": "string"}, "keywords": {"type": "array", ...}}}
```

---

## Pydantic V1 vs V2

Pydantic v2 (the current version) uses different method names:

| V1 | V2 |
|----|-----|
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `.parse_obj()` | `.model_validate()` |
| `.parse_raw()` | `.model_validate_json()` |
| `.schema()` | `.model_json_schema()` |
| `Config` class | `model_config` dict |

Both work in most codebases. V2 is faster.

---

## Quick Reference: Common Patterns

```python
# Optional field with default
class Config(BaseModel):
    temperature: float = Field(default=0.0)
    model: str = Field(default="llama3")

# List of strings with constraints
class Metadata(BaseModel):
    keywords: List[str] = Field(min_length=7, max_length=50)

# Union types (one or the other)
from typing import Union
class Result(BaseModel):
    data: Union[str, dict]

# Literal types (enum-like)
from typing import Literal
class ImageType(BaseModel):
    category: Literal["photo", "illustration", "vector"]

# DateTime
from datetime import datetime
class Job(BaseModel):
    created_at: datetime = Field(default_factory=datetime.now)
```

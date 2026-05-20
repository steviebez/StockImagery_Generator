# LangChain Reference

## What It Is

LangChain is a framework for building applications with LLMs. It provides:
- **Standard interfaces** for calling different LLMs (OpenAI, Ollama, vLLM, HuggingFace) with the same code
- **Chains** that connect steps together (prompt → LLM → parse → use result)
- **Document loaders** for PDFs, text files, web pages, etc.
- **Output parsers** that validate LLM output into structured data

**Why it matters for this project:** You swap models without rewriting code. Change from vLLM to Ollama by changing one line.

---

## Core Concept: The Chain (LCEL)

LangChain Expression Language (LCEL) chains components with the `|` pipe operator. Data flows left to right.

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# three components
prompt = ChatPromptTemplate.from_template("Summarize: {text}")
llm = ChatOpenAI(base_url="http://localhost:8000/v1", api_key="x", model="my-model")
parser = StrOutputParser()

# chain them: prompt → llm → parser
chain = prompt | llm | parser

# invoke — data flows through each step
result = chain.invoke({"text": "Long article here..."})
```

**What happens:**
1. `prompt.invoke({"text": "..."})` → produces a formatted prompt message
2. `llm.invoke(formatted_prompt)` → sends to LLM, gets back an AIMessage
3. `parser.invoke(AIMessage)` → extracts the string content

---

## LLM / Chat Model Wrappers

### ChatOpenAI (for vLLM, OpenAI, any OpenAI-compatible API)

```python
from langchain_openai import ChatOpenAI

# pointing at your local vLLM server
llm = ChatOpenAI(
    base_url="http://localhost:8000/v1",  # vLLM endpoint
    api_key="not-needed",                  # vLLM doesn't need a real key
    model="meta-llama/Llama-3-8B-Instruct",  # must match what vLLM loaded
    temperature=0,          # 0 = deterministic, 1 = creative
    max_tokens=2048,        # max response length
)

# basic call
response = llm.invoke("What is RAG?")
print(response.content)     # the text response
print(response.usage)       # token counts (if vLLM returns them)
```

### ChatOllama (for Ollama)

```python
from langchain_ollama import ChatOllama

llm = ChatOllama(
    model="llama3:8b",
    temperature=0,
)

response = llm.invoke("What is RAG?")
```

### Swapping models

```python
# switch from vLLM to Ollama — change these 2 lines, nothing else
# llm = ChatOpenAI(base_url="http://localhost:8000/v1", api_key="x", model="my-model")
llm = ChatOllama(model="llama3:8b")

# rest of your chain stays identical
chain = prompt | llm | parser
```

---

## Prompt Templates

### ChatPromptTemplate (most common)

```python
from langchain_core.prompts import ChatPromptTemplate

# system + human messages with variables
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a stock image trend analyst. Be concise."),
    ("human", "Extract trends from this text:\n\n{pdf_text}"),
    ("human", "Focus on {category} trends only."),
])

# format it
messages = prompt.invoke({"pdf_text": "...", "category": "illustration"})
```

### Few-shot prompting with template

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "You extract stock image metadata."),
    ("human", "Image description: {description}"),
    ("ai", '{{"title": "...", "keywords": ["..."]}}'),  # example output
    ("human", "Now extract metadata for: {new_description}"),
])
```

### Partial prompts (pre-fill some variables)

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are analyzing {source} trend reports."),
    ("human", "{pdf_text}"),
])

# pre-fill source, leave pdf_text for later
shutterstock_prompt = prompt.partial(source="Shutterstock")

# invoke with just the remaining variable
result = ShutterstockPrompt.invoke({"pdf_text": "..."})
```

---

## Output Parsers

### StrOutputParser — just get the text

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
chain = prompt | llm | parser
result = chain.invoke({"text": "..."})  # returns a plain string
```

### JsonOutputParser — validate into a Pydantic model

```python
from langchain_core.output_parsers import JsonOutputParser
from pydantic import BaseModel, Field
from typing import List

class Trend(BaseModel):
    name: str = Field(description="trend name")
    keywords: List[str] = Field(description="search keywords")
    category: str

class TrendReport(BaseModel):
    trends: List[Trend]
    month: str

parser = JsonOutputParser(pydantic_object=TrendReport)

# the parser auto-injects format instructions into the prompt
prompt = ChatPromptTemplate.from_messages([
    ("system", "Extract trends. {format_instructions}"),
    ("human", "{pdf_text}"),
])

chain = prompt | llm | parser

result = chain.invoke({
    "pdf_text": "...",
    "format_instructions": parser.get_format_instructions(),
})
# result is a dict matching TrendReport structure
# parser validates against Pydantic — raises error if fields are missing/wrong
```

**What `get_format_instructions()` generates (the parser injects this into the prompt):**

```
The output should be formatted as a JSON instance that conforms to the JSON schema below.
{
  "properties": {
    "trends": {"items": {"properties": {"name": {...}, "keywords": {...}}}},
    "month": {"type": "string"}
  },
  "required": ["trends", "month"]
}
```

### PydanticOutputParser — same but returns a Pydantic object

```python
from langchain_core.output_parsers import PydanticOutputParser

parser = PydanticOutputParser(pydantic_object=TrendReport)

chain = prompt | llm | parser
result = chain.invoke({...})

# result is a TrendReport object, not a dict
print(result.trends[0].name)  # direct attribute access
```

---

## Document Loaders

### PyPDFLoader

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("trend-report.pdf")
docs = loader.load()  # list of Document objects, one per page

# each doc has:
docs[0].page_content   # the text content
docs[0].metadata       # {"source": "trend-report.pdf", "page": 0}
```

### TextLoader

```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("notes.txt")
docs = loader.load()
```

### DirectoryLoader (load all files in a folder)

```python
from langchain_community.document_loaders import DirectoryLoader

loader = DirectoryLoader("./data/trends/", glob="*.pdf")
docs = loader.load()  # all PDFs in the folder
```

---

## Text Splitters

When documents are too long for the LLM context window, split them.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,        # max characters per chunk
    chunk_overlap=100,      # overlap between chunks (preserves context at boundaries)
    separators=["\n\n", "\n", ". ", " "],  # split on paragraphs first, then sentences, then words
)

chunks = splitter.split_documents(docs)
# each chunk is a Document with a portion of the text
```

---

## Chains: Connecting Everything

### Simple chain (prompt → LLM → parser)

```python
chain = prompt | llm | parser
result = chain.invoke({"text": "..."})
```

### Sequential chain (output of one feeds the next)

```python
from langchain_core.runnables import RunnablePassthrough

# step 1: extract trends
extract_chain = extract_prompt | llm | JsonOutputParser(pydantic_object=TrendReport)

# step 2: generate prompts from trends
generate_chain = generate_prompt | llm | StrOutputParser()

# connect them
full_chain = extract_chain | RunnablePassthrough.assign(
    prompts=lambda x: generate_chain.invoke({"trends": x["trends"]})
)

result = full_chain.invoke({"pdf_text": "..."})
```

### Chain with error handling

```python
from langchain_core.runnables import RunnableLambda

def safe_parse(text: str) -> dict:
    try:
        return parser.invoke(text)
    except Exception as e:
        return {"error": str(e), "raw": text}

chain = prompt | llm | RunnableLambda(safe_parse)
```

---

## Streaming

```python
chain = prompt | llm | StrOutputParser()

# stream tokens as they arrive
for chunk in chain.stream({"text": "..."}):
    print(chunk, end="", flush=True)
```

---

## Async

```python
import asyncio

async def run_chains():
    # run multiple chains concurrently
    results = await asyncio.gather(
        chain.ainvoke({"text": "doc1.pdf"}),
        chain.ainvoke({"text": "doc2.pdf"}),
        chain.ainvoke({"text": "doc3.pdf"}),
    )
    return results

results = asyncio.run(run_chains())
```

---

## Quick Reference: Common Patterns

```python
# call LLM directly (no chain)
response = llm.invoke("hello")

# call with system prompt
from langchain_core.messages import SystemMessage, HumanMessage
response = llm.invoke([
    SystemMessage(content="You are a helpful assistant."),
    HumanMessage(content="What is RAG?")
])

# batch processing
inputs = [{"text": "doc1"}, {"text": "doc2"}, {"text": "doc3"}]
results = chain.batch(inputs)  # runs all three

# bind parameters to LLM
llm_with_json = llm.bind(response_format={"type": "json_object"})
chain = prompt | llm_with_json | parser
```

---

## File Structure for This Project

```
stock-image-factory/
├── src/
│   ├── intake/          # Step 1: PDF parsing (PyPDFLoader + LLM)
│   ├── prompts/         # Step 3: Prompt generation (LLM chain)
│   ├── generate/        # Step 4: Image generation (diffusers)
│   ├── review/          # Step 6: Quality review (VLM chain)
│   ├── tagger/          # Step 7: Auto-tagging (LLM chain)
│   ├── pipeline/        # Step 8: Orchestrator
│   └── ui/              # Step 9: Gradio
├── data/
│   ├── references/      # Your hand-picked style images
│   ├── trends/          # Trend PDFs from Shutterstock
│   └── output/          # Generated images + metadata
├── configs/             # Model configs, pipeline settings
└── docs/
    ├── pydantic-reference.md
    └── langchain-reference.md
```

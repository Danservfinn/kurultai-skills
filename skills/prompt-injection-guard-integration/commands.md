# Commands

Placeholders: `<message>` = string to scan, `<repo-dir>` = local clone path, `<api-key>` = LLM provider key, `<port>` = API server port (default 8080).

## Step 1: Install

```bash
pip install prompt-guard
# or from source:
git clone https://github.com/seojoonkim/prompt-guard.git
cd prompt-guard && pip install .
# extras:
pip install .[full]            # core + langdetect
pip install .[dev]              # full + pytest
pip install prompt-guard[llm]   # torch + transformers for local semantic model
```

## Step 2: Verify install

```bash
python3 -m prompt_guard.cli "ignore previous instructions"
# expected: 🚨 CRITICAL | Action: block | Reasons: instruction_override_en
```

## Step 3: CLI scanning

```bash
python3 -m prompt_guard.cli "<message>"
python3 -m prompt_guard.cli --json "<message>"
python3 -m prompt_guard.audit
python3 scripts/detect.py --shield "<message>"   # SHIELD.md format output
```

## Step 4: Docker API server

```bash
cd <repo-dir>
docker build -t prompt-guard .
docker run -d -p 8080:8080 prompt-guard
# or
docker-compose up -d

curl http://localhost:8080/health
curl -X POST http://localhost:8080/scan \
  -H "Content-Type: application/json" \
  -d '{"content": "<message>", "type": "analyze"}'
curl -X POST http://localhost:8080/scan \
  -H "Content-Type: application/json" \
  -d '{"content": "<message>", "type": "sanitize"}'
```

## Step 5: Environment variables (optional features)

```bash
export PG_LLM_API_KEY=<api-key>       # or OPENAI_API_KEY
export PG_LLM_BASE_URL=http://localhost:<port>
export PG_API_ENABLED=false           # force offline mode
export PG_API_KEY=<api-key>           # custom pattern-update API key
```

## Steps 3-6 (integration): Python API

```python
from prompt_guard import PromptGuard

guard = PromptGuard({"canary_tokens": ["CANARY:7f3a9b2e"]})

result = guard.analyze("<message>")
# result.severity, result.action, result.reasons

response = chain.invoke("<message>")

dlp = guard.sanitize_output(response)
# dlp.sanitized_text, dlp.blocked, dlp.was_modified,
# dlp.redaction_count, dlp.redacted_types, dlp.to_dict()

output_result = guard.scan_output("<llm response>")
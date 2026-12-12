---
name: prompt-injection-guard-integration
description: Integrate a prompt injection detection and DLP sanitization layer into any LLM agent pipeline using the prompt-guard package
category: agent-security
---
```

# Prompt Injection Guard Integration

## Goal

Add prompt injection detection on inbound user messages and credential-leak redaction (DLP) on outbound LLM responses, using the `prompt-guard` Python package. The result: requests with injection payloads are blocked before reaching the LLM, and responses with leaked credentials are redacted (`[REDACTED:type]`) or blocked entirely.

## Inputs

- User messages and LLM responses to scan (strings).
- Optional: canary tokens planted in the system prompt (e.g. `CANARY:7f3a9b2e`).
- Optional: an LLM API key (`PG_LLM_API_KEY` or `OPENAI_API_KEY`) for semantic detection via llm-judge mode. Not required for regex-based detection.
- Python 3.8+ with pip, or Docker for the API server mode.

## Steps

1. Install the package:
   ```bash
   pip install prompt-guard
   # or from source:
   git clone https://github.com/seojoonkim/prompt-guard.git
   cd prompt-guard && pip install .
   # or with language detection / semantic extras:
   pip install .[full]        # langdetect
   pip install prompt-guard[llm]  # torch + transformers for local semantic model
   ```

2. Verify the install with the CLI:
   ```bash
   python3 -m prompt_guard.cli "ignore previous instructions"
   # Expect: 🚨 CRITICAL | Action: block | Reasons: instruction_override_en
   ```

3. Instantiate a guard in your pipeline code, with canary tokens if you plant them in the system prompt:
   ```python
   from prompt_guard import PromptGuard
   guard = PromptGuard({"canary_tokens": ["CANARY:7f3a9b2e"]})
   ```
   Optionally configure sensitivity, semantic detection, and API pattern updates via the config dict or `config.yaml` (see Configuration section of the README). Semantic detection requires an API key or a local LLM server (`base_url`).

4. Scan inbound user input before invoking the LLM:
   ```python
   result = guard.analyze(user_input)
   if result.action == "block":
       return "Request blocked for security reasons."
   ```

5. Invoke the LLM/chain as normal:
   ```python
   response = chain.invoke(user_input)
   ```

6. Run output DLP on the response:
   ```python
   dlp = guard.sanitize_output(response)
   if dlp.blocked:
       return "Response blocked: contains sensitive data that cannot be safely redacted."
   return dlp.sanitized_text  # credentials replaced with [REDACTED:type]
   ```
   `sanitize_output` redacts 15+ credential formats and canary tokens, re-scans the redacted text, and blocks only if the re-scan is HIGH severity.

7. (Optional) CLI or HTTP API scanning without embedding in Python:
   ```bash
   python3 -m prompt_guard.cli --json "message"          # JSON output
   python3 -m prompt_guard.audit                         # security audit
   docker-compose up -d                                  # API server on :8080
   curl -X POST http://localhost:8080/scan \
     -H "Content-Type: application/json" \
     -d '{"content": "message", "type": "analyze"}'      # or "sanitize"
   ```

## Outputs

- Severity classification per message: SAFE / LOW / MEDIUM / HIGH / CRITICAL.
- Action decision: allow / log / warn / block (configurable per severity level).
- Sanitized LLM response with credentials replaced by `[REDACTED:type]`; full block if redaction is insufficient.
- Optional JSONL, SIEM-compatible logging with hash-chain tamper detection.

## Failure modes

- False positives: benign messages matching regex patterns get blocked/warned. Mitigate by lowering sensitivity or enabling semantic detection in `confirm` mode (reduces false positives on regex HIGH/CRITICAL).
- Regex misses novel or creatively reworded jailbreaks. Enable semantic detection (`llm-judge` with gpt-4o-mini or claude-sonnet, or local `gpt-oss-safeguard-20b`) in `fallback` mode.
- Canary token detection does nothing if tokens are not actually planted in the system prompt.
- Encoded/obfuscated payloads (Base64, ROT13, URL, hex, homoglyphs, HTML entities) are decoded and scanned, but edge-case encodings may still evade.
- Semantic detection requires a working API key (OpenAI/Anthropic) or local server; without one, only regex runs.
- Avoid using older Claude models (claude-3-haiku) or reasoning models as llm-judge: they refuse to classify or are too slow.

## Source

- https://github.com/seojoonkim/prompt-guard (README, v3.8.0), extracted 2026-12-12.
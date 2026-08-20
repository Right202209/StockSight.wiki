# Prompt Contract

AI analysis is implemented in `backend/analyze.py`. The backend sends a field-based prompt and expects structured JSON.

## Output Shape

```json
{
  "summary": "A concise one-sentence summary of the supplied quote.",
  "sentiment": "Bullish",
  "risk_level": "Medium"
}
```

`sentiment` must be `Bullish`, `Neutral`, or `Bearish`. `summary` is 1–500 characters. `risk_level` is currently any non-empty string up to 50 characters.

## Model Request

- OpenAI-compatible Chat Completions API
- `temperature=0.2`
- `response_format={"type":"json_object"}`
- System instructions require JSON only, with no Markdown fences or extra prose
- User content interpolates validated quote fields rather than arbitrary request JSON

## Validation Flow

1. Read the first completion choice.
2. Parse content with `json.loads()`.
3. Validate with the Pydantic `AnalysisResult` model.
4. Persist only a validated result.
5. Return `502` for upstream, malformed, or schema-invalid responses.

## Limitations

Unknown extra model keys are currently ignored, and risk level is not yet an enum. The model also cannot reliably claim news, fundamentals, or indicators that are absent from the supplied quote.

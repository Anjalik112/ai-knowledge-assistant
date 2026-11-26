# AI Knowledge Assistant – Technical Specification

## 1. Problem
(2–3 sentences. You already have the "short paragraph" version from earlier.)

## 2. Goals
(What it MUST do. Bullet list, 5–7 items. E.g. "Answer only from uploaded documents, with citations".)

## 3. Non-goals
(What it deliberately will NOT do in this version. E.g. user login, Word/Excel files, multiple languages.)

## 4. Architecture
(The context diagram, below. One paragraph explaining the two services.)

## 5. Key decisions
(The table from 0.2, in your own words.)

## 6. API
(Each endpoint: method, path, request body, response body.)
- POST /documents
- GET /documents
- POST /chat

## 7. Agent flow
(The sequence diagram, below. Explain route → clarify / retrieve → answer.)

## 8. Data model
(What is stored for a document and for a chunk: id, filename, chunk text, position, ...)

## 9. Evaluation plan
(Metrics: RAGAS faithfulness, answer relevancy, context precision. Test set: ~20 Q&A pairs.
 Experiments: chunk size 400 vs 800, top-k 3 vs 5.)

## 10. Risks and open questions
(E.g. "Free Groq rate limits during evals", "BM25 rebuild time as documents grow".)



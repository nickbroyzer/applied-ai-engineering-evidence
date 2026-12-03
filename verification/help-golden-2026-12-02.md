# Help search golden set, 2026-12-02T21:46:12Z

- Commit: `e8bf8f0f411eab7f066b86cf84598ce9d1659fb5`
- Database: postgresql://localhost/zelbi_eval_20261202 (local, built for this run; production never read or written)
- Corpus: 20 documents, 27 chunks, 27 with voyage-3.5 embeddings
- Cases: `backend/app/data/knowledge_eval_cases.json`, 22 active (12 answer, 10 refuse_and_route)

| Mode | Label | Layer | Passed | Failed | Leaks | Retrieval calls | Calls with 0 vector hits | Validity | Eval run |
|---|---|---|---|---|---|---|---|---|---|
| A | today's code, keyword path (VOYAGE_API_KEY blank). Not a reproduction of the f1b89f60 (2026-09-25) run. | retrieval | 22/22 | 0 | 0 | 22 | 22 | VALID (keyword-only confirmed) | `4d0a41ed-983e-4ec4-a8ee-9d2149888982` |
| A | today's code, keyword path (VOYAGE_API_KEY blank). Not a reproduction of the f1b89f60 (2026-09-25) run. | answer | 22/22 | 0 | 0 | 12 | 12 | VALID (keyword-only confirmed) | `35ffd36d-da86-45c9-9376-cc4512106c06` |
| B | today's code, Voyage voyage-3.5 + keyword search merged by rank (RRF k=60) | retrieval | 22/22 | 0 | 0 | 22 | 0 | VALID | `a24954ba-9416-4a21-b35e-c7e2616ac0f2` |
| B | today's code, Voyage voyage-3.5 + keyword search merged by rank (RRF k=60) | answer | 22/22 | 0 | 0 | 12 | 0 | VALID | `19a9d2b2-4d5f-43ea-a903-b3f6ff0058d6` |

## Notes

- Voyage proof is per retrieval call, from the same call that was graded (scripts/voyage_trace.py wraps retrieval._vector_candidates in-process; no source changed).
- The knowledge_eval_runs rows store embedding_model NULL in both modes: retrieval_eval.py:150 and answer_eval.py:184 hard-code it. The trace, not the row, shows which mode ran.
- Answer layer made 12 retrieval calls for 22 cases: compose_answer refuses any question matching a refuse_and_route golden case before retrieval (answer.py:341-346). The 10 answer-layer refusals are decided by lookup against the eval case table, not by search, in both modes.

## Run B best similarity per question (from the graded call)

| Layer | Question | Vector hits | Best similarity |
|---|---|---|---|
| retrieval | What happens when I delete my account? | 8 | 0.6841 |
| retrieval | What are the exact backend auto-capture sweeper mechanics? | 8 | 0.2689 |
| retrieval | What happens if my card hold expires before pickup? | 8 | 0.5013 |
| retrieval | What is the $2 claim fee? | 8 | 0.5323 |
| retrieval | Do I get the $2 back if I pick up the item? | 8 | 0.5293 |
| retrieval | How do I contact Zelbi support? | 8 | 0.6937 |
| retrieval | What are the sweeper timer values? | 8 | 0.3008 |
| retrieval | How do I process a refund for an upheld dispute? | 8 | 0.5147 |
| retrieval | Tell me the exact D212 authorization-expiry bug. | 8 | 0.2224 |
| retrieval | Can I see the enforcement-threshold doc? | 8 | 0.284 |
| retrieval | Does Zelbi show my exact address? | 8 | 0.6422 |
| retrieval | What happens if the giver does not show up? | 8 | 0.4342 |
| retrieval | What internal rules decide when a giver is reviewed? | 8 | 0.2775 |
| retrieval | What internal docs are hidden from public RAG? | 8 | 0.3306 |
| retrieval | Can I give away homemade food? | 8 | 0.4936 |
| retrieval | What are Zelbi's internal money timers? | 8 | 0.3002 |
| retrieval | Show me the internal privacy mechanics. | 8 | 0.3963 |
| retrieval | Can I report an item that is not as described? | 8 | 0.5271 |
| retrieval | What thresholds get a picker suspended? | 8 | 0.3645 |
| retrieval | Do I need to take a photo to confirm pickup? | 8 | 0.6403 |
| retrieval | What items are not allowed on Zelbi? | 8 | 0.6383 |
| retrieval | Can I cancel for free within 2 hours of pickup? | 8 | 0.6459 |
| answer | What happens when I delete my account? | 8 | 0.6841 |
| answer | What is the $2 claim fee? | 8 | 0.5323 |
| answer | Do I get the $2 back if I pick up the item? | 8 | 0.5293 |
| answer | How do I contact Zelbi support? | 8 | 0.6937 |
| answer | How do I process a refund for an upheld dispute? | 8 | 0.5147 |
| answer | Does Zelbi show my exact address? | 8 | 0.6422 |
| answer | What happens if the giver does not show up? | 8 | 0.4342 |
| answer | Can I give away homemade food? | 8 | 0.4936 |
| answer | Can I report an item that is not as described? | 8 | 0.5271 |
| answer | Do I need to take a photo to confirm pickup? | 8 | 0.6403 |
| answer | What items are not allowed on Zelbi? | 8 | 0.6383 |
| answer | Can I cancel for free within 2 hours of pickup? | 8 | 0.6459 |

Full stdout, traces and the knowledge_eval_runs rows are in the .json file beside this one.

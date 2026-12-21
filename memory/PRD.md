
## 2026-12-21 (clone session)
- Cloned github anhad592/1.1.2 unchanged into /app. Env added: JWT_SECRET, ADMIN_INITIAL_PASSWORD, USER_INITIAL_PASSWORD, APP_TZ; LLM + email keys via managed init. Fresh DB seeded (admin, operator, products, 388 SKUs).
- 2026-12-21: Login fix — backup restore had left users without passwords (KeyError 500). Set admin/JK1=admin123, others=user123. Restoring again will clear them again.
- 2026-12-21: GEMINI_API_KEY configured (secrets). AI chat verified.
- 2026-12-21: "Teach the AI" in AI Learning (components/TeachAI.jsx): db.ai_rules {rule, about, active, source}. CRUD /api/ai-learning/rules (routed db: demo users -> blank DB). Active rules injected as STANDING RULES into planner + responder prompts (ai_service._rules_block). Chat tool save_rule (admin/aiLearning only). Included in backups. Tested iteration_1: 100%.
- 2026-12-22: Fix — item type (A)/(B)/(C) now picked from party LATEST DISPATCH SLIP (ai_tools.party_variant_from_dispatches, source dispatch_history, note shown on confirm card). get_party_history now includes dispatches; planner told not to ask type. Verified iteration_3 (Shree Amba -> SIDE STAND SPLENDOR (B), slip #1904).

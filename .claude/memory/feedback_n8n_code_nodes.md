---
name: feedback-n8n-code-nodes
description: n8n Code nodes cause OOM via Task Runner leak — use PHP APIs or MySQL JSON instead
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4481ac8a-901b-48b5-8a89-187de9cf199a
---

Never use n8n Code nodes in frequently-triggered workflows. The JS Task Runner in n8n 2.21.7 has an unfixable memory leak — each Code node execution accumulates heap memory that's never freed, leading to OOM crashes within minutes under load.

**Why:** Spent an entire session (2026-05-26) debugging n8n OOM crashes. The root cause was a Code node in a webhook-triggered workflow. Even with optimized queries and reduced data volume, the runner still leaked. The runner is mandatory in n8n 2.21+ and cannot be disabled.

**How to apply:** When the user needs data aggregation or transformation from n8n MySQL queries, suggest direct PHP/API endpoints instead. If a Code node is absolutely necessary, ensure the workflow is NOT triggered frequently (avoid webhook triggers with auto-refresh frontends). For CRM-style dashboards, a PHP API hitting MySQL directly is far more efficient than routing through n8n.

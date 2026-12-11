# I let first principles take over when Hindsight is unavailable

The hard part of incident response is rarely generating another plausible hypothesis. It is remembering that we already tried the same mitigation six months ago, and knowing whether it worked. I built an incident response system around that gap: it uses Hindsight to bring prior incident knowledge into a new investigation, but it never makes that knowledge a prerequisite for producing an answer.

## The incident path

The system accepts an incident with a service, symptoms, error summary, recent deployment or configuration change, and affected components. It constructs a query from those fields, asks Hindsight for related incident memories, and gives the resulting context to a reasoning step. The analysis includes a summary, hypotheses, and investigation steps. A separate response flow can propose remediation and requires human approval before executing an action; after resolution, a postmortem can be retained as future memory.

That path is spread across a small domain-oriented agent package and a backend. The `agent` package owns incident models, query construction, memory handling, reasoning, and postmortem formatting. The backend exposes incident and analysis APIs and coordinates investigation and response. Hindsight sits behind `hindsight/client.py` and `hindsight/memory.py`, which keeps its client and response details out of most of the reasoning code.

I chose that shape because incident history is useful context, but it is not the source of truth for what is happening right now. A prior database saturation event can inform a new investigation; it cannot prove that the current database is saturated. The system needs to distinguish evidence from context and keep working when the context store cannot be reached.

![Incident response architecture with Hindsight](article-images/architecture.png)

## A memory store needs a failure boundary

The first useful design decision was to make recall a structured outcome instead of a bare list. A recall distinguishes returned memories, empty results, and errors; `RecallResponseWrapper` carries availability, count, error, query, and items.

The query is assembled from operational fields rather than a generic prompt. `agent/query_builder.py` joins service, symptoms, error summary, deployment, config changes, and affected components. Including a deployment string with a `deployment` prefix and config changes with `config` makes those concepts legible in the query. 

```python
query_parts = []

if service:
    query_parts.append(service)
if symptoms_str:
    query_parts.append(symptoms_str)
if error_summary:
    query_parts.append(error_summary)
if recent_deployment:
    query_parts.append(f"deployment {recent_deployment}")
if config_changes:
    query_parts.append(f"config {config_changes}")
if components_str:
    query_parts.append(components_str)

query = " ".join(query_parts).strip()
```

It is a deterministic, inspectable starting point: an engineer can see which incident facts are being sent to memory retrieval, and the analysis can retain the query for later inspection. The recall path caps results at five by default, keeping context bounded.

## Memory should be useful, attributable, and survivable

The most important constraint is attribution. If a language model is allowed to invent a memory identifier or repeat a reference that was never retrieved, the resulting report can look more grounded than it is. `agent/reasoning.py` filters citations against the IDs returned by recall. When no memories came back, it explicitly clears memory usage and references.

```python
if memory_count == 0 or not recalled_memory_ids:
    parsed["memory_used"] = False
    parsed["memory_references"] = []
else:
    parsed["memory_used"] = parsed.get("memory_used", True)
    raw_refs = parsed.get("memory_references", [])
    parsed["memory_references"] = (
        sanitize_citations(raw_refs, recalled_memory_ids) or recalled_memory_ids
    )
```

Citation filtering is a modest guardrail, not a proof that a memory supports every sentence around it. The code establishes that a reference came from the recall set; a production review process still needs to assess whether the underlying memory actually supports the claim. That distinction matters. The model should not be the authority on which records were retrieved.

![Testing Hindsight memory influence on incident analysis](article-images/hindsight-recall.png)

The other half of this design is graceful degradation. If the language model cannot be initialized, returns malformed JSON, or throws during reasoning, the code produces a deterministic baseline: a low-confidence capacity or dependency hypothesis plus checks for connection counts, thread pools, and upstream logs. It reports the reason and does not claim that memory was used. Hindsight recall errors are captured in the memory result, so a failed memory service does not have to turn an active incident into an unavailable analysis endpoint.

That is why I describe Hindsight as an input to the investigation rather than the investigation itself. [Hindsight on GitHub](https://github.com/vectorize-io/hindsight) provides the retain-and-recall interface used here; the [Hindsight documentation](https://hindsight.vectorize.io/) explains the service and its API. The broader idea of [agent memory for retaining and retrieving useful context](https://vectorize.io/what-is-agent-memory) is valuable in this setting precisely because it can be added behind a clear boundary. 

## Retaining an incident is a data handling decision

Recall only helps if the retained incidents are useful and safe to reuse. The retention path converts incident and postmortem fields into a labeled narrative: incident ID, service, symptoms, recent changes, root cause, failed attempts, successful resolution, lessons, and postmortem notes. It attaches tags for incident and service and metadata for incident ID and service. That makes an operationally useful distinction explicit: what failed, what worked, and what we learned should not be flattened into an unstructured log blob.

Before retention, the memory layer sanitizes content. It redacts common bearer tokens, secret-like key/value fields, several common provider key patterns, and email addresses; it also truncates long content. The point is not that a handful of regular expressions solve sensitive-data management. They do not. The point is to make retention an intentional boundary with a visible preprocessing step, instead of forwarding incident text wholesale.

```python
sanitized = re.sub(
    r"(?i)bearer\s+[a-zA-Z0-9_\-\.]{15,}",
    "Bearer [REDACTED_TOKEN]",
    sanitized,
)
sanitized = re.sub(
    r"[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+",
    "[REDACTED_EMAIL]",
    sanitized,
)
if len(sanitized) > max_chars:
    sanitized = sanitized[:max_chars] + "\n... [TRUNCATED DUE TO SIZE LIMIT]"
```

The retention function also returns a structured success or failure result. That keeps a postmortem workflow from pretending it stored knowledge when Hindsight rejected the request or configuration was missing. In a complete deployment, I would pair this layer with policy-based retention, access controls, auditability, and tests using realistic secret formats. Sanitization is a useful first filter, not a substitute for deciding which incident data belongs in long-term memory.

![Retaining a postmortem in Hindsight](article-images/hindsight-retain.png)

## What an investigation looks like

Consider a payment API with elevated latency after a deployment and rising database connection counts. The query builder includes the service, latency symptoms, deployment identifier, and affected components. Hindsight may return a prior incident where a connection pool setting changed and retries amplified load. The reasoning step can then put that history beside the current evidence and recommend checking pool saturation and retry behavior.

If the memory returns carry IDs, those IDs are the only ones the report can cite. If recall returns no memories, the report follows current incident facts and first-principles checks instead. If recall fails because the service is unreachable or unconfigured, the failure is recorded while the analysis path remains available. None of these branches claims that a prior incident caused the current one.

After responders establish the actual cause and resolve the incident, the postmortem captures failed attempts and the successful resolution separately. That is the part I expect to compound over time: the next investigator can retrieve a specific prior operational lesson instead of relying on someone remembering where the write-up lives. The value is not that memory makes the system omniscient; it makes prior work available at the moment it might change the next question an engineer asks.

![Incident analysis using the agent](article-images/agent-analysis.png)

## What I learned

1. **Treat recall as a dependency with explicit states.** Empty results, unavailable memory, and successful retrieval are different operational outcomes. Modeling them directly makes the analysis easier to trust and debug.
2. **Build retrieval queries from domain fields.** Service, symptoms, changes, and components are known inputs. Constructing the query visibly is easier to reason about than burying retrieval intent in an opaque prompt.
3. **Constrain provenance outside the model.** The model can draft explanations, but application code should decide which memory IDs were actually retrieved and may be cited.
4. **Retain lessons, not raw volume.** A concise postmortem that preserves cause, failed attempts, resolution, and follow-up is more useful than an unbounded incident logâ€”and easier to handle carefully.
5. **Keep the system useful without memory.** A memory service can add institutional context, but a responder still needs a sensible baseline when that service is down.

Incident memory is only worth building if it changes the investigation in a way an engineer can inspect. I designed this system so Hindsight can supply relevant history, while the application controls what gets retained, what gets cited, and how analysis behaves when memory is missing. That boundary is the difference between a useful operational tool and a report that merely sounds experienced.

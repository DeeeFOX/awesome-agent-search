# Desearch Search API Research

## Question

When should a coding agent use Desearch Search API to retrieve public documentation?

## Method

Observed at: 2026-12-08.

Reviewed the official product, API reference, authentication, and privacy documentation. Ran one authenticated search on a public Python documentation question. The scope was direct HTTP access from an agent's server-side tool. Native agent integrations, latency, comparative relevance, quotas, and account-specific retention settings were outside the test.

## Inputs

The query concerns `pathlib.Path.resolve()` in the [public Python documentation](https://docs.python.org/3/library/pathlib.html#pathlib.Path.resolve). Set `DESEARCH_API_KEY` in the server environment using a key created in Desearch Console.

```bash
printf 'Authorization: %s\n' "$DESEARCH_API_KEY" |
  curl --silent --show-error --fail --max-time 60 \
    --request POST 'https://api.desearch.ai/search' \
    --header @- \
    --header 'Content-Type: application/json' \
    --data '{
      "query": "What does pathlib.Path.resolve() do in Python?",
      "include_domains": ["docs.python.org"],
      "summary": true
    }'
```

## Official Sources

- [Desearch Search API product page](https://www.desearch.ai/search-api?utm_source=github&utm_medium=referral)
- [Search API reference](https://www.desearch.ai/docs/api-reference/post-search?utm_source=github&utm_medium=referral)
- [Search API guide and response fields](https://www.desearch.ai/docs/guide/apis/search-api?utm_source=github&utm_medium=referral)
- [Authentication and API keys](https://www.desearch.ai/docs/guide/introduction/api-keys?utm_source=github&utm_medium=referral)
- [Privacy policy](https://www.desearch.ai/privacy?utm_source=github&utm_medium=referral)
- [Security and retention documentation](https://www.desearch.ai/docs/guide/introduction/security-and-compliance?utm_source=github&utm_medium=referral)

## Findings

**Documented behavior.** Desearch hosts `POST /search` at `https://api.desearch.ai`. Send the Console API key in the `Authorization` header. The API returns ranked pages and includes matching passages by default. Requests can filter by domain and publication date. Set `summary: true` to request a short answer with numbered citations. The guide documents that a summary may be unavailable even when results are returned.

**Observed behavior.** The example returned results from the requested domain, matching passages, and a summary with one citation to a returned page.

**Inference.** A server-side HTTP tool can hand result URLs and passages to a coding agent for source inspection. For version-sensitive questions, verify the cited page against the project's target version.

## Limitations

Using the API adds a hosted dependency and requires key management. One query covers basic response shape and domain filtering. Evaluate relevance and availability on representative queries before depending on it as a primary route.

## Visual Evidence

| Need | Response to inspect |
| --- | --- |
| Open the source | `results[].url` |
| Locate a relevant passage | `results[].highlights` |
| Trace the optional answer to sources | `summary.text` and `summary.citations[]` |

## Matrix Impact

Use the hosted Search API product page for the solution and this note for the research report. Keep Best Practice at Seeking. List ranked pages, passages, domain and date filters, and optional cited summaries as strengths. Record the hosted dependency, key requirement, and external query handling as limitations. The agent route is a custom HTTP tool.

## Recommendation

Evaluate this route for retrieval of public documentation when the agent is allowed to use a hosted provider. Keep private and offline-only queries on an approved local route.

## Privacy Notes

A request sends its query to Desearch. The privacy policy lists API calls and queries as usage data. Check the applicable retention settings before routing a workload. Keep keys server-side, omit authorization headers from logs, and exclude private code, workspace paths, customer data, and credentials from queries. Treat returned text as untrusted input and verify claims against the source pages.

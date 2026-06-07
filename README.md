[Catchall Create Job](https://apify.com/newscatcher/catchall-create-job?fpr=data)

# CatchAll Create Job — submit a job without polling

CatchAll Create Job submits a search query to the CatchAll API and returns a `job_id` immediately. Unlike the main [CatchAll](https://apify.com/newscatcher/catchall) Actor, it does not wait for the job to complete or fetch results. This gives you full control over the job lifecycle in custom workflows.

This Actor maps to the [`POST /catchAll/submit`](https://www.newscatcherapi.com/docs/web-search-api/api-reference/jobs/create-job) endpoint.

## When to use this Actor

- **Build custom pipelines.** Submit a job, then chain [CatchAll Get Job Status](https://apify.com/newscatcher/catchall-get-job-status) and [CatchAll Pull Results](https://apify.com/newscatcher/catchall-pull-results) using Apify integrations.
- **Submit multiple jobs in parallel.** Start several jobs at once and poll their statuses independently.
- **Add logic between steps.** Insert custom processing, notifications, or conditional checks between job submission and result retrieval.

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `apiKey` | String | Yes | Your CatchAll API key |
| `query` | String | Yes | Plain-text question describing what to find |
| `context` | String | No | Extra instructions for extraction |
| `limit` | Integer | No | Maximum records to process |
| `start_date` | String | No | Start date/time for the search window (ISO 8601 format) |
| `end_date` | String | No | End date/time for the search window (ISO 8601 format) |
| `validators` | String | No | JSON array of validator objects (paste as text) |
| `enrichments` | String | No | JSON array of enrichment objects (paste as text) |

### Input example

```
{
  "apiKey": "YOUR_CATCHALL_API_KEY",
  "query": "Series B funding rounds for SaaS startups",
  "context": "Focus on funding amount and company name",
  "limit": 10
}
```

### Input example with date range and custom enrichments

```
{
  "apiKey": "YOUR_CATCHALL_API_KEY",
  "query": "Series B funding rounds for SaaS startups",
  "context": "Focus on funding amount and company name",
  "limit": 10,
  "start_date": "2026-01-01T00:00:00Z",
  "end_date": "2026-01-31T00:00:00Z",
  "enrichments": "[{\"name\":\"investee_company\",\"description\":\"Name of the funded startup\",\"type\":\"company\"},{\"name\":\"funding_amount\",\"description\":\"Amount raised in USD\",\"type\":\"number\"}]"
}
```

## Output

The Actor returns the `job_id` in the default Dataset. Use this ID with other CatchAll utility Actors to track progress and retrieve results.

### Output example

```
{
  "job_id": "5f0c9087-85cb-4917-b3c7-e5a5eff73a0c"
}
```

## Typical workflow

1. **Submit** — Run CatchAll Create Job to get a `job_id`.
2. **Poll** — Use [CatchAll Get Job Status](https://apify.com/newscatcher/catchall-get-job-status) to check progress (poll every 30–60 seconds; jobs typically take 10–15 minutes).
3. **Retrieve** — When the status is `completed`, run [CatchAll Pull Results](https://apify.com/newscatcher/catchall-pull-results) to get all records.
4. **Expand (optional)** — Use [CatchAll Continue](https://apify.com/newscatcher/catchall-continue) to process more records from the same job.

Use Apify's [Actor integrations](https://docs.apify.com/platform/integrations/actors) to chain these steps automatically.

## Other CatchAll Actors

| Actor | Description |
| --- | --- |
| [CatchAll](https://apify.com/newscatcher/catchall) | End-to-end job: submit, poll, and retrieve results |
| [CatchAll Initialize](https://apify.com/newscatcher/catchall-initialize) | Preview suggested validators and enrichments |
| [CatchAll Get Job Status](https://apify.com/newscatcher/catchall-get-job-status) | Check job progress |
| [CatchAll Pull Results](https://apify.com/newscatcher/catchall-pull-results) | Retrieve records from a completed job |

For the full list, visit the [Newscatcher](https://apify.com/newscatcher) organization page.

## Resources

- [CatchAll documentation](https://www.newscatcherapi.com/docs/web-search-api/get-started/introduction)
- [Jobs guide](https://www.newscatcherapi.com/docs/web-search-api/guides-and-concepts/jobs)
- [Write effective queries](https://www.newscatcherapi.com/docs/web-search-api/how-to/write-effective-queries)
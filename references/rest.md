# REST

Endpoint paths and query parameters for direct HTTP access.

## Endpoint shape

Use `/v2/*` for new integrations. Every read family is available in v2. Existing v1 integrations can migrate incrementally; unchanged reads retain their filters, responses, and scopes.

Use the version-specific specification: [v2 OpenAPI](https://api.centaur.io/v2/openapi.json) or [v1 OpenAPI](https://api.centaur.io/v1/openapi.json). The unversioned `/openapi.json` URL remains a v1 alias.

For unchanged reads, continue with the same cursor or feed continuation token when switching versions, using the same filters and environment. Restart pagination when replacing legacy trader discovery with the directory or activity collection. Confirm v2 is deployed before migrating a caller.

## Header

```text
x-api-key: $CENTAUR_API_KEY
```

## Query guidance

- `GET /v2/feed` — the activity-stream read. `limit` counts message groups (default `20`, max `100`); accepts `traderIds`, `assetIds`, `startTime`/`endTime` on message post time, `cursor` for scroll-back, and `since` for change polling (mutually exclusive with `cursor`; pass the newest `meta.nextCursor`). `kinds` takes `trade`, `view`, or `trade,view`; omitted, it is `trade`, so `views` stays empty unless you ask for trade views (beta). `GET /v1/feed` does not accept `kinds` and never returns trade views.
- `GET /v2/views` (beta): trade views, newest first by `writtenAt` then `id`. Accepts `traderIds`, `traderRefs`, `assetIds`, `assetRefs`, `directions`, `startTime`/`endTime` on `writtenAt`, `limit` (max `200`), and `cursor`. Rows have `id`, `direction`, `traderId`, `assetId`, `messageId`, and `writtenAt`. An explicit `startTime` is never moved forward. Requires `views.read`; an older key that gets `403` needs a new key. `GET /v2/events` and v1 never return trade views.
- `GET /v2/traders` and `GET /v2/assets` — identity lookup. The trader directory accepts `search`, `traderIds`, `sourcePlatforms`, `limit`, and `cursor`. Search covers trader names/slugs and assigned source names/handles/profile URLs. Returns identity and nullable `source` without trading measurements. Requires `directory.read` and permitted message OR signal visibility; no source assignment or activity is required.
- `GET /v2/traders/activity` — position-count selection. Accepts `search`, `traderIds`, `assetIds`, `sourcePlatforms`, `minPositionCount` (default `3`), optional inclusive position-open bounds, `limit`, and `cursor`. Returns `{ traderId, positionCount }` with `filtersApplied` and pagination metadata. Requires `stats.read` and signal visibility. No dates means all eligible history. Zero includes zero-position traders unless an asset filter requires a matching position.
- Legacy `/v1/traders` retains `tradeCount`, `minTrades=3`, signal visibility, and `directory.read`. Start pagination from the first page on each new collection. Obtain a stats grant before migrating analytical queries from a directory-only client.
- `GET /v2/traders/stats` also accepts `sourcePlatforms` and returns one `source` identity per trader stats row.
- `GET /v2/aggregate-summaries` — Generated Aggregate Narrative Summaries across eligible sources. `GET /v2/channel-summaries` — compact Generated Channel Narrative Summaries. Both accept `includeLowSignal` (default safe summaries only); `startTime`/`endTime` select windows that overlap the requested interval.
- `GET /v2/messages` accepts `traderIds`, `sourcePlatforms`, `ids` (hydrates Source Message IDs referenced by event `messageId`), time bounds, `limit`, and `cursor`. Rows expose `source.identity` (account/channel metadata) and `source.preview` (timestamp, URL, text, attachments, and platform flags); each row also includes `traderId`. Select messages from assigned traders independently of signal visibility. Asset, direction, and event-type filters remain unsupported.
- `GET /v2/theses`: the top theses across every asset. `limit` (default `15`, max `50`), `state` (`live` default, `ended`), and comma-separated or repeated `assetClass`, `side` and `status`. `side` defaults to `long,short`, so technical theses need `both`. No cursor. `GET /v2/assets/{assetId}/theses` takes `limit` and `state` for one asset. `GET /v2/theses/{thesisId}` takes `limit` (links per page, default `10`, max `100`), `cursor` (`links.nextCursor`, with the returned `thesisId`) and `backerLimit` (default `10`, max `50`). They need `theses.read`, which comes with `messages.read` and `stats.read`; a key without both gets `403 FORBIDDEN` with `API key lacks theses.read permission`. Not in v1. The detail's first page can carry `contextNote` (untrusted web text from the newest check), and a thesis a check ended has `end.check.citations`. `POST /v2/thesis-feedback` takes JSON `{ thesisId | assetId, rating, category?, comment? }`, needs `theses.read`, counts as a request like a read, and returns `201`.
- `GET /v2/positions` accepts `positionIds` and returns time-based performance for `1D`, `7D`, and `30D`.
- `GET /v2/traders/rankings` — trader rankings: `metric` (`event_count` default, `position_count`, `win_rate`, `avg_return`, `median_return`, `sharpe_ratio`), optional `assetIds`, `direction`, `timeBasedPerformanceWindow` (default `30D`), `minPositions` (default `3`), UTC bounds (default the 12 calendar months ending at the applied UTC `endTime`), and `limit` (default `10`, max `50`). Results are bounded with no cursor. Performance rows expose sampled and scored coverage. Structurally invalid combinations return `422` (`PERFORMANCE_WINDOW_NOT_ELAPSED`) with requested and resolved values plus valid retry alternatives; the server does not substitute or retry.
- `GET /v2/activity-summaries` — deterministic message/event counts and trends: `groupBy` (`trader` default, `none`), `interval` (`hour`, `day` default, `week`), `eventTypes`, `traderIds`, explicit UTC bounds (default last 7 days), and `limit` (default `10`, max `50`). Requests above 168 buckets per group return `422`.
- List reads use forward-only cursor pagination via `cursor`; historical list reads take `startTime` and `endTime`. A page walk is complete only when the final page's `meta.hasMore` is `false`.
- Every list and stats response carries `meta.serverTime`, the server's current UTC time when the response was produced (ISO-8601). List responses echo the applied range in `meta.appliedTimeRange`, stats responses in `filtersApplied.appliedTimeRange`.
- Reads accept only explicit ISO-8601 bounds and do not parse relative-time phrases. Resolve those to explicit UTC bounds before calling, anchored on `meta.serverTime` from your most recent response, or on the current UTC time before the first one.
- Prices are expressed in the row's `quoteSymbol`, which is `null` when unknown; never assume US dollars.
- Stats reads return aggregate subject and summary data instead of list pages.
- The Centaur docs site (`https://docs.centaur.io`) is the source of truth for the exact live endpoint, query, and response contract.

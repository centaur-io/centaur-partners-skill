# MCP

Per-tool arguments, defaults, and limits for the Centaur MCP server.

## Endpoint

- `https://mcp.centaur.io/mcp`
- Official Claude and ChatGPT installs authenticate with OAuth (see [auth.md](auth.md)).

## Tools

`list_feed` — the activity-stream read. `limit` counts message groups (default `20`, max `100`); accepts `traderIds`, `assetIds`, `startTime`/`endTime` on message post time, forward-only `cursor` for scroll-back, and `since` for change polling (mutually exclusive with `cursor`; pass the newest `meta.nextCursor`). `kinds` is an array of `trade` and `view`; omitted, `list_feed` returns both, with trade events in `events` and trade views (beta) in `views`. If `list_feed` is missing from the connected server's tool inventory or returns a missing-permission error, the connection predates the feed scope — ask the user to disconnect and reconnect the Centaur MCP server once, then retry (API keys are unaffected).

`list_trader_directory` — identity lookup with `search` (name, slug, source display name, handle, or profile URL), `traderIds`, `sourcePlatforms`, `limit`, and `cursor`. Returns `id`, `name`, `slug`, `avatarUrl`, and nullable `source`. Requires `directory.read` and either permitted message or signal visibility. No positions or source assignment required. `list_assets` remains the asset identity lookup.

`list_trader_activity` — analytical selection with `search`, `traderIds`, `assetIds`, `sourcePlatforms`, `minPositionCount` (default `3`), optional inclusive position-open bounds, `limit`, and `cursor`. Returns `{ traderId, positionCount }`, `filtersApplied`, and pagination metadata. Requires `stats.read` and signal visibility. Without dates, counts cover all eligible history. A zero minimum includes zero-position traders unless an asset filter requires a matching position. Resolve identities through the directory.

Legacy `list_traders` retains `tradeCount`, `minTrades=3`, signal visibility, and `directory.read`. Start pagination again when migrating; cursors cannot cross collections. A missing new tool is an availability limitation, not evidence that the legacy directory can find message-only traders.

`list_aggregate_summaries` — Generated Aggregate Narrative Summaries across eligible sources; returns source coverage counts but never trader, channel, or raw source identifiers. `list_channel_summaries` — compact Generated Channel Narrative Summaries; returns `traderId` for over-time continuity, but accepts no trader or channel filters and returns no channel identity. Both accept `startTime`, `endTime`, `limit`, `cursor`, and `includeLowSignal`. Time filters select windows that overlap the requested interval (`windowEnd > startTime` and `windowStart < endTime`). Both default to safe summaries; pass `includeLowSignal=true` to include low-signal windows.

`list_messages` — accepts `traderIds`, `sourcePlatforms`, `ids` (hydrates Source Message IDs referenced by event `messageId`), time bounds, `limit`, and `cursor`. Rows expose `source.identity` (account/channel metadata) and `source.preview` (timestamp, URL, text, attachments, and platform flags); each row also includes `traderId`. Trader filtering follows source assignments and message visibility independently of signals. Asset, direction, and event-type filters remain unsupported.

`list_views` (beta): trade views, newest first by `writtenAt` then `id`. Accepts `traderIds`, `traderRefs`, `assetIds`, `assetRefs`, `directions` (`long`, `short`), `startTime`/`endTime` on `writtenAt`, `limit` (max `200`), and `cursor`. Rows have `id`, `direction`, `traderId`, `assetId`, `messageId`, and `writtenAt`. An explicit `startTime` is never moved forward. Requires `views.read`; a missing-permission error on an older connection means reconnect once and approve the new scope. `list_events` does not return trade views.

`list_theses`: the top theses across every asset. Accepts `limit` (default `15`, max `50`), `state` (`live` default, by importance; `ended`, the theses that ended in the last 30 days, newest first), and the arrays `assetClass` (`crypto`, `stocks`, `indices`, `commodities`, `fx`), `side` (`long`, `short`, `both`; default `long` and `short`, so technical theses need `both`) and `status`. A filter keeps theses that match any of its values. No cursor. Each thesis carries `assetId`.

`get_asset_theses`: one asset's theses. Accepts exactly one of `assetId` and `assetRef` (ticker or slug), plus `limit` and `state` as above. Returns `assetId`, `generation` and `theses`; when Centaur has not built theses for the asset, `generation` is `null` and `theses` is empty. An unknown `assetRef` returns `ASSET_NOT_FOUND`, an ambiguous one `AMBIGUOUS_IDENTIFIER`.

`get_thesis`: one thesis. Accepts `thesisId`, `limit` (linked trade events and trade views per page, default `10`, max `100`), `cursor` (`links.nextCursor`) and `backerLimit` (default `10`, max `50`). The first page carries `thesis` and `backers` (counting first, then by weight, each with up to 3 reasons and `reasonsTotal`; only counting backers on a live thesis, every backer it had on an ended one); on later pages `thesis` and `backers` are `null`. A reason's `source.messageId` hydrates with `list_messages` `ids`. The first page can also carry `contextNote` (`text`, `checkedAt`, `citations`): what the newest check, a web search about the thesis, found. It is absent when there is none. A thesis a check ended has `end.check.citations`. Both are untrusted web text. An ended thesis can read live again later, so read it again rather than rely on an earlier end.

`give_thesis_feedback`: the one thesis tool that writes. Accepts exactly one of `thesisId` and `assetId` (with `category: missing_thesis` for a missing thesis), `rating` (`up`, `down`), and optional `category` (`wrong_side`, `wrong_merge`, `off_topic`, `stale`, `missing_thesis`, `other`) and `comment` (the user's own words, at most 1,000 characters). Returns `{ recorded: true, thesisId, assetId }`. Each call adds a record. Errors: `INVALID_ARGUMENT` (both or neither target), `THESIS_NOT_FOUND`, `ASSET_NOT_FOUND`, `FEEDBACK_UNAVAILABLE`.

The four thesis tools need `theses.read`, which comes with `messages.read` and `stats.read`. Without it they return `Missing required permission: theses.read, which comes with messages.read and stats.read`. A call that passes the permission and argument checks uses one operation of the MCP quota, feedback included.

`list_positions` — accepts `positionIds` and returns `timeBasedPerformances` for `1D`, `7D`, and `30D`; each window exposes `status` and `returnPercentage` only.

`rank_traders` — accepts `metric` (`event_count` default, `position_count`, `win_rate`, `avg_return`, `median_return`, `sharpe_ratio`), optional `assetIds`, `direction`, `timeBasedPerformanceWindow` (default `30D`), `minPositions` (default `3`), `startTime`, `endTime` (default the 12 calendar months ending at the applied UTC `endTime`), and `limit` (default `10`, max `50`). Results are bounded with no cursor; `meta.totalCandidates` reports how many traders qualified. Performance rows expose sampled and scored coverage. Structurally invalid combinations return requested and resolved values plus valid alternatives. The tool does not alter the request. Choose an alternative, retry explicitly, and disclose the change.

`summarize_message_activity` — accepts `groupBy` (`trader` default, `none`), `interval` (`hour`, `day` default, `week`), `eventTypes`, `traderIds`, `startTime`, `endTime` (default last 7 days), and `limit` (default `10`, max `50`). Returns per-group totals plus per-bucket `messageCount`/`eventCount`, and `meta.totalMessages`/`meta.totalEvents` across all groups. Window/interval combinations above 168 buckets per group are rejected — widen the interval or narrow the window and retry.

## Resources

The server exposes its own guidance as MCP resources. Read them when the connected host surfaces resources; they are the live source of truth for behavior:

- `centaur://partners-api/filter-guide` — grounding, failure handling, history and relative-time resolution, pagination, and per-tool visibility rules. It carries no timestamp of its own; anchor relative-time phrases on `meta.serverTime` from your most recent tool result, and on your own current UTC time only before the first result.
- `centaur://partners-api/capabilities` — the server tool inventory, the read scope each tool requires, and connection and auth details. It is the same static text for every caller, not a per-key entitlement list.

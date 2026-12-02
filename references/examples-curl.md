# Curl Examples

## Recent feed activity

```bash
curl -s 'https://api.centaur.io/v2/feed?limit=20' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Poll the feed for new activity

```bash
curl -s 'https://api.centaur.io/v2/feed?since=<nextCursor>' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

Pass the newest `meta.nextCursor` as `since`; returned groups are whole-group upserts, so replace previously seen groups by `id`.

## Feed with trade events and trade views

```bash
curl -s 'https://api.centaur.io/v2/feed?kinds=trade,view&limit=20' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

Each group has `events` and `views`. Without `kinds`, `GET /v2/feed` returns trade events only.

## A trader's trade views on one asset (beta)

```bash
curl -s 'https://api.centaur.io/v2/views?traderIds=<trader-id>&assetIds=<asset-id>&limit=20' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

A trade view is what the trader thinks, not a trade. Requires `views.read`.

## The top long theses on stocks

```bash
curl -s 'https://api.centaur.io/v2/theses?assetClass=stocks&side=long&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

Ranked by importance. Pass a thesis `id` to `GET /v2/theses/{thesisId}` for its backers and reasons. Requires `theses.read`, which comes with `messages.read` and `stats.read`.

## Trader activity with a minimum position count

```bash
curl -s 'https://api.centaur.io/v2/traders/activity?sourcePlatforms=X&minPositionCount=5&startTime=2026-03-01T00:00:00.000Z&endTime=2026-03-31T23:59:59.999Z&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Recent events

```bash
curl -s 'https://api.centaur.io/v2/events?limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Messages in a time window

```bash
curl -s 'https://api.centaur.io/v2/messages?sourcePlatforms=X&startTime=2026-03-01T00:00:00.000Z&endTime=2026-03-07T23:59:59.999Z&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Hydrate source messages by ID

```bash
curl -s 'https://api.centaur.io/v2/messages?ids=<source-message-id>&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

Use a Source Message ID returned by a message row `id` or event `messageId`.

## Generated Channel Narrative Summaries for a UTC day

```bash
curl -s 'https://api.centaur.io/v2/channel-summaries?startTime=2026-05-09T00:00:00.000Z&endTime=2026-05-10T00:00:00.000Z&limit=50' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Generated Aggregate Narrative Summaries for a UTC day

```bash
curl -s 'https://api.centaur.io/v2/aggregate-summaries?startTime=2026-05-09T00:00:00.000Z&endTime=2026-05-10T00:00:00.000Z&limit=50' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Position history

```bash
curl -s 'https://api.centaur.io/v2/positions?positionIds=9001,9002&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Most active traders of the last 7 days

```bash
curl -s 'https://api.centaur.io/v2/traders/rankings?metric=event_count&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Best 7D win rate over positions opened in a bounded window

```bash
curl -s 'https://api.centaur.io/v2/traders/rankings?metric=win_rate&timeBasedPerformanceWindow=7D&startTime=2026-06-01T00:00:00.000Z&endTime=2026-07-01T00:00:00.000Z&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Daily message and event volume per trader

```bash
curl -s 'https://api.centaur.io/v2/activity-summaries?groupBy=trader&interval=day&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Forward pagination

```bash
curl -s 'https://api.centaur.io/v2/events?limit=25&cursor=<nextCursor>' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

## Resolve a trader and read its messages

```bash
curl -s 'https://api.centaur.io/v2/traders?search=greekslivenews2&limit=10' \
  -H "x-api-key: $CENTAUR_API_KEY"

curl -s 'https://api.centaur.io/v2/messages?traderIds=<returned-trader-id>&limit=20' \
  -H "x-api-key: $CENTAUR_API_KEY"
```

Use the selected directory result's `id`. Message access requires its own scope and visibility.

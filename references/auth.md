# Auth

Centaur uses different auth patterns by surface.

## Headers

- Official Claude and ChatGPT installs: OAuth, available to active, email-verified signed-up users
- REST: `x-api-key: <api-key>`

## Access shape

- API keys are self-serve REST credentials and do not require manual approval.
- One key format works across the whole read surface — the feed, events, trade views (beta), messages, Generated Aggregate Narrative Summaries, Generated Channel Narrative Summaries, positions, discovery, stats, trader rankings, activity summaries, and theses — though individual reads can still be scope-gated by the server.
- Trade views (beta) need `views.read` on `GET /v2/views` and `list_views`. The feed carries trade views under `feed.read` without `views.read`. Keys and AI clients that could read events when trade views were released got the scope automatically. One that still gets `403` on the views read lacks the scope: create a new key, or reconnect the client and approve the scope.
- Theses need `theses.read`, which comes with `messages.read` and `stats.read`: a key or AI client that holds both reads theses. No key or consent screen offers `theses.read` on its own. A `403` or missing-permission error on a thesis read means the key or connection lacks one of the two scopes.

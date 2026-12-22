# Sales Signals rules reference

The engine's own docs are in the tool descriptions. Read them when a field isn't covered here, and trust the current schema over this file.

## How a person is placed

- **Board membership.** A board with `domains` reads only page views on those hosts (keys drop `www.`). Someone with no views there isn't on the board at all, and every page rule ignores views elsewhere. A board with `conditions` holds only people who meet them.
- **Stages** are listed lowest first. They're tried from the highest down; the first whose `conditions` hold wins. The one `cold` stage has no conditions and catches everyone else. There's at most one `hot` and one `customer` stage.
- **Hysteresis.** As activity and fading change scores, someone already in a stage stays until their score or half is more than 3 points under its threshold. Moving up always uses the real score. A rules save re-sorts everyone by the thresholds as written, with no buffer, and previews show the same; even a small threshold change moves people.
- **Exclusions** come before everything. An excluded person keeps their placement frozen and doesn't move.

## Score

- Each enabled signal adds its `points` to **fit** (who they are) or **interest** (what they do). Each half stops at 50, so the score runs 0 to 100. <!-- rule: board.half_max = 50 -->
- **Fit never fades**: enrichment, tags, contact fields, segments. **Interest fades** over the board's `fadeDays` (7, 14, 30, 60 or 90), halving every third of that window but never slower than every 18 days. 60- and 90-day boards therefore fade at the same speed.
- A segment signal marked `kind: "interest"` fades from when the person chose that answer. Use this for timing answers ("need help now").
- A tag signal never fades, whatever its kind, because tags carry no date. A dated tag family (`attended-<event>-<date>`) is how you get recency from tags.
- An interest-only board tops out at 50. Leave headroom for fading: a stage at interest 45 holds only people active very recently.
- `ceiling` on the board says what its signals can reach. `warnings` names stages that ask for more.

## Page values

`pages: {score: true, values: {"host/path": points}, excluded: ["host/path"]}`

- With `score` on, every viewed page adds its value to interest. A repeat view adds 25% more, up to 2× the value, and the points fade like any signal.
- A page's value is Righty's judged value unless `values` overrides it. `get-sales-signals-pages` lists each page's exact key, judged value and current override; take keys from there. Overrides run −30 to 50 points. The tier that `page_intent` rules read follows the points: 24+ high, 12 to 23 medium, 1 to 11 low, 0 none, below 0 negative.
- Zero out pages everyone sees that say nothing about buying: legal pages, `/404`, preference updates, generic thank-you pages. Use `excluded` only for pages that shouldn't count as visits at all.
- Pages are judged as the page map builds. Overrides apply immediately.

## Condition shape

A set is `{any: [...]}`, `{all: [...]}` or `{none: [...]}`, and sets can nest. Leaves used most for pipelines:

| Leaf | Fields | Notes |
| --- | --- | --- |
| `page` | `value` (`host/path`), `min`, `days` | Views of one page. The key must match exactly: lowercase, no `www.` |
| `page_match` | `value` (pattern), `min`, `days` | Different pages matching; `*` is one path segment, `**` any number |
| `page_intent` | `value` (`high`, `medium`, `low`, `negative`), `min`, `days` | Different pages at that tier on this board |
| `goal` | `value` (goal name or ID), `min`, `days` | Goal conversions |
| `visits`, `read_closely`, `answered`, `email_click` | `min`, `days` | Counted behaviour. `count_op` (`gte`, `lte`, `equals`) with `min: 0` and `equals` means "none in the window" |
| `tag` | `values`, `match` (`any`, `all`, `none`) | Exact names, case-insensitive. No wildcards |
| `segment_id` | `values` (segment IDs) | Current answers. Use this rather than `segment` by name: names like "Yes" repeat across groups |
| `score`, `fit`, `interest` | `min` | Only in stage and board conditions |
| `company_employees` | `min`, `max` | Enrichment. People not looked up yet hold none of these facts |
| `person_title`, `company_industry`, `company_country` | `operator`, `values` | `contains` holds when the text contains any of the values |

## Patterns

Tag names below are placeholders. Use the account's exact names.

**Started an application but didn't finish it** (for the hot stage):

```json
{"all": [
  {"fact": "tag", "match": "any", "values": ["application-step1-<cycle>"]},
  {"fact": "tag", "match": "none", "values": ["application-step2-<cycle>", "application-step2-<cycle>-scholarship"]}
]}
```

**Accepted or applied but not paid.** List the accepted and applied tags. The customer stage sits above hot, so anyone who paid lands there instead.

**On a waitlist and active again.** Waitlist tags never fade, so pair them with recent behaviour:

```json
{"all": [
  {"fact": "tag", "match": "any", "values": ["interest-<offer>-<cycle>"]},
  {"fact": "page_match", "value": "example.com/course/**", "min": 1, "days": 14},
  {"fact": "visits", "min": 2, "days": 14}
]}
```

**Past buyer or strong fit, active now:** `{"all": [{"fact": "fit", "min": 20}, {"fact": "interest", "min": 30}]}`. Pair it with a past-buyer fit signal of about 20 points.

**Interest gated by a key page** (keeps launch-week browsing out of high intent):

```json
{"all": [
  {"fact": "interest", "min": 40},
  {"any": [
    {"fact": "page", "value": "example.com/pricing", "min": 1, "days": 14},
    {"fact": "page", "value": "example.com/apply", "min": 1, "days": 14}
  ]}
]}
```

**Repeat views scaled to traffic:** 3+ views in 14 days for a page every email links to; 2+ for a rare, high-ticket page.

## Signal budget (a starting point)

| Half | Signals | Points |
| --- | --- | --- |
| Fit | Past buyer | ~20 |
| Fit | On a current waitlist | ~10 |
| Fit | Survey: leads people, founder or executive, senior title, company size | 3 to 8 each |
| Interest | Clicked an application or booking goal | ~20 |
| Interest | Repeat views of a key page | ~12 |
| Interest | Timing answer (urgent) as `kind: "interest"` | ~8 |
| Interest | Visits, emails clicked, closely read, answered | 5 to 6 each |
| Interest | No visit in 3 weeks | about −15 |

Points beyond 50 in a half are wasted, so spread them so different people can reach a stage different ways.

## Draft shape

`get-sales-signals-draft` returns `definition.boards[]`. Each board has `id`, `name`, `type`, `typeSource`, `deepLookupSource`, `ruleText`, `conditions`, `domains`, `goal`, `sync`, `pages`, `fadeDays`, `stages[]` and `signals[]`:

- Each stage has `id`, `name`, `role`, `color`, `deepLookup`, `ruleText`, `conditions` and `automations`.
- Each signal has `id`, `name`, `points`, `kind`, `enabled`, `ruleText`, `conditions`, `fadeDays` and `overrides`.

Edit a copy of what you read and send it back whole. An optional key you leave out is saved as empty: a missing board `conditions` widens who is on the board, and a missing `goal` changes its page values. Leaving a board out archives it when the draft is saved.

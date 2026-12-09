# Dynamic reports

A dynamic report re-renders itself on a schedule from fresh data and publishes each new
version on its own. You write **render code** (Python) and **data specs**; ADMOS fetches
the data, runs the code in an offline sandbox, uploads the HTML and, once a person has
approved the first version, publishes later versions automatically.

Use this flow only when every number in the report comes from:

- **ADMOS analytics**: the aggregate tables, or raw bid events in the Iceberg archive
  when the aggregates can't answer the question, or
- **the publisher's own Ad Manager network**.

Anything else (numbers pasted in, spreadsheets, other systems, hand-written analysis)
stays a static report: the main flow in `SKILL.md`.

All the rules in `SKILL.md` still apply. In particular: ids come from a lookup, nothing
is approved without an explicit yes, and you never read report output into the
conversation. Two more:

- **You never see the data.** The render code is written against the column names in
  the specs and tested on made-up rows. Real rows reach only the sandbox.
- **Specs never name a publisher or site.** ADMOS adds the report's own site to every
  query, and a spec cannot reach another one.

## 1. Build the data specs

Do this for each dataset the report needs (at most 8):

1. **Analytics question.** Call `check_report_query` with an intent:

   ```json
   {"id": "revenue_by_day", "metrics": ["revenue", "impressions"], "dimensions": ["day"],
    "filters": [], "window": {"unit": "days", "count": 7}}
   ```

   Use the aggregate catalog names (revenue, impressions, ecpm, fill_rate, day, hour,
   country, device, bidder, ad_unit ...). The answer says where the query runs:
   - `target: "clickhouse_aggregate"`: use the returned `spec` as it is. It carries the
     canonical names, and rows use them as keys (`revenue` becomes `sum_revenue`,
     `impressions` becomes `total_impressions`).
   - `code: "needs_raw_form"`: the aggregates don't cover a name or the window, and
     `missing` says which. Send the same intent again with `raw`, the question as an
     Iceberg spec, and use the returned spec:

     ```json
     {"source": "iceberg", "id": "revenue_by_country", "event_types": ["agg_adunit"],
      "measures": [{"fn": "sum", "column": "cpm", "alias": "cpm_sum"}],
      "dimensions": ["countryName"], "order_by": "cpm_sum",
      "window": {"unit": "days", "count": 30}}
     ```

     `cpm` is a price per 1,000 impressions, so a sum of it is **not** revenue: divide
     `cpm_sum` by 1000 in the render code and label it "estimated revenue".

     An event type that does not exist returns nothing, not an error. Common ones:
     `agg_adunit` (one per ad unit auction, with the winning `cpm`), `pbs_agg_adunit`,
     `mile-bidder-bids`, `mile-bidder-win-notify`, `adunit_view`, `pageview`, `session`.

     Visitor and request identifiers (`ip`, `ua`, `userID`, `sessionId`, `pageViewID`,
     `auctionID`, `uuid`, `referrerURL`) are never allowed. `countryName` holds ISO
     codes (US, CA).
   - Never assume a raw column equals an aggregate metric. The aggregates come from a
     loader with its own logic. When a raw number stands in for one, say so in the
     report.
2. **Ad Manager question.** Write the spec directly. Whole days only, from the site's
   own network, always filtered to the site's ad units:

   ```json
   {"id": "gam_by_day", "source": "gam", "dimensions": ["DATE"],
    "columns": ["TOTAL_LINE_ITEM_LEVEL_IMPRESSIONS", "TOTAL_LINE_ITEM_LEVEL_CPM_AND_CPC_REVENUE"],
    "window": {"unit": "days", "count": 7}}
   ```

   - At most 4 dimensions and 8 columns a spec; for more breakdowns, use more specs.
   - The window ends yesterday. Add `"include_today": true` to end it with today so far
     (the window `count` then includes today, so 2 is yesterday and today). Today is not
     over and its last hours fill in late; the result says so in `meta.partial_day`, and
     the report should label that day as partial.
   - Revenue columns come in micros: divide by 1,000,000 for the currency amount.
   - Not every column goes with every dimension. Ad Manager refuses the combination
     (`gam_refused`, with its reason): `TOTAL_AD_REQUESTS` is refused by `DATE`, `HOUR`,
     `AD_UNIT_NAME` and `COUNTRY_NAME`, where `TOTAL_PROGRAMMATIC_ELIGIBLE_AD_REQUESTS`
     works.
   - Hourly rows add up fast: hour by country is about 7,500 rows a day for a large
     site, and one run's data is capped at 16 MB. Keep hourly breakdowns to a few days
     and add a spec without `HOUR` for the longer history.

**What a spec can return.** A grouped aggregate query returns at most 500 rows, an Iceberg
one its `limit` (default 1,000). More rows than that is refused (`result_truncated`)
rather than cut, because the missing rows are usually the newest days. Use fewer
dimensions or a shorter window, or ask for a top list on purpose: `order_by` one of the
spec's own metrics or measures, with a `limit` (ordering by a day or a name does not
count). For a headline total next to a breakdown, use a second spec without dimensions;
never add up the rows of a top list (`meta.truncated` is true there). A total over no
events comes back as no row, not as zeros.

**Ad Manager** is refused (`gam_shared_ad_units`) on a site whose root ad unit other sites
share: the figures would be all of theirs. Use the analytics sources there. It is also
refused (`gam_no_ad_units`) on a site with no root ad units set in ADMOS; an ADMOS admin
sets them (the site's own top-level ad units), then the report can be created.

**When the data is there.** A run waits until the loader is done: an hourly window ends at
the last loaded UTC hour (usually 10 to 35 minutes after it ended; archive hours arrive
within about four hours), and a daily window waits for yesterday's last hours. A run that
waits shows `data_not_ready` and is tried again every ten minutes. A scheduled version is
held for a person when a spec returns nothing although it did before, or when the
warehouse lost an hour for good (`meta.missing_hours`).

Windows are relative to each run, for example "the last 7 days". Aggregate windows cover
at most 119 complete days (the 120-day retention is rolling), daily rollups plus the
recent hourly rows; longer questions go to Iceberg. Grouping or
filtering by `hour` works only within 15 days; beyond that `check_report_query` sends the
question to Iceberg. Ad Manager windows are complete days in the network's own time zone,
or end with today so far with `include_today`.
A dynamic report's expiry is fixed when it is created and is never extended.

## 2. Write the render code

The code runs offline in the sandbox, with pandas, NumPy, SciPy and matplotlib
available. It has up to 30 minutes.

- It reads `/inputs/input_1.json`:

  ```json
  {"report": {"report_id": "...", "title": "...", "publisher": "...", "site": "...",
              "generated_at": "2026-11-25T06:00:00Z"},
   "data": {"<spec id>": {"rows": [{...}, ...],
                          "meta": {"source": "...", "row_count": 7, "truncated": false,
                                   "start": "...", "end": "...", "grain": "day"}}}}
  ```

- It writes exactly one file, `/workspace/report.html`. The viewer rules from step 1
  of `SKILL.md` apply: one self-contained file, charts embedded as `data:` PNG or SVG
  (matplotlib to `BytesIO` to base64), no CDN, fonts or `fetch`.
- Read column names from the rows; don't hard-code them where you can avoid it.
- Handle zero rows: say "no data for this period" rather than failing.
- Escape every value you put into HTML (`html.escape`).
- **Test it locally first**, on made-up rows that use the spec's names. Write a fake
  `input_1.json`, run the code, then check the output with `check-report.sh`. Don't put
  real data into the fake input.

## 3. Confirm, then create

After the publisher and site confirmation (step 2 of `SKILL.md`), show the plan and ask
for a yes:

> **Dynamic report** for **Acme Media** (acme.com): "Weekly revenue"
> Data: `revenue_by_day` (analytics aggregates, last 7 days), `gam_by_day` (Ad Manager,
> last 7 days)
> Schedule: every Monday at 06:00 Europe/London · visible until 2027-02-23
> The first version waits for your approval. Later versions publish automatically
> while the code and data stay unchanged and the safety scan is clean; anything else is
> held and tech@mile.tech is emailed. (yes / no)

**Schedules.** `frequency` is one of:
- `every_minutes`, with `interval_minutes` from 5 to 720: runs on the multiples of the
  interval in UTC (every 10 minutes = :00, :10, ...). It takes no `time` or `timezone`.
  This is the fastest allowed. A run starts up to 2 minutes late, and a run that takes
  longer than the interval delays the next one. Use it only when the data really changes
  that often: every run publishes a new version.
- `twice_daily`: every 12 hours from `time`.
- `daily` or `weekdays`.
- `weekly`, with `weekday`: 0 = Monday.
- `monthly`, with `month_day`: 1-31; short months use their last day.

Every schedule except `every_minutes` also has `time` (`HH:MM`, wall clock) and
`timezone` (IANA name).

Then call `create_dynamic_report` with `publisher_id`, `site_id`, `title`,
`render_code`, `specs`, `schedule` and optionally `expires_in_days`. The expiry is fixed
when the report is created and is never extended, and nothing runs after it.

## 4. The first version

The first run is usually ready within 2 to 5 minutes. Poll `get_dynamic_report` every
30 seconds or so until the newest run is no longer `queued` or `running`:

- `held`: version 1 is uploaded and waits for approval. Continue with steps 4 and 5 of
  `SKILL.md`: `get_report_status`, size, hash and warnings, the preview link, and an
  explicit yes before `approve_report`. Approving starts the schedule. The operator can
  instead approve in the ADMOS UI (report page → *Review and approve*); if they prefer
  that, give them the report link and stop. Don't call `approve_report` as well.
- `failed`: show `error_code` and `error_detail`. For example, `render_failed` and
  `render_no_output` come with the Python traceback, and `iceberg_query_failed`,
  `iceberg_busy` or `gam_not_configured` with the source error. Fix
  the code or specs with `update_dynamic_report`, and a fresh first version is
  rendered. Failures are retried twice, ten minutes apart, before a run counts as
  failed.

## 5. Running it

- **Change the code or the specs**: `update_dynamic_report`. This needs approval again:
  a new first version is rendered and held, and the schedule stops until then.
- **Change only the schedule**: `update_dynamic_report` with `schedule`. No new approval
  is needed.
- **Pause, resume, stop or run now**: `control_dynamic_report`. `stop` is final; to
  restart, create a new report. The published version stays live in every case.
- **Status**: `get_dynamic_report` returns the state, the schedule, the next run and the
  last runs. Each run has its outcome, row counts and, for held or failed runs, the
  reason.
- Staff can do the same from the report's page in ADMOS. The Reports list has a
  Static / Dynamic filter, and the report page has a Schedule card and the run history.

A scheduled version is held instead of published if:
- the code or specs changed since the approval;
- the upload scan reports any warning; or
- the report names another publisher or site.

A person then approves that version with `approve_report`, after an explicit yes, as in
`SKILL.md`.

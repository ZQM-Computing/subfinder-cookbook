# Own-domain inventory with Subfinder

This page describes a defensive operating pattern for Subfinder: passive subdomain discovery from public sources for a domain the operator owns. It is
written for operators reviewing their own attack surface. It does not describe
how to investigate, probe, or collect information about systems belonging to
anyone else, and every example identifier in this cookbook is synthetic, using
reserved example domains and documentation address ranges.

## Authorization and scope record

Before any run, write down the scope in a record that a reviewer can audit
later. Name the assets in scope by identifier, the person or team that owns
them, the approver who authorized the review, the date range in which the
review may run, and the question the review is meant to answer. Authorization
to review one domain or address range does not extend to a subsidiary, a
vendor, a customer, or a similarly named organization; each needs its own
record. If ownership of an identifier cannot be established from the asset
register, registrar account, or cloud account, leave it out of scope until it
can. Keep the scope record with the results, because findings without their
authorization context cannot be shared, retained, or defended later.

## Building the own-asset inventory

Compare passive discoveries against the authoritative DNS zone export and the asset register, and record each name with its reporting source, first-seen date, current resolution status, and internal owner. The defensive purpose is completeness of the organization's own inventory: marketing microsites, vendor-delegated names, and forgotten test hosts are exactly the names that escape patching and certificate renewal, so the inventory, not the discovery count, is the deliverable.

## Rate limits and source etiquette

Public sources and APIs are shared infrastructure with published limits.
Configure conservative request rates, honor provider quotas and terms, cache
results instead of re-querying, and stop when a source signals throttling
rather than retrying aggressively. API keys belong in the operator's secret
store, never in this repository, in shell history shared with others, or in
result files; record only that a keyed source was enabled and who owns the
key. Schedule recurring reviews at a cadence the sources can sustain, and
prefer a complete review of a narrow scope over a partial sweep of everything.

## Data handling and retention

Results describe the organization's own exposure, which makes them sensitive
even though every input was public. Store them with access limited to the
teams that own the findings, encrypt them at rest where the platform supports
it, and set a retention period tied to the review cadence: long enough to diff
against the next review and to prove a finding was remediated, short enough
that stale inventories do not accumulate. Redact personal data that is not
needed for remediation before sharing summaries, and never publish raw result
files. When retention expires, delete results and the scope record together,
or archive both under the same access rules as incident records.

## Validation against known assets

Validate with known names that must be found, including the apex and a long-lived service name, and with a retired name that should appear only as historical if it appears at all. Confirm the offline normalization pattern in this cookbook parses the output format in use, and record which providers were enabled, because a keyless run and a fully keyed run are different instruments.

## False-positive triage

Certificate-transparency history, stale aggregator data, and wildcard DNS produce names that never existed or no longer resolve. Triage into confirmed-owned, vendor-managed, retired, or not-ours using the zone export and resolution checks from the organization's own resolver, and keep dismissed candidates with their dismissal reason for the next comparison.

## Failure modes

Providers rate-limit, change APIs, or require keys that expire, and result volume varies sharply by provider set. Log provider configuration without key values, run duration, and per-source counts where available, and treat a sudden drop in discoveries as a source-health question before treating it as a smaller attack surface.

## Reporting

Report findings as inventory deltas with owners and dates: what is newly
visible, what disappeared, what remains unexplained, and what was confirmed
expected. State coverage honestly, including sources that failed, quotas that
truncated results, and scopes that were excluded. A short report that a
service owner can act on is worth more than a raw dump, and every unexplained
item should leave the review with a named owner and a follow-up date. Close
the loop by re-running the same scope after remediation and recording that
the finding is gone, rather than assuming the fix worked.

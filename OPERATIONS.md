# OPERATIONS

Everything runs on GitHub Actions in `theguysaccount/america-v2-civic-evidence-network`. No human has a job here.

- Live: https://data.americav2.org/ (since 2026-11-22). It sits beside the original and never replaces it.
- The original: https://www.americav2.org/spokes/audit-line (a server app behind a Vercel proxy). Not touched.
- The old staging address, https://theguysaccount.github.io/america-v2-civic-evidence-network/, redirects to the live one.

## Automated jobs

| Workflow | When (UTC) | What it does | How it fails safely |
|---|---|---|---|
| **Refresh and deploy** `refresh.yml` | Tue 06:19 and Fri 06:43; every push to `main`; by hand | 1. `auditline.refresh`: for each publisher, robots.txt, then its official export (HHS OIG, DOT OIG); compare with the last file and append every change to `data/events/`; check that the tracker link and one per-report link still open; ask each publisher that is *not* covered for its robots.txt, once, to record how it answers. 2. Tests. 3. Build. 4. Share cards. 5. Guard. 6. Headless-Chrome check of search. 7. Commit `data/`. 8. Deploy. 9. Check the live site. A push skips step 1. | Each publisher is handled alone. Unreachable: tried three times, then its last good records stay. Refused (robots.txt, 401/403/406/429, a bot-check page): accepted, never retried or worked around. A file that fails the quality gates or lists 30% fewer recommendations is rejected. In every case pages keep showing the date of the last good file, and `data/status.json` says why. Any failure in steps 2 to 6 stops before deploy, so the last good site stays live. |
| **Weekly self-test** `selftest.yml` | Sun 08:37; by hand | Tests; live site: key pages and about 40 recommendation pages taken from the live search index (each must show the status the index lists and a read date); the live staged/indexed state must match the configuration; `refresh --check-fresh` (fails if a publisher has had no successful read in 16 days). If the live build is over 200 hours old or a publisher's copy is stale, it starts **Refresh and deploy**. Keep-alive. | Read-only apart from starting a refresh. A failure emails the repository owner. |
| **Tests** `test.yml` | Pull requests, other branches | Tests on Python 3.9 and 3.12, build, guard, browser check. | Never deploys. |

**Safe to re-run.** A publisher read successfully in the last 20 hours is not asked again (`min_hours_between_reads`),
and reading an unchanged file records nothing. Running the workflow twice in a row only rebuilds.

**Keep-alive.** Each read commits `data/status.json`, which keeps the schedules alive. As a backstop every scheduled
run calls `.github/scripts/keepalive.sh` (re-enables workflows GitHub paused for inactivity; empty commit after 45
quiet days).

**GitHub skips scheduled runs on this account.** Two read slots a week and the self-test's stale check mean no run
has to fire at a set time. The times in the table are the earliest a run can start, and a new or changed schedule can
take hours to start at all: on 2026-11-10 the first scheduled runs of both workflows started about eight hours after
their schedules were last pushed. Both passed.

## What to watch
- **Actions → Refresh and deploy.** Red means the site was not updated; the previous site is still live. The failing
  step says why. Guard prints each problem.
- **`data/status.json`** (also shown on the site's Coverage page): per publisher `outcome` (`ok`, `refused`,
  `unreachable`, `rejected`), `retrieved_at` (last good file), `note`, `refused_since`, `links`.
  - `refused` for more than two weeks means the publisher now blocks automated readers. Do not work around it. Move
    it from `COVERED` to `NOT_COVERED` in `auditline/sources.py`; its pages stay, with their last read date.
  - `rejected` means the export's columns changed. Fix the parser in `auditline/sources.py` against the new file and
    add a fixture to `tests/`.
  - `links.report_link` not `ok` means the publisher changed its tracker addresses. Pages already fell back to the
    tracker's front page; update `report_url` in the parser.
- **A burst of events** in `data/events/<publisher>.json` after a publisher reformats text or dates. They are real
  differences between files, and the changes page shows them as such.
- **Size.** About 8,200 pages and 127 MB today; GitHub Pages allows 1 GB. Each new publisher of similar size adds
  about 60 MB.
- **A deploy that times out.** On 2026-11-10 one deploy sat in "syncing_files" for ten minutes and timed out; the
  previous site stayed live and a re-run took under a minute. The deploy job now offers the same build a second time
  before failing. If both attempts fail, re-run the failed job from the Actions tab.

## Manual levers
- **Run now:** Actions → Refresh and deploy → Run workflow. Untick "refresh" to only rebuild; tick "force" to ask
  the publishers again inside the 20-hour window.
- **Locally:** `python3 -m auditline.refresh --only hhs-oig --force`, then commit `data/`.
- **Add a publisher:** an entry in `COVERED` and a parser in `auditline/sources.py`, plus fixture tests. It must offer
  an official export and answer the job's honest request.
- **Limits:** `config/site.json` (`min_quality`, `max_shrink`, `stale_after_days`, `min_hours_between_reads`).

## Where the site lives, and how to move it

**Standing rule: never replace, only build on top.** This site goes beside the original on a name of its own. Nothing
here points the original's hostnames at this site or redirects the original's pages to it, and no step below asks for that.

Current state, checked 2026-11-22:
- `americav2.org` uses SiteGround nameservers (`ns1/ns2.siteground.net`). Its zone has
  `CNAME  data  →  theguysaccount.github.io.`
- This repository's Pages custom domain is `data.americav2.org`. The certificate is approved and HTTPS is enforced.
- The repository variables `SITE_URL=https://data.americav2.org` and `SITE_INDEXABLE=true` are set. `SITE_URL` is now
  optional (see below) and not wrong. `SITE_INDEXABLE=true` is what makes the site indexable.

**One setting moves the site: the Pages custom domain.** Every workflow run asks GitHub which address the site is
served at (`.github/scripts/site-url.sh`) and builds each link, canonical, feed, embed snippet, robots.txt and the
sitemap for it. The repository variable `SITE_URL` is used instead when it is set, so it must never disagree with the
Pages setting: delete it, or change both in one sitting.

To move the site to another name, say `<name>.americav2.org`:

1. **DNS**, in the original domain's zone (SiteGround → Site Tools → Domain → DNS Zone Editor, zone `americav2.org`): add
   `CNAME  <name>  →  theguysaccount.github.io.`
   Change nothing else. This Mac's resolver caches, so check from outside it:
   `curl -s "https://dns.google/resolve?name=<name>.americav2.org&type=CNAME"`
2. **Pages custom domain:**
   `gh api -X PUT repos/theguysaccount/america-v2-civic-evidence-network/pages -f cname=<name>.americav2.org`
3. **Wait for the certificate, then enforce HTTPS.** Repeat the first command until it prints `approved`:
   `gh api repos/theguysaccount/america-v2-civic-evidence-network/pages --jq .https_certificate.state`
   `gh api -X PUT repos/theguysaccount/america-v2-civic-evidence-network/pages -F https_enforced=true`
4. **Remove the override**, so the address comes from the Pages setting:
   `gh variable delete SITE_URL -R theguysaccount/america-v2-civic-evidence-network`
5. **Rebuild for the new address:**
   `gh workflow run "Refresh and deploy" -R theguysaccount/america-v2-civic-evidence-network -f refresh=false`
   From step 2 until this run finishes, the new name serves the old build, whose stylesheet and links still point
   at the old address. Do steps 2 to 5 in one sitting.
6. **Check:**
   `gh workflow run "Weekly self-test" -R theguysaccount/america-v2-civic-evidence-network`
   It fails if the live pages, robots.txt or sitemap are not what this repository is configured for.

To go back to the github.io address: clear the custom domain with
`gh api -X PUT repos/theguysaccount/america-v2-civic-evidence-network/pages --input - <<< '{"cname":null}'`, delete the `SITE_URL` and `SITE_INDEXABLE`
variables, run step 5, then remove the DNS record. Without `SITE_INDEXABLE` the copy is staged again.

## What search engines may index

- **One switch: the repository variable `SITE_INDEXABLE`.** It is `true` today, so the site is indexable. Without it
  the copy is staged: every page `noindex`, robots.txt disallowing everything, no sitemap, IndexNow skipped
  (`"indexable": false` in `config/site.json` is that default). Moving the site's address does not touch this.
  To take the site out of search: `gh variable delete SITE_INDEXABLE -R theguysaccount/america-v2-civic-evidence-network`, then run step 5 above.
- **Pages the original already serves stay `noindex` when the site is live.** They also stay out of the sitemap and
  are never sent to IndexNow, and each shows a line that points to the original. They are listed in
  `config/site.json` under `duplicates_of_original`, each with the original's page. Today: the home page, search,
  evidence rules and about, because the original has its own landing page with search and its own standards page.
  Every other page carries HHS OIG and DOT OIG records the original does not publish (it showed 19 Oversight.gov
  recommendations for five other offices on 2026-11-22).
- **When the original starts serving something this site indexes**, such as its own page per HHS OIG recommendation,
  add that path to `duplicates_of_original` and push. A key ending in `*` covers every path under it. The guard
  refuses an indexable build in which a listed duplicate is indexable or in the sitemap, or an indexable page is
  missing from the sitemap.

## Keys Jack can turn later

1. **Another name for the site.** Above. Other owned names that fit a later section: `stateauditor.org` (state audit
   findings; must not look like an official office), `proofofstate.org`.
2. **GAO, State OIG and Oversight.gov.** Needs a human because all three refuse automated readers (GAO and State OIG
   answer 403, Oversight.gov 406, checked weekly and shown on the Coverage page), and this project does not disguise
   its reader or use a browser to get round a refusal. Ways in, in order of preference:
   - Ask the publisher for a sanctioned feed, or permission for this job's User-Agent: GAO's public contact for the
     recommendations database; CIGIE for Oversight.gov; the State OIG webmaster.
   - Have a person download the export in a browser on a schedule and commit it under `inbox/<publisher>.csv`. The
     parser for that file is not written: it has to be written against a real file, with fixture tests, like the two
     in `auditline/sources.py`. A hand-fed publisher must be labelled as such on its pages, with the download date.
   If a publisher starts answering, the Coverage page's weekly check shows "answers" and it can be added like any other.
3. **Money: private watchlists.** One marked slot ("Paid service") on every recommendation page, off until
   `gh variable set WATCHLIST_URL --body "https://<service>" -R theguysaccount/america-v2-civic-evidence-network`.
   GitHub Pages is non-commercial, so the service itself (Stripe, email, accounts) must live on other hosting. The
   per-office feeds and `data/<publisher>.json` (records plus events) are what such a service would read.
4. **Analytics.** `gh variable set GOATCOUNTER_URL --body "https://<code>.goatcounter.com/count" -R …` after creating a
   GoatCounter site (needs an account). Without it the site counts nothing.
5. **More publishers.** A scheduled Claude routine could look, monthly, for another inspector general that offers an
   official export and answers an honest request, and open a pull request with the `COVERED` entry, parser and
   fixtures. Nothing here depends on it.
6. **Search Console:** verify `data.americav2.org` (or the whole domain, with a DNS TXT record) and submit
   `https://data.americav2.org/sitemap.xml`. Needs a Google account, so it is a human step.

## Costs
$0. Public repository, GitHub-hosted runners (a few minutes a week), GitHub Pages, no keys.

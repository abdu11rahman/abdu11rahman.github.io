# Backlog

Ordered by expected emails and CV downloads per hour of work.

1. **Redeploy the traffic worker** (owner). `worker/wrangler.toml` now names the new site origin and GitHub login, but the deployed worker still has the old values, so page views from the new address are probably refused and the dashboard sign-in probably locks the owner out. Run `cd worker && npx wrangler deploy`.
2. **Point the profiles at the site** (owner). Put https://abdu11rahman.github.io on the GitHub profile and LinkedIn. These are the strongest links the site can get, and the GitHub profile is the result that ranks for the old handle today.
3. **Submit the new address in Search Console** (owner). The verification was for the old site. Add https://abdu11rahman.github.io as a property (the tag in `index.html` and `google5fb9858539a691c2.html` may need a new code), then submit `sitemap.xml`.
4. **Robot foundation model card is out of date.** `index.html` still describes v1 (Molmo2-ER VLA) and v2 (Rolling-WAM). The repository now reimplements Physical Intelligence's π1 and has no result yet. Needs the owner's wording, and a decision on the π0.5 baseline numbers.
5. **One page per flagship project.** Everything is on one page, so only the name can rank. A short page each for the garment folding work and the browser demos' planners would give project queries something to land on.
6. **Fix the demos page heading for its query.** "Interactive demos" in the title says little to a search engine; name what runs (planners, UR12e, Go2).

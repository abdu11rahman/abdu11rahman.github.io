# Context

Built from the repository and the live site on 2026-12-22. Every fact names its source.

## Who and what
- Mohammed Abdul Rahman, robotics engineer. Source: `index.html` (h1, JSON-LD `Person`).
- MS Robotics (Electrical & Computer Engineering), Northeastern University, 2027. Source: `index.html` header.
- Advanced Robotics and AI Intern, Siemens, Berkeley, California. Source: `index.html` header.
- Focus: robot learning for bimanual manipulation (imitation learning, vision-language-action models, programs written by models), validating simulators, motion planning and reactive control. Source: `index.html`, About and Interests.
- Five seasons with Team Robocon MJCET before Northeastern. Source: `index.html`, About.

## The reader and the conversion
- Reader: robotics recruiters, hiring managers and researchers checking a candidate, usually after seeing the name on a CV, LinkedIn or GitHub.
- Conversion: an email to mohammedabdulr.1@northeastern.edu or a download of `Resume.pdf`. Source: `index.html` header links and Contact.

## Pages
| URL | Role | Indexed? |
|---|---|---|
| `/` (`index.html`) | Academic homepage: about, news, research (12 projects), benchmarks, education, experience, skills | wanted |
| `/Resume.pdf` | The CV | wanted |
| `/404.html`, `/written.html`, `/admin.html` | Not found, a forward to `/`, the traffic dashboard | noindex |

## Identity and addresses
- Site: https://abdu11rahman.github.io. The GitHub account was renamed from `abdu7rahman`; GitHub Pages does not redirect a renamed user site, and https://abdu7rahman.github.io/ returned 404 on 2026-12-22.
- GitHub: github.com/abdu11rahman. Repository URLs under the old name still redirect; the profile URL does not.
- LinkedIn: linkedin.com/in/abdu7rahman (unchanged; LinkedIn names are separate). Source: `index.html`.
- Traffic worker: portfolio-analytics.abdu7rahman.workers.dev (a Cloudflare name, unaffected by the GitHub rename). Source: `analytics.js` tag in `index.html`.

## Competitors (for the name and the handle)
See `keyword-map.csv`. For a personal site the competition is other pages that answer a search for this name: other people named Mohammed Abdul Rahman or Abdul Rahman, and this person's own profiles elsewhere (GitHub, LinkedIn), which should link back here.

## Repositories
- 2026-12-29: check visibility with `gh api -X GET search/repositories -f q='user:abdu11rahman'` (the `visibility` field). `git ls-remote` here is authenticated, so it succeeds on private repositories too. The four repositories linked before today are public, as is K.A.L.B-ros2.
- Private on 2026-12-29, so not linked: autonomous-swerve, quadruped-learned-cost, robot-foundation-model, residual-rl-correction, bimanual-ur5-cell.

## Site decisions
- 2026-12-22: the demos page was removed at the owner's request; the site is one academic homepage. Do not add demos back.

## Siemens internship dates
- Ends January 12, 2027. Source: the owner, 2027-01-01.
- From January 13, 2027, present it as past: the header line, About, both meta descriptions, the experience entry (date column included) and this file. Keep "June 2026 to January 2027".

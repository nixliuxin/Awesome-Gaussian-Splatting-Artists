# Release Records

Software and design, editorial content, and deployment evidence for [Volumography](https://volumography.com/). Dates and times are Pacific. Production comes from the release branch through the [GitHub Pages workflow](../.github/workflows/deploy.yml). The package version and changes on main alone do not define a published site version.

The original directory, the early redesign, tag and sort controls, and the public submission flow are all recorded. The April deployment delivered a real visitor-facing feature set, not just the final lockfile fix. Older inactive deployments remain receipts, not assumed launches.

## Site software and design

A release date and a commit date record different events. A verified development checkpoint may have a software tag without a public launch. Historical output without equivalent Git source stays in the record without a fabricated tag.

| Version / tag | Live / commit time | What changed | Evidence |
| --- | --- | --- | --- |
| `site-v0.4.1` | Live 2026-11-12 00:27 · Commit 2026-11-12 00:26 | Render profiles at build time, add a real 404 and search metadata, and deliver a smaller share image. | Production; source verified · [`eabf1bca`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/eabf1bca6eaa741e0a5ec0f3be7a09b74e03c4df) · [Receipt 1](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/43182970447/job/131063598666) |
| `site-v0.4.0` | Live 2026-04-04 02:29 · Commit 2026-04-04 02:28 | Add the public submission link and instructions, a site disclaimer, a primary navigation action, and refreshed sharing metadata. | Production; source verified · [`43d0838f`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/43d0838f5223352e55f25262f0f890fe3da139ec) · [Receipt 1](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/23976152220/job/69933481938) · The successful Pages job ran on 43d0838f. That commit resolves the lockfile but includes the submission feature from 100f56d. |
| `site-v0.3.5` | Commit 2026-02-03 21:20 | Align grayscale, link underline, and the type scale. | Source checkpoint; public launch unverified · [`7cdce76c`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/7cdce76c45d01c46f344acf6aaa0ca5fc00147ef) |
| `site-v0.3.4` | Commit 2026-02-01 13:39 | Improve the hero layout and navigation hover transitions and fix hover tracking. | Source checkpoint; public launch unverified · [`25adb973`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/25adb9732d2a365a9ee1e2874faffa8b69f220ea) |
| `site-v0.3.3` | Commit 2026-01-16 11:17 | Fix layout movement when the filtered creator count changes and retain the image build improvements. | Source checkpoint; public launch unverified · [`c4b19aa3`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/c4b19aa31288a4466ee39c528b30acdafd974c42) |
| `site-v0.3.2` | Commit 2026-01-16 10:52 | Align the filter bar in one row, group its buttons with sorting, and highlight Clear when filters are active. | Source checkpoint; public launch unverified · [`905d27d7`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/905d27d78a32cf45a97f5234622e21c5bd87759a) |
| `site-v0.3.1` | Commit 2026-01-16 09:22 | Improve the creator cards and bring the blue palette and glow treatment into one reusable design. | Source checkpoint; public launch unverified · [`c7f852a7`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/c7f852a73dda4f283a7cd1346246803fe28b5faf) |
| `site-v0.3.0` | Commit 2026-01-16 08:03 | Let visitors browse creator tags and sort entries by date, with a refreshed visual treatment. | Source checkpoint; public launch unverified · [`6ad97dcd`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/6ad97dcd7b49dfedb462f0d6ea1cbfea090461ca) · The original Pages deployment is inactive and no success receipt remains; this is a source checkpoint. |
| `site-v0.2.0` | Commit 2026-01-16 03:58 | Replace the initial page layout with a distinct OS-inspired recursive grid. | Source checkpoint; public launch unverified · [`3aa25834`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/3aa25834e6fed7e6876521ba1dffdd51b8caed98) |
| `site-v0.1.0` | Commit 2026-01-15 23:40 | Record the initial runnable website and creator directory structure. | Source checkpoint; public launch unverified · [`ebc64e31`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/ebc64e31b6aefcb8e36ec0f8192d5fb65520e938) · The early deploy records do not establish public availability. The date here is the source commit, not a public launch date. |

## Site editorial content

Standalone editorial updates do not raise the software version.

| Content tag | Published (Pacific) | Change | Source and delivery evidence |
| --- | --- | --- | --- |
| `site-content-261201` | 2026-12-01 21:38 | Correct the Raconteur creator entry | [`4bd1e63a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/4bd1e63a9ccfe4b45efd4e88ea5a6aa9b6f899fa) · [Receipt 1](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/46818465797/job/143246284150) · GitHub Pages production deployment 8217668792 completed on 2026-12-01 Pacific.  |
| `site-content-261107` | 2026-11-07 16:48 | Update the directory repository links | [`1fa0069a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/1fa0069ad35bccce427b50a5cc21e8758584ef5d) · [Receipt 1](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/42431327553/job/128580853130) · GitHub Pages production deployment 7629337953 completed on 2026-11-07 Pacific.  |
| `site-content-260404` | 2026-04-04 02:29 | Refresh the listed creator artwork and cover files shipped with the launch update. | [`43d0838f`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/43d0838f5223352e55f25262f0f890fe3da139ec) · [Receipt 1](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/23976152220/job/69933481938) |

## Deployment and early evidence

The following records are platform events, not additional software versions. Failed attempts, retries, cache diagnostics and maintenance without a user-facing change do not consume another version. The version table states what the source and publication evidence can establish.

### Earlier records without a production-success receipt

These records are preserved for reference but are not assigned release dates or tags. “Inactive” is the state that GitHub still exposes; it does not tell us exactly when the site started serving that deployment. The time here is when GitHub created the record, not a verified publication time.

| Created (Pacific) | Deployment | Reported ref | Status | Source context |
| --- | --- | --- | --- | --- |
| 2026-02-01 13:40 | [3747678949](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21570730964/job/62149394949) | `25adb973` | Inactive; original success receipt unavailable | Update creator info and fix hover tracking |
| 2026-02-01 13:21 | [3747619427](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21570456119/job/62148712332) | `b10e36df` | Inactive; original success receipt unavailable | Add Google Analytics 4 tracking |
| 2026-02-01 12:52 | [3747517512](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21570031961/job/62147628972) | `258cc074` | Inactive; original success receipt unavailable | Add hover expand animation to nav buttons |
| 2026-02-01 12:38 | [3747463992](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21569830830/job/62147100398) | `82d6ba7a` | Inactive; original success receipt unavailable | Add internal docs to gitignore |
| 2026-02-01 12:24 | [3747419011](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21569631586/job/62146602991) | `511804cd` | Inactive; original success receipt unavailable | Add editorial guidelines (EN + CN) |
| 2026-02-01 12:06 | [3747359788](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21569383823/job/62145953804) | `32e17baa` | Inactive; original success receipt unavailable | Update creator data and standardize formats |
| 2026-01-30 21:29 | [3741045432](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21539496086/job/62071646765) | `a86af983` | Inactive; original success receipt unavailable | add new creators |
| 2026-01-19 10:05 | [3660043852](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21147360449/job/60815937900) | `43ca2f2a` | Inactive; original success receipt unavailable | merge new content with origin |
| 2026-01-16 11:17 | [3646309155](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077983255/job/60624632049) | `c4b19aa3` | Inactive; original success receipt unavailable | fix: prevent layout shift when creator count changes |
| 2026-01-16 11:15 | [3646295201](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077916870/job/60624407511) | `fbc6b272` | Inactive; original success receipt unavailable | feat: auto-optimize images to WebP on build |
| 2026-01-16 11:00 | [3646210852](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077511089/job/60623055078) | `98eb96a8` | Inactive; original success receipt unavailable | debug: add file listing to deploy workflow |
| 2026-01-16 10:59 | [3646208003](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077497882/job/60623004684) | `9ec7dff3` | Failed or errored | chore: trigger redeploy |
| 2026-01-16 10:52 | [3646172542](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077327797/job/60622425907) | `905d27d7` | Inactive; original success receipt unavailable | feat: highlight CLEAR button when tags are selected |
| 2026-01-16 10:50 | [3646158455](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077257619/job/60622191244) | `7bec9753` | Inactive; original success receipt unavailable | style: group FILTER/CLEAR with SORT on right side |
| 2026-01-16 10:48 | [3646148286](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077211595/job/60622023713) | `11e0accc` | Inactive; original success receipt unavailable | style: single-row filter bar layout |
| 2026-01-16 10:46 | [3646138007](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077160795/job/60621854357) | `680d4f05` | Inactive; original success receipt unavailable | style: improve filter bar layout for desktop |
| 2026-01-16 10:44 | [3646130184](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21077124000/job/60621734424) | `80fc8ab4` | Inactive; original success receipt unavailable | style: optimize filter bar layout |
| 2026-01-16 10:39 | [3646102020](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21076988161/job/60621282328) | `78253fd2` | Inactive; original success receipt unavailable | fix: rename oddviz/Gallery to lowercase gallery |
| 2026-01-16 10:37 | [3646088107](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21076921626/job/60621057700) | `edf71e22` | Inactive; original success receipt unavailable | fix: normalize directory names to lowercase |
| 2026-01-16 10:32 | [3646062611](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21076800881/job/60620652071) | `1347c8a1` | Inactive; original success receipt unavailable | fix: include assets and data in build output |
| 2026-01-16 09:22 | [3645670677](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21074931057/job/60614315289) | `c7f852a7` | Inactive; original success receipt unavailable | feat: redesign card layout, unify blue theme, add glow effects |
| 2026-01-16 08:51 | [3645482409](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21074062414/job/60611266966) | `d5618a3f` | Inactive; original success receipt unavailable | docs: link tech badges to Wikipedia articles |
| 2026-01-16 08:46 | [3645451966](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21073927352/job/60610787495) | `36b54d38` | Inactive; original success receipt unavailable | docs: update README with A-Z creators list and badge redesign |
| 2026-01-16 08:04 | [3645178092](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21072719738/job/60606466667) | `6ad97dcd` | Inactive; original success receipt unavailable | feat: add tags, date sorting, film grain, and UI improvements |
| 2026-01-16 07:30 | [3644952569](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21071719371/job/60602920423) | `68f488f8` | Inactive; original success receipt unavailable | feat: add 13 volumography creators with assets |
| 2026-01-16 06:00 | [3644351551](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21069088228/job/60593661080) | `9cd9fe88` | Inactive; original success receipt unavailable | Merge branch 'main' into release |
| 2026-01-16 05:55 | [3644320049](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21068806608/job/60593187090) | `c8943367` | Inactive; original success receipt unavailable | chore: retry deploy after fixing environment rules |
| 2026-01-16 05:50 | [3644287999](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21068806608/job/60592701713) | `c8943367` | Failed or errored | chore: retry deploy after fixing environment rules |
| 2026-01-16 05:44 | [3644252889](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21068648013/job/60592162453) | `f05fbda2` | Failed or errored | chore: trigger deploy |
| 2026-01-16 05:41 | [3644232660](https://github.com/nixliuxin/Awesome-Volumography-Creators/actions/runs/21068559537/job/60591857780) | `eb05c0cf` | Failed or errored | chore: change deploy trigger to release branch |

## Historical tag migration

This one-time backfill does not rewrite the commit graph. Each previous name below keeps a link to its original commit; a reused version label is not a substitute for that historical commit link.

| Previous name | Original commit | Current record |
| --- | --- | --- |
| `site-v0.1.1` | [`eabf1bca`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/eabf1bca6eaa741e0a5ec0f3be7a09b74e03c4df) | `site-v0.4.1` |
| `content-261201` | [`4bd1e63a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/4bd1e63a9ccfe4b45efd4e88ea5a6aa9b6f899fa) | `site-content-261201` |
| `content-261107` | [`1fa0069a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/1fa0069ad35bccce427b50a5cc21e8758584ef5d) | `site-content-261107` |

## Recording releases

Use `site-vX.Y.Z` for site software: a new generation or incompatible public contract raises major, a meaningful new capability raises minor, and smaller fixes or design refinements raise patch. Use `site-content-YYMMDD` for editorial updates, with `-02` or `-03` for separate releases on the same day. Retries, rebuilds and maintenance do not raise a version by themselves.

Record public availability and the source commit time separately. Give a verified source checkpoint a commit date, not an invented launch date. Software and content may share one real receipt. Tags and annotations are English. Keep tags immutable after this backfill.

Build production releases from committed source and retain the deployment receipt. Add newly recovered historical evidence as a note, without moving an existing tag.

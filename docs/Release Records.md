# Release Records

[Volumography](https://volumography.com/) is the website built by this repository's [GitHub Pages workflow](../.github/workflows/deploy.yml) from the `release` branch. The package version and changes only on `main` do not number the public site.

## User updates

| Pacific date | What directory visitors can see or do |
| --- | --- |
| 2026-12-01 | The Raconteur entry shows its matching cover and gallery. |
| 2026-11-12 · V0.1.1 | Creator profiles are available to search engines as rendered pages; broken links now show a proper not-found page and shared links use a smaller preview image. |
| 2026-11-07 | Directory links point to the renamed Awesome Gaussian Splatting Artists repository. |

The original public directory is V0.1.0; its exact launch receipt is missing. Directory entries, artwork and editorial corrections are content updates. Rebuilds, dependency changes and unverified deployments belong below rather than in these notes.

## Deployment and source records

### Verified production releases

Times are Pacific (America/Los_Angeles). Use the Pages deployment's success time when retained, or the completed deployment job for older records. The original public directory is the V0.1.0 baseline. Older records no longer have a complete original launch receipt, so that baseline does not have a source tag.

| Published | Release tag | Deployment and source | What changed |
| --- | --- | --- | --- |
| 2026-12-01 21:38 | `site-content-261201` | [8217668792](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/46818465797/job/143246284150) · `4bd1e63a` | Correct the creator ID and move the corresponding cover and gallery assets to the matching content path. |
| 2026-11-12 00:27 | `site-v0.1.1` | [7732180406](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/43182970447/job/131063598666) · `eabf1bca` | Render profiles at build time, introduce a real 404 page and add a sitemap, robots file, icons and smaller share image. |
| 2026-11-07 16:48 | `site-content-261107` | [7629337953](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/42431327553/job/128580853130) · `1fa0069a` | Update site links to the renamed Awesome Gaussian Splatting Artists repository. |

### Earlier production evidence

On 2026-04-04, [Pages deployment 4268456127](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/actions/runs/23976152220/job/69933481938) completed from `43d0838f5223352e55f25262f0f890fe3da139ec` after correcting the build lockfile. No separate reader-facing change or original-launch evidence is established for that operational recovery.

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

### Recording releases

Use `site-vX.Y.Z` for released website behavior and reusable design. A new site starts at V0.1.0 unless it already has a design generation. An explicitly new generation or a breaking public contract change raises major; a meaningful new visitor capability raises minor; a fix or an incremental design change raises patch. Only tag the verified source of the actual release. A known public milestone may have a version in this ledger without a Git tag if the exact source is missing.

Changing profile rendering, search, filtering or reusable directory design is site software. Adding or correcting a creator entry, cover or gallery through the existing directory is editorial content. An independently distributed snapshot of the creator data, if introduced, gets its own record rather than raising the website version. Use `site-content-YYMMDD` for independent updates with a verified source, with `-02` or `-03` for distinct releases on the same day. CMS-only or untraceable updates keep their dated provider receipt or content revision without a Git tag.

A mixed release still has one deployment receipt. It may link a `site-vX.Y.Z` tag and a separate content tag for the same source, but it never gets an extra date tag for the same software version. Use America/Los_Angeles dates. Refactors, infrastructure changes without visitor impact, previews, failures, rollbacks and identical redeploys stay in the technical record.

### Content tag migration

On December 16, 2026, `content-*` was renamed to `site-content-*`. The original publication dates, site software versions, and tagged commits did not change.

| Previous tag | Current tag | Original commit |
| --- | --- | --- |
| `content-261201` | [`site-content-261201`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/tree/site-content-261201) | [`4bd1e63a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/4bd1e63a9ccfe4b45efd4e88ea5a6aa9b6f899fa) |
| `content-261107` | [`site-content-261107`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/tree/site-content-261107) | [`1fa0069a`](https://github.com/nixliuxin/Awesome-Gaussian-Splatting-Artists/commit/1fa0069ad35bccce427b50a5cc21e8758584ef5d) |

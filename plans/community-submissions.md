# Community Submissions Build Plan

Nov 28, 2026 · Jeff Hester

## How it works

Friends submit drinks through a form built into the site; you approve them with one label on a GitHub issue, and they join the main list. Five Claude Code prompts below build it, one session and one pull request each, in order. A sixth prompt near the end is a separate project that only shares the YouTube API key.

```mermaid
flowchart LR
    A["Friend submits<br/><small>submit.html</small>"] --> B["Saved as pending<br/><small>Supabase submit()</small>"]
    B --> C["Issue opened<br/><small>check, twice a day</small>"]
    C --> D["You get an email<br/><small>from GitHub</small>"]
    D --> E["You label it<br/><small>approved</small>"]
    E --> F["Pull request<br/><small>rebuilt and tested</small>"]
    F --> G["You merge; it's live<br/><small>Community picks</small>"]
    E -. "or label rejected" .-> X["Issue closes"]
    F -. "ingredient is new" .-> Y["Opens as a draft"]
```

Your only jobs are the label and the merge; everything else runs on its own.

Decisions made:

- **Form:** built into the site (mockup C), saved to the existing Supabase project. No Google, no accounts for friends.
- **Notification:** a GitHub Action checks twice a day and opens an issue per submission; GitHub emails you. The issue never includes the submitter's email, because the repo is public.
- **Approval:** add the `approved` label. An Action adds the drink, rebuilds, and opens a pull request for you to merge. `rejected` closes it.
- **Pull request, not straight to main:** the build fails on any ingredient `ingredients.py` doesn't know, so new bottles get caught and fixed before anything ships.
- **Counting:** community drinks count toward the total, so "of 52 made" grows to 53, 54 and so on.
- **Placement:** a "Community picks" section after the eleven families and before the buying guide, linked from the menu and the contents list.

The heading stays "Fifty-two weeks behind the bar"; only the counts change.

## Setup you do by hand

Claude Code can't do these from its sandbox; each takes a minute or two. The prompts tell Claude Code to remind you at the right moment.

- [ ] **After prompt 1:** paste `submissions.sql` into the Supabase SQL editor and run it, the same way you ran `schema.sql`.
- [ ] **Before prompt 4:** copy the `service_role` key from Supabase (Project Settings → API) into a GitHub repository secret named `SUPABASE_SERVICE_ROLE_KEY`. Never into `supabase.py`; that key bypasses every check.
- [ ] **Before prompt 4:** in the repo's Settings → Actions → General, tick "Allow GitHub Actions to create and approve pull requests".
- [ ] **Before prompt 4:** make sure you're Watching the repo (at least Issues), so new-issue emails reach your Gmail.
- [ ] **After prompt 4:** run the "check submissions" workflow by hand once from the Actions tab, with a test submission waiting.
- [ ] **Before prompt 5 or 6, whichever comes first:** in Google Cloud Console, create a project, enable "YouTube Data API v3", create an API key restricted to that API, and save it as a GitHub repository secret named `YOUTUBE_API_KEY`. It's free at this volume.

The twice-daily check also counts as database activity, which helps keep the free Supabase project from pausing.

## Prompt 1: Supabase submissions table

Adds the table and the one function the page may call. Nothing visible changes yet.

```text
We're adding community cocktail submissions to this site. Friends will submit a drink through a form on the site; I review it; approved drinks join the main list. This first step is the Supabase backend only. Read schema.sql, supabase.py and admin.sql first and follow their security model exactly: the publishable key is public, so anon gets no table privileges and can only execute SECURITY DEFINER functions.

Create submissions.sql (run once in the Supabase SQL editor, like schema.sql):

1. A table public.submissions: id (bigint identity), created_at, status ('pending' | 'notified' | 'approved' | 'rejected', default 'pending'), issue_number (int, null), submitter_name, submitter_email (nullable), drink_name, created_by (nullable, the original bartender), spirit, ingredients (jsonb array of {amount, unit, item}), method ('Shaken' | 'Stirred' | 'Built' | 'Other'), steps (text: steps, glass, garnish), why (nullable), link (nullable).
2. RLS on, no policies, revoke all from anon and authenticated, same belt-and-braces as shelves.
3. A function public.submit(p jsonb) returns bigint, SECURITY DEFINER, set search_path = public, executable by anon. It validates everything server-side: required fields present, every text field length-capped, 1 to 15 ingredient rows, method and spirit from the allowed lists, link must start with https:// if given, email loosely shaped if given, pg_column_size cap like push(). It rejects a non-empty honeypot field (p->>'website') silently by returning 0 without inserting. Rate limit: refuse if more than 20 submissions arrived in the last hour overall. Returns the new id.
4. No function that reads submissions. Reading happens only with the service_role key from a GitHub Action (a later step), and in admin.sql for me.
5. Make ping() also touch submissions, or leave it alone if that complicates things, your call; explain which.

Also add a query to admin.sql listing submissions by status, with emails shown in full since only I run it.

Document the security reasoning at the top of submissions.sql in the same style as schema.sql, including why the email column must never be readable through the publishable key. Update the README's Files table. When done, tell me to run submissions.sql in the SQL editor and give me a curl command that calls submit() with the publishable key so I can test it.
```

## Prompt 2: The submit page

Builds `docs/submit.html` to match mockup C on the [design canvas](https://claude.ai/artifact/DstNBNunghnfUq2G6rH1fZ). Run after `submissions.sql` is live.

```text
Next step for community submissions: the public submit page. submissions.sql is already run in Supabase and exposes public.submit(p jsonb) to anon; read it first so the client matches its validation.

Create submit.py that generates docs/submit.html, following start.py's pattern: standalone page, same tokens and fonts, "Back to the drinks" link, generated by build.py, covered by the CI staleness gate. If supabase.py has no URL, don't build the page and don't link to it.

The page:
- Heading "Submit a cocktail" (cocktail in italic chartreuse, like "Start here"), a short lede saying submissions are reviewed and tested, and approved drinks join the list with the submitter's name on them.
- Fields: cocktail name*, created by, base spirit* as toggle chips styled like the .filters buttons (Whiskey, Gin, Rum, Brandy & cognac, Agave, Amaro & bitter, Vodka, Other), ingredient rows* (amount, unit select: oz/dash/barspoon/drop/whole, ingredient; add and remove rows; start with three), method* chips (Shaken, Stirred, Built in the glass, Other), a steps/glass/garnish textarea, why we should make it, video or recipe link, your name*, email (optional, "only to say it's approved", never shown on the site).
- A visually hidden honeypot input named website, with autocomplete off and tabindex -1.
- Real labels, legends for chip groups, aria-pressed on chips, 44px targets, works at phone width.
- Client validation mirrors submit()'s rules, with inline messages, before calling /rest/v1/rpc/submit with plain fetch and the publishable key, the same way tracker.py calls pull/push.
- Save the draft to localStorage (wrapped in try/catch) as the person types, clear it on success, so a lost signal in the basement doesn't lose their recipe.
- On success, replace the form with a thank-you panel ("Submit another" and "Back to the drinks"). On failure, keep the form and say plainly what went wrong.

Link it from the drawer menu under Help (next to Start here) and from the dashboard row with the Start here and Buying guide links.

Add smoke tests in jsdom for: validation messages, the payload shape sent to fetch (mock it), honeypot included, draft save and restore, success and failure states. Update the README. Keep npm test green.
```

## Prompt 3: Community picks section

Gives approved drinks a home on the main page and makes every count follow the real total.

```text
Next step for community submissions: a "Community picks" section on the main page. Approved submissions will be stored in a new file, community.json, which a GitHub Action will append to later, so it must be easy and safe for a script to edit. Read data.py, build.py, tracker.py, ingredients.py, start.py and smoke-test.mjs first.

1. community.json: a list of drinks in the same shape as a data.py cocktail (name, spirit, ing as house-format strings like "¾ oz mezcal", method, video, channel, note) plus submitted_by, created_by (nullable) and submission_id. Start it as an empty list. build.py loads it and validates every entry with the same assertions as data.py drinks: unique slug, every ingredient word claimed by ingredients.MAP or PANTRY, appendix items exist. A missing video uses the NO_VIDEO path.
2. Render them as their own group, id "community", titled "Community picks", after the eleven families and before the buying guide (#apxwrap). Its intro says these came from friends of the bar and links to submit.html. Each drink card shows "Submitted by <name>" (and "Created by" when given) alongside the usual note. With zero drinks, show the section with just the intro and the submit link.
3. Numbering continues after the last core drink (53, 54, ...). Add the group to the drawer menu and the contents nav, built from the same list so they can't drift; it's "Twelve families"-safe, so derive the family count wording rather than hard-coding "Eleven".
4. Community drinks count in every total: "of N made", the "All N" filter, the masthead tally by spirit, "What can I make tonight?", REQS, and the footer. Find every hard-coded 52 or "Fifty-two" that describes a count (not the site name "Fifty-two weeks behind the bar", and not storage keys like bar52:v2, which must not change) and derive it from the build. That includes start.py's copy and check-videos.mjs comments.
5. Tracking, ratings, notes and sync work on community drinks unchanged, since they key off slugs.
6. smoke-test.mjs currently asserts 52 in places. Make those derive from the built page, then add tests that build with a two-drink fixture community.json and check: section placement, numbering, menu link, totals, "Submitted by" rendering, and an unknown ingredient failing the build with a clear message.

Update the README (Files table, How it works). Keep the build deterministic and npm test green. Don't add any real community drinks.
```

## Prompt 4: Twice-daily check and approve-by-label

Connects it all: new submissions become issues, and a label turns one into a pull request. Do the GitHub setup steps above first.

```text
Last step for community submissions: the review loop. Read submissions.sql, community.json handling in build.py, keepalive.py and .github/workflows/keepalive.yml first, and reuse their style: standard-library Python, issues opened and closed by gh, failures reported rather than silent.

The repo secret SUPABASE_SERVICE_ROLE_KEY now exists. It must only ever be read from the environment in Actions. Never write it to a file, a log line, supabase.py or the page.

1. submissions.py with two commands:
   - check: fetch rows with status 'pending' using the service key, open one GitHub issue per row, labelled 'submission', then set status 'notified' and store issue_number. The issue title is "Submission: <drink name>". The body shows the recipe converted to house format ("¾ oz mezcal", "2 dashes Angostura bitters"), method and steps, why, link, submitter name, and a hidden marker <!-- submission-id: N -->. NEVER include the submitter's email: the repo is public. Treat all submitted text as untrusted: neutralise @mentions so nobody gets pinged, escape HTML, and fence the recipe in a code block. End the body with "Label approved to publish, or rejected to decline."
   - approve N: re-fetch row N from Supabase by id (never trust the issue body), convert it to a community.json entry, append it, and run python3 build.py.
2. .github/workflows/submissions.yml: runs at 47 1,13 * * * UTC (8:47 am and pm Eastern) and on workflow_dispatch, runs submissions.py check. A failure to reach Supabase opens or comments on a 'supabase' issue, like keepalive.yml does.
3. .github/workflows/approve.yml: on issues labeled. Act only when the label is 'approved' or 'rejected', the issue carries the 'submission' label, and the sender is the repository owner.
   - approved: run submissions.py approve N, then npm ci and npm test. Open a pull request from a branch community/<slug> with the rebuilt docs/ and community.json, linking the issue with "Closes #<issue>". Set Supabase status 'approved'. Note: a PR opened with GITHUB_TOKEN does not trigger ci.yml, so this workflow's own build and test results go in the PR body.
   - If build.py fails (usually an ingredient that ingredients.MAP doesn't know), still open the PR, as a draft, with the build error and the unknown words in the body and a comment on the issue, so I can fix it in a Claude Code session.
   - rejected: set status 'rejected', close the issue with a short thank-you comment.
4. Tests: submissions.test.py against a stubbed network, like keepalive.test.py: house-format conversion, @mention and HTML neutralising, the email never appearing in an issue body, the owner-only guard, idempotency (running check twice opens one issue). Add it to ci.yml.

Update the README with the whole flow, including the manual setup (secret, Actions PR permission, watching the repo). Then walk me through a dry run: make a test submission with curl, run the check workflow by hand, label the issue approved, and review the PR.
```

## Prompt 5: Find a video when none is given

When a submission has no video link, the twice-daily check searches your usual channels and puts its best match in the issue, so you judge it before approving. Of the current 52 videos, 42 are from The Educated Barfly, so it searches there first.

```text
Add automatic video finding to the community submission flow. Read submissions.py, check-videos.mjs and data.py first.

When a submission has no link, or a link that isn't a YouTube video, find a tutorial for it during submissions.py check, before the issue is opened:

1. Preferred channels come from data.py, ordered by how many drinks cite each one (today: The Educated Barfly, Steve the Bartender, Anders Erickson, Truffles On The Rocks, Neat Pour, How to Drink). Derive the list at runtime; don't hard-code it. Resolve each channel's YouTube channel ID once and keep the mapping in a small checked-in file (youtube_channels.json), with a script to refresh it.
2. Use the YouTube Data API v3 with the YOUTUBE_API_KEY secret (environment only, never logged). Search one channel at a time in preference order with search.list (channelId, q = "<drink name> cocktail", type = video), and stop at the first good match. A good match has the drink name, ignoring case and accents, in the title. Then call videos.list for the candidates and drop Shorts (under 60 seconds); the site prefers full tutorials.
3. If no preferred channel has a match, do one unrestricted search and keep the best result, flagged "outside our usual channels".
4. Confirm the pick through YouTube's oEmbed endpoint, as check-videos.mjs does, and record the real channel name it reports.
5. The issue shows a "Suggested video" section: title, channel and link, or "No video found". Mark a submitter-provided link "from the submitter" so I can tell the two apart.
6. On approve, use the suggested video unless I've commented on the issue with "/video <url>" (owner only, validated as a YouTube URL), and fill video and channel in community.json. No video at all uses the NO_VIDEO path.
7. Budget: search.list costs 100 quota units of the 10,000 a day free. Cap it at 8 searches per submission, and if the API errors or the quota runs out, open the issue anyway with "Video search failed: <reason>" rather than failing the run.

Tests in submissions.test.py with a stubbed API: preference order, stopping at the first match, Shorts filtered, the fallback flagged, the /video override from the owner only, and an API failure still opening the issue. Update the README, including how to create the API key.
```

## Separate project — Prompt 6: Audit recipes against their videos

Not part of community submissions. This finds drinks on the existing site whose recipe differs from the linked video. It shares one thing with the submission work: it needs the YouTube API key from the setup checklist. Otherwise it's independent and can run before, during or after prompts 1–5. The YouTube API can't read transcripts; caption downloads need the video owner's sign-in. It reads video descriptions instead, which often list the recipe. Drinks whose description has no recipe are listed for you to watch.

```text
I've noticed some recipes on the site differ from the builds in their linked videos. Build an audit that finds those differences so I can decide each one. Read data.py, build.py (add_metric and the oz parsing), ingredients.py and check-videos.mjs first.

1. audit_videos.py, standard library only, using the YOUTUBE_API_KEY environment variable (never logged). Collect every drink's video ID from data.py, plus community.json if it exists, and fetch titles and full descriptions with videos.list in batches of 50.
2. Parse ingredient lines out of each description: amounts in oz, ml, cl, dashes, barspoons and fractions (¾, 3/4, .75), converting ml and cl to oz. Match each to the site's ingredient lines by keyword, reusing ingredients.MAP where it helps.
3. Classify every drink:
   - matches: the same ingredients and amounts, within 1/8 oz
   - differs: spell out each difference, e.g. "video 1 oz Campari, site ¾ oz", plus any ingredient that's only in one
   - already explained: it differs, but the drink's note or method already mentions the alternative spec (e.g. the Boulevardier's "Difford's favours 3:2:2"); show the difference anyway, marked as explained
   - no recipe in description: list these for me to watch
4. Write the result to VIDEO_AUDIT.md: a summary count, then one table per class (drink number, name, channel, video link, differences), with a blank Decision column for me. Don't change data.py.
5. Add a workflow_dispatch-only workflow that runs the audit and opens or updates one issue labelled 'recipe-audit' with the report, so I can re-run it after edits.
6. Tests with stubbed API responses for the parser: fractions, ml conversion, dashes, an ingredient missing on one side, a description with no recipe.

Run it once locally if YOUTUBE_API_KEY is set in your environment; otherwise tell me to run the workflow. Then stop and let me review VIDEO_AUDIT.md before anything changes.
```

After you've filled in the Decision column, a short follow-up session applies it. For each drink, either:

- **Switch** the site's build to match the video.
- **Keep** the site's build and add a line to the method, such as "The video uses 1 oz Campari; this build pulls it back to ¾ oz."

That way, nobody making a drink with the video playing on the counter hits an unexplained difference.

## Later ideas

- **Tell submitters it's live:** an email on approval, using the address they gave. Needs an email service such as Resend called from the approve workflow.
- **Instant notification:** a Supabase database webhook that triggers the check workflow on insert, instead of waiting for the next twice-daily run.
- **Photo upload:** a picture of the drink, stored in Supabase Storage and shown on its card.
- **"New" badge:** mark community drinks added in the last two weeks so returning friends spot them.

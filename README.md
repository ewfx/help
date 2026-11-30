# Code"IT"On 2026 — Help

Raise an issue here for any GitHub problem: invites, repo access, pushing or the self-check. **Please read this page and the [Participant Guide](https://github.com/ewfx/help/blob/main/PARTICIPANT_GUIDE.md) first**, and check the existing and pinned issues: your question may already be answered.

> **Team repos haven't been created yet.** If your team repo gives a 404 right now, that's expected. We'll announce when the repos are ready.

## Before you ask: quick checklist
1. **Did you accept the org invite?** The email comes from GitHub (`noreply@github.com`), subject "@codeitonadmin has invited you to join the @ewfx organization". It goes to the email on your GitHub account, so check spam. You can also accept at https://github.com/orgs/ewfx/invitation while signed in. Invites expire after 7 days.
2. **Has your team repo been announced?** Until then, a 404 is normal.
3. **Once it's announced,** does `https://github.com/ewfx/codeiton26-<problem>-<team>` open for you (for example `codeiton26-uc03-t07`)? It also shows under your organisations on GitHub.
4. **Are you pushing with the GitHub account you registered**, not an old cached login? See "Push / write access" below.

If that doesn't solve it, raise an issue (see the end of this page).

## How access works

| Step | What happens |
|---|---|
| Registration | You gave us your GitHub **username** |
| Invite | You accept the `ewfx` org invite. You can't see any repo yet |
| Team repo | We create one private repo per team and add your team to it with **write** access. Members who accept the invite later are added on our next run |
| Access check | Clone your team repo, add `ACCESS_CHECK.md` with your name, and push it, so we can catch problems early |
| Fri 4 Dec | Your problem statement arrives as `USE_CASE.md`, with a `Data and FAQs` folder. Run `git pull` |
| Sat 5 Dec, 4:00 PM | The build starts |
| Sun 6 Dec, 6:00 AM | **Code freeze.** Every repo becomes read-only. **There's no grace period**, including for the demo link |

## Push / write access
A 404 on your repo, or a 403 on `git push`, is almost always one of these:
- **The repos haven't been created yet.** Wait for the announcement.
- **You haven't accepted the invite.** Check https://github.com/settings/organizations or the invite email, including spam.
- **The wrong GitHub account.** Push with the account you registered. On Windows, check Credential Manager for an old `github.com` entry. If in doubt, sign in again or use a fresh personal access token.
- **It's after 6:00 AM on Sunday.** Repos are read-only from the freeze, by design.

We can't debug local git or IDE set-ups individually during the event; a quick search is usually faster. We **can** fix anything on our side: a missing invite, a repo you can't see, the wrong permission. Raise an issue for those.

## Problem statements
- Problem statements are **assigned by the organisers**, one per team, and can't be swapped.
- Your full problem statement arrives in your repo as `USE_CASE.md` on **Friday 4 December**, for every team at the same time.
- Leave `submission.yaml` exactly as we filled it in.

## Data and FAQs
- On Friday, your repo also gets a `Data and FAQs` folder: sample data for your problem statement and answers to common questions.
- Keep the provided data in that folder, and put your own code under `code/`.
- **Never commit real personal or customer data, or any secrets**, anywhere in your repo. Use the provided or synthetic data only.

## Demo video
- 3–5 minutes, as an **unlisted YouTube** or **Loom** link. Avoid Google Drive links: reviewers often can't open them.
- Put the link in `artifacts/demo/DEMO.md` and push it **before 6:00 AM**. A link that isn't in the repo at the freeze doesn't count.

## Before you submit
- Run the self-check: in your repo, **Actions → Submission self-check → Run workflow**. It builds, tests and starts your app the way we will, and tells you what's missing. Run it after big changes and once more around 4:00 AM.
- Make sure your `Dockerfile` builds from a fresh clone, and that your tests pass without internet access.

## Still stuck?
Raise an issue: **Issues → New issue**. Please include:
- your team (for example `t07`) and your GitHub username;
- what you were doing, and the exact error message or a screenshot.

**Never paste passwords, tokens or API keys into an issue.** Issues are visible to all participants.

On the night we aim to reply within 15 minutes. For travel, food, attendance or team changes, contact the recruitment team.

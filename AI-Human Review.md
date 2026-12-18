# AI-Human Review

1 session, Dec 16, 3:33 pm to 4:14 pm, 2026

How Jim and the AI (Claude) worked on the Firefox add-on "load-reddit-images-directly". Almost all of it was one short session: the AI worked about 0.1 h and waited about 0.6 h in gaps under 2 hours.

| What | Amount |
| --- | --- |
| AI working, Jim possibly waiting | 0.1 h |
| AI waiting, in gaps under 2 hours | 0.6 h |
| Longer breaks over 2 h | 0 |
| Messages from Jim / AI turns | 17 / 17 |

## Major changes

| When | Change | Idea | Notes |
| --- | --- | --- | --- |
| Dec 16, 3:33 pm | **Fork synced with upstream (version 2.0)** | Human | Merged upstream/main into the fork (PR 4). |
| Dec 16, 3:40 pm | **media.redd.it images redirect to the original resolution** | Joint | Jim pointed the AI at the comments on upstream PR 26; the AI summarized them and proposed the fix, Jim said to make it (fork PR 5). |
| Dec 16, 4:05 pm | **Version bumped to 2.1** | Human | Fork PR 6. |
| Dec 16, 4:11 pm | **Same fix redone for the upstream pull request, with the `?v=M` original documented** | Joint | Jim tested in Firefox, asked for the other checks and a trimmed change, and for the description to link the earlier PR and leave out the fork sentence. |

## Day by day

| Day | Messages | AI working (h) | AI waiting (h) |
| --- | --- | --- | --- |
| Dec 16 | 17 | 0.1 | 0.6 |

## What the messages were for

Check 5, tool 5 (builds of the .xpi, PR reloads), ask 3, fix 2, decide 1, cost 1.

## What held the AI up

Nothing notable: no breaks over 2 hours, and the session ended with Jim waiting for a signed-add-on upload page.

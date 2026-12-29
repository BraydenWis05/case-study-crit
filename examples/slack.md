# Critique: Making Slack's hidden state visible

*A real run on [braydenw.com/slack](https://www.braydenw.com/slack), December 2026. The page may have changed since.*

Read as: early-career product design (assumed). Couldn't read: the two interactive demos were viewed but not operated.

## After 90 seconds

Three researchers found two Slack tasks that most people failed. Clearer wording and visible status took success from 3/8 and 2/8 to 8/8. This person led the research. I wouldn't know who designed the fixes, or how the 8/8 was scored.

## Fix these first

### 1. Say how success was scored in round two

**Quote:** "All 8 finished both tasks."

**Problem:** Your own reflection says "Most participants believed they'd completed tasks they had failed." Round two had no researcher in the room, so a careful reader will ask whether those eight people finished or only thought they did. The headline number depends on the answer.

**Fix:** Add one sentence to Round 2 saying how completion was checked, such as from recordings or by reaching a set screen. If it was self-reported, say so there and soften the headline.

### 2. Make the decision match the design

**Quote:** "Both problems could have been answered with something new: another panel, another menu."

**Problem:** The notifications "After" image shows a new System Notifications panel and a new status in the channel header. The page rejects a panel, then ships one. This is the best decision in the story, and right now it reads as a contradiction.

**Fix:** Split it in two. Saving needed only new words. Notifications needed one new place, so say why wording wasn't enough there and what the panel replaced.

### 3. Use one name for the renamed action

**Quote:** "Save for Me, Pin for Everyone"

**Problem:** The demo says "Pinned for All" and the "After" screenshot's tooltip says "Pin for All". The second "After" screenshot also still has "Later" in the sidebar, one of the three labels you say confused people. In a case study about look-alike labels, that undercuts the point.

**Fix:** Choose the wording you tested, then match the text, demo and screenshots to it. If the labels changed between versions, say so in a caption.

## What works

- The result is in the opening paragraph, with real counts instead of percentages.
- "Keep in mind" admits that the two rounds aren't a perfect comparison. Keep every word.
- The headings tell the story alone: "Fix the words before adding features."

## Questions only you can answer

- How was task success decided in round two?
- Who designed the new labels and the panel, and what was your part?
- Which label did people see in testing, "Everyone" or "All"?

## Who to ask for real feedback

1. **[Kristin Au](https://slack.design/articles/how-we-layered-product-principles-to-refresh-slack-notifications/)**, who wrote about setting principles for Slack's notifications. Listed as a senior product designer at Slack and an ADPList mentor; check that it's current.
   **Why them:** they know the constraints behind fix 2.
   **Ask:** "Would one panel for all channels have worked at Slack's scale? What would have broken?"
2. **A UX researcher who runs unmoderated tests.** Search [ADPList](https://adplist.org/) for "UX research" and "usability testing".
   **Why them:** they can tell you whether fix 1 settles the doubt.
   **Ask:** "Would you believe this 8/8? What's the first thing you'd question?"
3. **A daily Slack user outside design.**
   **Why them:** they'll meet the labels cold.
   **Ask:** "What does each of these buttons do, and who can see it?"

**Draft message to Kristin:**

> Hi Kristin, I'm a UX student, and my team redesigned how Slack shows notification settings. [One thing from your article that stuck with you.] We put every channel's alerts in one panel. Would that have worked at Slack's scale, or what would have broken? It's a four-minute read: braydenw.com/slack. No worries if you're short on time.

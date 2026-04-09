# Few-shot prompting

Few-shot prompting means giving Claude multiple examples alongside your instruction — not just describing what you want. More examples give Claude a precise target to aim at. Less guessing, less "prompt and pray," more consistent output on the first try.

## What it is and why it works

When you describe what you want in words alone, Claude has to interpret that description and fill in the gaps. Two people reading the same description produce different results. By contrast, when you show Claude three examples of exactly the output you want, the target becomes unambiguous — Claude is matching a concrete pattern, not interpreting an abstract description.

The relationship is roughly: more examples → less ambiguity → less variance → output that matches your intent without multiple revision rounds. This is especially valuable in domains where quality is hard to describe in words but easy to recognize when you see it — visual design being the clearest case.

## The frontend-design example in detail

Say you want Claude to build a pricing page that matches the aesthetic of a site you admire. Here is how to give Claude the examples it needs:

**Step 1: Open the reference site in Chrome.**

Navigate to the page whose style you want to match.

**Step 2: Copy the full HTML source.**

Right-click anywhere on the page → Inspect. In the Elements panel, click the `<html>` tag at the top of the tree to select the entire document. Right-click it → Copy → Copy outerHTML.

This gives you the complete HTML structure — 2000+ lines is completely normal and completely fine to paste. Claude handles large inputs well. The HTML reveals how the site is actually built: class names, component structure, CSS variable names, spacing patterns.

**Step 3: Take screenshots of key sections.**

Capture the hero section, navigation, a card component, and the footer. These give Claude visual information the HTML alone can't convey — color palette, whitespace feel, typographic hierarchy, image treatment.

**Step 4: Bring both into Claude Code.**

Paste the HTML directly into the chat. Drag and drop your screenshots into the same message. Then state your instruction:

```
Here is the HTML source and screenshots from [site].
Match this aesthetic for our app's pricing page.
Use our existing component structure but apply the same visual language — spacing, typography, color, and layout rhythm.
```

Claude now has a precise target: the HTML shows it the structure and naming conventions; the screenshots show it the visual result of those choices.

**Step 5: Iterate with examples, not descriptions.**

If the first output isn't right, don't describe the gap in words. Find a more specific example — a screenshot of a particular card, a snippet of CSS from a component you like — and add it. Each example narrows the target further.

## Other few-shot scenarios

The frontend example is vivid, but the technique applies everywhere Claude generates output.

**Writing style — commit messages:**

Before asking Claude to write a commit message, paste three examples of commit messages that represent the style your team uses:

```
Here are examples of good commit messages from this project:

- "fix: prevent double-submit on payment form when network is slow"
- "feat: add CSV export to the analytics dashboard"
- "refactor: extract address validation into shared utility"

Write a commit message for the changes in the diff below.
```

Claude will match the format, tense, prefix convention, and level of detail — without a style guide.

**Code patterns — matching existing conventions:**

Before asking Claude to write a new API route, paste two existing routes from the codebase:

```
Here are two existing route handlers that follow our conventions:

[paste route 1]
[paste route 2]

Write a similar handler for the /users/:id/preferences endpoint.
```

Claude picks up the error handling pattern, the response shape, the middleware usage, and the naming style — automatically.

**Data transformation — showing input/output pairs:**

Before asking Claude to write a data transformation function, paste example pairs:

```
Transform records from this format:
Input: { "user_id": 123, "ts": 1712345678, "evt": "click" }
Output: { "userId": "123", "timestamp": "2024-04-05T14:34:38Z", "eventType": "click" }

Input: { "user_id": 456, "ts": 1712399999, "evt": "purchase" }
Output: { "userId": "456", "timestamp": "2024-04-06T05:13:19Z", "eventType": "purchase" }

Now write a JavaScript function that performs this transformation for any record.
```

Two examples are enough for Claude to infer the pattern: snake_case to camelCase, numeric ID to string, Unix timestamp to ISO 8601, abbreviated event name to full name.

## What few-shot is not

Few-shot prompting is not about pasting large amounts of random content to give Claude "more context." The examples must be intentional — each one should demonstrate exactly the quality, format, or pattern you want Claude to reproduce.

Pasting an entire codebase and saying "write something like this" is not few-shot prompting — it's noise. Pasting three route handlers that all show the same pattern you want Claude to follow is few-shot prompting — it's signal.

The test for each example: does this specifically demonstrate the target output I want? If yes, include it. If you're not sure what it demonstrates, leave it out.

## Combining with skills

Few-shot examples and skills work at different layers and stack well together.

A skill like `frontend-design` provides Claude with principled design guidelines — the rules. Few-shot HTML and screenshots provide Claude with a specific visual target — the example. Together, they give Claude both the framework for what good looks like and concrete evidence of the specific aesthetic you're after.

For high-stakes UI work, the sequence is:

1. Install and invoke `/frontend-design`
2. Paste HTML source + screenshots from your reference site
3. State the instruction

This combination produces substantially better first-pass output than either approach alone.

## Practical tips

**Use real production sites, not design mockups.** Production HTML is more information-dense than a Figma export. It shows how real engineers solved real layout problems.

**2000 lines of HTML is fine.** Don't truncate. The full source contains class names, data attributes, aria labels, and component nesting that a summary or excerpt would lose.

**Screenshots plus source beats either alone.** The HTML shows structure; the screenshot shows the visual result of that structure. Claude uses both simultaneously.

**When output is off, add an example rather than editing the description.** The instinct is to rewrite the prompt. The faster fix is usually to add one more concrete example of what you actually want.

**For code style, paste from the actual codebase.** Don't write example code yourself to show Claude — paste real code that already exists in the project. Invented examples introduce patterns the codebase doesn't actually use.

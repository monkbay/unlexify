# Unlexify

Unlexify is an add-on for Claude that coaches you on one message at a time. You give it what you want to say, however messy, and it helps you say it so the other person understands and can answer.

It is for messages where you are writing from a feeling and the reader wants a point and a request. Unlexify keeps what you feel in the message and adds what that reader needs: one topic, one real example, one clear ask.

**Before:**

> ugh you never listen to me, you're so selfish lately. i do everything here and you're just on your phone. whatever, sorry, forget it, it's my fault for expecting anything

**After** (once Unlexify has asked three questions):

> About dinner on Tuesday: I was telling you about my meeting and you picked up your phone halfway. It happens most nights and I end up feeling unimportant. Could we keep phones off the table at dinner? If that doesn't work for you, tell me what would.

## What it does

- **Asks before it writes.** If the point, the example or the ask is missing, it asks you up to three direct questions first.
- **Rewrites in your voice.** Short, plain, in the language you text in. It should sound like you on a calm day.
- **Finds holes in the reasoning.** Labels in place of what happened, "always" and "never", a conclusion bigger than the example, several topics at once, an apology that erases your point, a promise with no way to check it.
- **Keeps you on one topic** until it has an outcome, and parks the rest so nothing is lost.
- **Teaches as it goes.** Each rewrite names one habit to practise. After its questions you can write the next version yourself and it checks it, or say "draft it". Over time you need it less.
- **Tells you when to leave it alone.** If your message already works, it says "Send it as it is".
- **Helps you step back.** If the draft is heated, it first asks what happened in facts only, and how a neutral person who wants the best for both of you would describe it.

## What it will not do

- Change what you mean or tell you your feelings are wrong.
- Decide who is right.
- Write something meant to win, pressure or guilt.
- Replace a therapist or a real conversation.
- Promise that a better message fixes a relationship. It makes the message clearer.

## What it is built on

Most of the rules come from published research. The full list of 48 sources, with the numbers and the limits, is in [references/psychology.md](references/psychology.md).

| Research | Rule in Unlexify |
|---|---|
| Overall and McNulty: how people ask a partner for change | Say the problem and the ask plainly. Soften the manner, never the content |
| Gottman: the habits that wreck an argument | Take out contempt and character attacks. Offer a repair line when a talk has gone wrong |
| Christensen: one person pushing while the other pulls away | One message, one ask, then stop |
| Gross: what happens when people hide a feeling | The feeling stays in the message |
| Kross, Finkel and Gross: looking at a fight as an outsider | Step back and see it as an outsider would before writing |
| Lieberman: putting feelings into words | Find the precise feeling word |
| Stress research | Wait before sending after an argument |

It also leaves out popular claims the research does not support, such as "amygdala hijack" and "name it to tame it".

## Install

### Claude Code

1. Open Claude Code.
2. Type `/plugin marketplace add monkbay/unlexify` and press Enter.
3. Type `/plugin install unlexify@unlexify` and press Enter. If it asks where to install, choose the option for yourself.
4. Close Claude Code and open it again.
5. Type `/unlexify` and then what you want to say. If `/unlexify` is not in the list, choose `/unlexify:unlexify`.

If step 2 fails, update Claude Code and try again.

### Claude.ai and Claude Desktop

Download this repository as a ZIP (**Code → Download ZIP**) and upload it as a skill in Settings. There are no slash commands there, so start your message with "Use Unlexify:" and then your text.

### For developers

With Node.js installed, this also works:

```bash
npx skills add monkbay/unlexify --global --agent claude-code
```

## How to use it

| You type | What happens |
|---|---|
| `/unlexify` then your draft or your thoughts | It decides whether to ask questions or rewrite |
| `/unlexify coach` then your draft | Questions and feedback only. You write every version |
| `/unlexify quick` then your draft | Rewrite only |
| `/unlexify reply` then their message and what you want to say back | Helps you answer what they actually asked |
| `/unlexify what is this?` | It explains itself |

You can write in any language or a mix. It answers in the language you use.

Three tips:

1. Paste the raw version. It works better with what you really think than with a cleaned-up draft.
2. Answer its questions honestly, in one sentence each.
3. Read the "Practise" line and try it on your next message before you ask Unlexify.

## Check it yourself

Before you send anything, with or without Unlexify:

- Is it one topic?
- Is there one real example?
- Is the feeling there, in one sentence?
- Is there one ask the other person can say yes or no to?

## Privacy

Unlexify is only a set of instructions for Claude. It adds no storage or tracking of its own, and whoever published it cannot see what you paste. Your text is handled like anything else you type into Claude. If you share a Claude account or a computer with someone, they can open past conversations there.

## License

MIT

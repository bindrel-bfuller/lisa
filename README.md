# Lisa

Lisa is a personal learning assistant you work with inside Claude Desktop. You
name something you want to learn, and Lisa builds a course on it. Then she teaches
you one session at a time, quizzes you, and brings back what you missed until you
have it.

Your courses and your record of what you know stay on your own computer, in a
folder of plain files that you own.

**Status:** an early release (v0.1), tested on Windows and Mac. Feedback is very
welcome (see below).

## What she does

- **Builds a course from a topic.** Name any topic, or ask for some ideas. Lisa
  lays out units and lessons in teaching order, placing the course on her own
  map of 26 content areas of learning. In Personal Finance, Artificial
  Intelligence, Mathematics, and Business and Work, 753 topics come ready to
  teach, so a topic is taught the same way in every course. In the first two,
  the facts are checked against sources. Any other topic works too.
- **Builds it for your purpose.** Lisa asks what a course is for, if you
  haven't said, and sets its lessons, examples and questions in that context.
  If you tell her about your work, she asks before keeping it, so later courses
  can use it. Each lesson opens by tying its unit to that purpose.
- **Teaches the pieces, then putting them together.** Some topics combine
  others: working out a week's net pay takes overtime, payroll tax and
  deductions at once. Lisa teaches the pieces, then the combination, and when
  you're stuck she works out whether the gap is a piece or putting them
  together.
- **Teaches, then checks.** Each lesson ends with a short quiz. Lisa's server
  scores every answer, not the chat, and records it as evidence. Ask her to
  "explain it another way" and she teaches the topic by a different route.
- **Keeps to the right answer.** If you push back on a wrong answer, Lisa checks
  her working and holds to what's right, kindly. Give her a good reason and she
  says you're right. She won't change a quiz result or make up answers.
- **Asks you to spot what's wrong.** Once you know certain topics on working with
  AI well, a review can show you an assistant's work, such as a prompt or a
  merged summary, and ask what, if anything, is wrong with it.
- **Shows pictures where they help.** Some Mathematics topics come with a
  picture, such as a graph to read or the squares on a right triangle's sides,
  shown as a card at the step that uses it.
- **Lets you practice, if you want to.** By default, Lisa teaches a whole unit
  in one lesson, then quizzes it. Turn practice on and she takes a topic at a
  time: she asks what you already know, lets you try before she shows you, and
  ends each topic with something to try.
- **Writes simpler, if you ask.** Say "use simpler words" and she writes in
  shorter sentences and more common words. Your topics and record stay the
  same.
- **Tells you whose rules a topic describes.** Some topics, such as US income
  tax, describe one place's rules. Tell her where you live, and she tells you
  when a course teaches another place's rules, which may differ from yours.
- **Reviews on a schedule.** A miss comes back the next day. A topic you know
  comes back after longer and longer gaps as your level rises from basic to
  working, solid and mastered.
- **Shows where you stand.** Progress, quiz results and session summaries appear
  as cards in the chat.

## Standards

Lisa's subjects and their terms are her own. Published standards, such as the
National Standards for Personal Financial Education, are a check on them for
gaps, not their structure. Lisa is not affiliated with or endorsed by any
standard's publisher.

## Design

How Lisa is designed, and the learning research behind each part of the
design, is in [DESIGN.md](DESIGN.md).

## What you need

- [Claude Desktop](https://claude.ai/download) on Windows or Mac, signed in.
  Lisa runs on the Node.js that comes with Claude Desktop, so there is nothing
  else to install.
- A Claude plan. Lisa works on any Claude plan, including Free. On Free, creating
  a course and its first lesson can use a whole usage window, and the session
  picks up where it stopped after the limit resets.

## Install

The video shows the steps below, from the downloaded file to Lisa's first
reply.

https://github.com/user-attachments/assets/f29a4e64-2851-4136-adf5-296184f3eed9

1. Download `lisa-<version>.mcpb` from the
   [latest release](https://github.com/bindrel-bfuller/lisa/releases/latest).
2. In Claude Desktop, go to **Settings** > **Desktop app** > **Extensions**,
   and drag the file onto that page. You can also choose it from
   **Advanced settings** > **Install Extension…** on the same page. On a Mac,
   double-clicking the file works too; on Windows, double-clicking asks which
   app to open it with, so use the Extensions page.
3. Claude Desktop shows Lisa's details and a warning that she isn't from
   Anthropic's directory of extensions. Lisa is installed from this page
   instead, so the warning is expected. Choose **Install**.
4. Wait until Lisa shows as running in the list of extensions; opening her
   settings while she is still starting shows an error. Then click **Lisa** and
   set each of the three groups of tools (**Interactive**, **Read** and
   **Write**) to **Always allow**, so they run without asking each time.
   Otherwise Claude asks the first time each tool runs.
5. In a new chat, open the **+** menu and pick Lisa's **Set up** prompt. There
   is no need to restart Claude Desktop.

## Upgrade

**From v0.1.12 or later**, install the new release's `.mcpb` the same way. Your
courses and record are kept. Tools that are new or changed in the release go
back to asking, even if you set them to **Always allow**, so set her three
groups of tools to **Always allow** again. Going back to an earlier release
isn't supported.

**From v0.1.10 or v0.1.11** (the releases installed with `setup.py`), in this
order:

1. Remove the old Lisa: in a chat, open the **+** menu, then **Plugins**; next
   to **Lisa**, open the **…** menu and choose **Remove**.
2. Install the `.mcpb` as above, and set her tools to **Always allow**.

Your courses and record stay in your `Lisa` folder (`%USERPROFILE%\Lisa` on
Windows, `~/Lisa` on Mac) and are kept. The old release folder, such as
`Lisa-app`, is no longer used and is safe to delete.

## Troubleshooting

- **Lisa's tools don't start.** Go to **Settings** > **Desktop app** >
  **Extensions** > **Advanced settings** and make sure **Use built-in Node.js
  for MCP** is on. Turn it off only if you have Node.js 22 or later installed
  yourself.

## Working with Lisa

Lisa's prompts are in the **+** menu of a new chat:

- **Set up**: your name and time zone, once.
- **Create a course**: name a topic, or leave it blank to get some ideas.
- **Start a session**: your next lesson, or a review if one is due.
- **Check progress**: where you stand in a course.
- **Practice on or off**: whether lessons take a topic at a time, with
  something to try.
- **Help** and **Send feedback**.

After the first prompt, plain words work too: "keep going", "how am I doing?",
"explain it another way", "that question is bad", "use simpler words", "I live
in Ontario", "change what you know about me".

## Privacy

- **Your record stays on your computer.** Lisa keeps your courses, lessons,
  questions, record of answers, and anything about you she's asked to keep,
  such as your work or where you live, in your `Lisa` folder
  (`%USERPROFILE%\Lisa` on Windows, `~/Lisa` on Mac), as plain JSON and
  Markdown files. Lisa sends nothing over the network.
- **No account, no tracking.** Lisa has no sign-up of her own and collects no
  usage data.
- **The chat goes to Claude.** As in any Claude conversation, what you and Lisa
  say in the chat, including the lessons, your answers and what she shows
  from your record, goes to Anthropic under your Claude account's terms and
  privacy settings.
- **You can erase it.** Delete the `Lisa` folder to remove your courses and
  record. Lisa keeps no other copy; your past chats stay in Claude.
- **Feedback is public.** Posts in Discussions can be read by anyone, so leave
  out anything personal.

## Feedback

Start with the pinned [Feedback thread](https://github.com/bindrel-bfuller/lisa/discussions/5).
Bugs, confusing moments, bad questions and ideas are all useful. Pick **Send
feedback** from the + menu, and Lisa helps you write it up.

No GitHub account? Send it as a message to
[What's Known on LinkedIn](https://www.linkedin.com/company/whatsknown).

## License

Lisa is free for personal use and other noncommercial purposes under the
[PolyForm Noncommercial License 1.0.0](LICENSE). Using Lisa in a business,
including a company trial, needs written permission: ask through LinkedIn
(above).

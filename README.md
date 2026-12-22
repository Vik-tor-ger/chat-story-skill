# Chat Story

An agent skill for writing stories told entirely as a chat. The reader texts with the characters, and the characters text back.

Made by [folune](https://folune.de), an app for stories you chat with. It is the general version of the skill we write our own stories with.

[Deutsch](README.de.md)

## Install

```bash
npx skills add Vik-tor-ger/chat-story-skill
```

**Claude app:** download [`chat-story.zip`](https://github.com/Vik-tor-ger/chat-story-skill/raw/main/chat-story.zip) and add it as a skill in the settings.

**By hand:** copy `skills/chat-story` into your agent's skills folder, for Claude Code that is `~/.claude/skills/`.

## Try it

- "Write a chat story: someone gets a message from their own number."
- "Turn this idea into a story bible for an AI chat."
- "Write a character card for my villain."
- "Is this chat story gripping? Where would readers quit?"
- "Here is a transcript of my story played by an AI. What went wrong?"

It answers in your language.

## What it does

- Develops an idea into premise, truth, clues and twist
- Writes finished chats, or story bibles an AI can play live
- Builds characters you recognise without their name
- Handles readers who go off course
- Checks choices, logic, endings and AI-sounding lines
- Edits real transcripts: finds tics, broken facts and drifting voices, and writes the prompt fix

## Inside

```
skills/chat-story/
├── SKILL.md                     workflow and storytelling rules
└── references/
    ├── story-bible.md           structure for long or live stories
    ├── character-card.md        template for characters
    ├── checklist.md             check before you publish
    └── transcript-edit.md       check after an AI has played it
```

Plain text only. No scripts, no accounts, no tracking.

## License

[MIT](LICENSE). The stories you write with it are yours.

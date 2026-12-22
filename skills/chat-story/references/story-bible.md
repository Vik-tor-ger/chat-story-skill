# Story bible

For stories played live by an AI, or long stories with choices. Leave out what a short story does not need.

1. **Status.** What came from the user, what is your suggestion, format, age rating, rough reading time
2. **Idea.** Premise, twist, what it is really about, which chats exist, the opening messages word for word
3. **What really happened.** In order. Only the author knows this
4. **Rules of the world** and special rules for telling this story
5. **Memory.** At most three things the story remembers about the reader's choices, each with a later effect
6. **Clues.** Table: clue, what the reader thinks at first, what it means
7. **Chapters.** See below
8. **Endings.** The important lines word for word
9. **Character cards.** See `character-card.md`
10. **Teaser, sources, check.** What is still open

## A chapter

- **What is known here:** the limit of what characters may say. Nothing beyond it leaks
- **Three to five steps.** Each step is one event, with two or three reply suggestions, the main one first
- **Done when:** one short sentence per step that can be checked in the chat, for example "Ruth has asked about the sticker". Name only the last event of the step. The playing AI may claim a step has happened when it has not, so let a second, short check read the chat and answer yes or no
- **Time only moves forward.** If a small detail was skipped, leave it out. Never go back to replay a scene
- **Consequences** for the one or two most likely detours
- **At most one hidden moment:** a condition the reader can stumble upon, and a small reward
- **The pull:** the last line that makes the reader stay

End a step before the reader's decision, not after it.

## Fixed or free?

Write the messages that carry the twist, the clues and the endings word for word. Let the AI improvise the talk in between.

Do not put the twist into the prompt of a character who does not know it. A model that knows a secret can let it slip. Give the character only what they know at that point.

## If there is a paid part

Put the cut right after the strongest cliffhanger of the first third, never in the middle of an answer.

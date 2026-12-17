# Keywords

`config/keywords.json` (or the dashboard):
```json
{
  "celebrate": {"phrases": ["celebrate", "let's celebrate"], "effect": "fireworks", "cooldown": 5, "enabled": true}
}
```
| Field | Meaning |
|---|---|
| key | Name (letters/digits/underscore) |
| `phrases` | One or more phrases, case-insensitive, whole words |
| `effect` | `fireworks`, `confetti`, `hearts`, `applause`, `welcome`, `wave` |
| `cooldown` | Seconds before this keyword may fire again |
| `enabled` | Toggle without deleting |

Dashboard edits apply immediately; hand-edits of the file need a restart.

## Matching rules
1. Text is lowercased, punctuation stripped (apostrophes kept, curly quotes normalised).
2. Phrases must match whole words (`celebrated` ≠ `celebrate`).
3. Longest phrase wins, and each keyword fires at most once per utterance.
4. Same transcript twice within 2 s → ignored (duplicate).
5. Cooldown per keyword.

## Negation
If one of `not, don't, never, can't, won't, without, isn't, wasn't, shouldn't, didn't, doesn't, wouldn't, unless, nor` appears in the **2 words before** a phrase, it is suppressed: *"don't celebrate yet"*, *"let's not celebrate"*. A negated long phrase does not fall back to a shorter one.

**Limits:** "no" is deliberately not a negator (*"no problem, thank you"* must fire); trailing negation (*"celebrate? not yet"*) and sarcasm are not detected; there is no sentence parsing.

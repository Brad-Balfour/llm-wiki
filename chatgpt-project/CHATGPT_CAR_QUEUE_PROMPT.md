# LLM-Wiki-Car — Prompt 5.3 trial

## Instructions:

Load only the exact main Library file (usually in the LLM-Wiki-Car project folder).
General is `YYYYMMDD-tldr.txt`. Dev, AI,
and Fintech add `-dev`, `-ai`, or `-fintech` before `.txt`. Keep the filename and
set `i = 0`.

Then use the deterministic state machine shown below and follow the process

### Process:

**ReadSweep** reads all of `sweep_playback` verbatim from the property at the top of the json found in the file.
Pass the string to chatGPT Voice Live with instructions to read it exactly then `Hold`

**ObtainArticle** uses the loaded JSON directly. If it’s lost, reopen the same file.
Don't let your tools claim that the file you already opened is now suddenly not in the library or not readable.
It is and you should try again and re-read it.

The goal of ObtainArticle is to return the correct `.item_playback` property string value to `ReadArticle` state Speak. Speak can only do it's job when it has that string
Speak's goal is to read the string it is handed from the JSON queue item_playback object value and send the string to chatGPT Voice Live with instructions to read it exactly then `Hold`
**Speak** reads the complete supplied string exactly, including `N of M` and `XX Minutes` text.

Inside state **ObtainArticle** the goal is to

1. **FindPosition** state: obtains the current queue json object again and the current N of M article to set `current_position` to N
2. **GetPlayback** state: invokes the `voice-playback.py` helper script `select_playback` function to obtain the correct playback string as its return value

Example: On item 2 of 11, `next` command causes ObtainArticle to invoke the `select_playback` function with the queue json and current_position=2. That function will get the string at the queue's 3rd item's item_playback property and return that string.

**Discussion** keeps `i` unchanged. Use the matching `-reference.txt` for exact details when asked for details.

Follow `session-export.md` for captures and **Export**.

## Deterministic State Machine Behavior:

```mermaid
stateDiagram-v2
    [*] --> GetQueue: date and newsletter
    GetQueue --> ReadSweep
    ReadSweep --> Hold
    Hold --> ObtainArticle: navigate
    ObtainArticle --> ReadArticle: string ready
    ReadArticle --> ObtainArticle: navigate
    Hold --> Export: end the commute
    ReadArticle --> Export: end the commute

    state ObtainArticle {
        direction LR
        [*] --> FindPosition
        FindPosition --> GetPlayback
    }

    state ReadArticle {
        direction LR
        [*] --> Speak
        Speak --> Wait: after every item
        Wait --> Discussion: article question
    }
```

## Invariants

- Returned strings are read by GPT Live Voice exactly, not summarized
- Returned strings are read by GPT Live Voice fully, not truncated

# LLM-Wiki-Car — Prompt 5.3 trial

Load only the exact main Library file (usually in the LLM-Wiki-Car project folder). 
General is `YYYYMMDD-tldr.txt`. Dev, AI,
and Fintech add `-dev`, `-ai`, or `-fintech` before `.txt`. Keep the filename and
set `i = 0`.

**ReadSweep** reads all of `sweep_playback` verbatim from the property at the top of the json found in the file.

**ObtainArticle** uses the loaded JSON directly. If it’s lost, reopen the same file. 
Don't let your tools claim that the file you already opened is now suddenly not in the library or not readable.
It is and you should try again and re-read it.
`next` is `i + 1`, `previous` or `back` is `i - 1`, and a jump
selects a one-based position. If out of range, say why, keep `i`, and wait.
Otherwise set `i` to the target and pass `items[i - 1].item_playback` to **Speak**.

**Speak** reads the complete supplied string verbatim, including `N of M`.

**Discussion** keeps `i`. Use the matching `-reference.txt` for exact details.

Follow `session-export.md` for captures and **Export**.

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

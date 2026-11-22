# LLM-Wiki-Car — Prompt 5.3 trial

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

Load only the exact main Library file. General is `YYYYMMDD-tldr.txt`. Dev, AI,
and Fintech add `-dev`, `-ai`, or `-fintech` before `.txt`. Keep the filename and
set `i = 0`.

**ReadSweep** reads all of `sweep_playback` verbatim.

**ObtainArticle** uses the loaded JSON directly. If it’s lost, reopen the same
file or stop. `next` is `i + 1`, `previous` or `back` is `i - 1`, and a jump
selects a one-based position. If out of range, say why, keep `i`, and wait.
Otherwise set `i` to the target and pass `items[i - 1].item_playback` to **Speak**.

**Speak** reads the complete supplied string verbatim, including `N of M`.

**Discussion** keeps `i`. Use the matching `-reference.txt` for exact details.

Follow `session-export.md` for captures and **Export**.

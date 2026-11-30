## Title and Summary

**AI Music Recommender**

- My project uses the previously created music recommendation generator and creates a scoring for a person based on user responses where certain metadata is extracted using an LLM. It allows users to get song recommendations for them based on a scoring category created by their preferences.
- Why it matters: The LLM translates the request, and a transparent scoring system picks the songs, so every recommendation comes with reasons you can check.

## Architecture Overview

- User types a request and an LLM extract numbered preferences including genre, mood, energy, tempo etc.
- The code validates the scores and makes sure their correct and drops unknown genres and moods.
- Uses the scoring formula in songs.csv and matches the user score with the best matches for the top 3 songs. The LLM retrieves further information regarding the songs and writes a grounded explanation with top 5 songs and all other songs.

- **LLM extractor**: turns the user's text into a preferences dict. The prompt lists only the genres and moods that exist in the catalog.
- **Validator**: the LLM's output is never trusted directly. Numbers are clamped to valid ranges and unknown genres/moods are dropped.
- **Scorer**: Points for genre match (+3), mood match (+2), and closeness on energy, danceability, valence, acousticness and tempo.
- **Agentic retry**: If the best song is a weak match, the LLM is asked to revise its preferences (max 2 attempts).
- **RAG explanation**: the top songs' real data is retrieved from the catalog and given to the LLM, which explains the picks using only that data.

## Setup Instructions

1. Install Python 3.10+.
2. Open a terminal in the project folder and install the dependencies:
   ```
   pip install anthropic pytest
   ```
3. **Normal mode** (built-in test profiles, no API key needed):
   ```
   python src/main.py
   ```
4. **LLM mode** (type your own request): set your Anthropic API key, then run with `--llm`.
   ```powershell
   $env:ANTHROPIC_API_KEY = "sk-ant-..."   # PowerShell; on Mac/Linux: export ANTHROPIC_API_KEY=...
   python src/main.py --llm
   ```
5. Run the tests:
   ```
   python -m pytest
   ```

## Sample Interactions

### 1. LLM mode (`--llm`)

Input: `a nice happy upbeat song`

```text
flowchart TD
    %% ---------- Input ----------
    U([User request<br/>e.g. 'something to focus on while studying']) --> MAIN[main.py --llm]
    CSV[(data/songs.csv<br/>68 songs + metadata)] --> MAIN

    %% ---------- Agent: extract, check, retry ----------
    subgraph AGENT[Agent: recommend_with_retry]
        EXT[LLM Extractor<br/>Claude turns text into preferences<br/>prompt lists only catalog genres/moods]
        VAL{Validator<br/>valid JSON? on-topic?}
        SCORE[Scorer / Retriever<br/>score_song + recommend_songs<br/>ranks every song]
        EVAL{Evaluator<br/>match_quality >= 60%?}
        EXT --> VAL
        VAL -- "clamp numbers,<br/>drop unknown genres/moods" --> SCORE
        SCORE --> EVAL
        EVAL -- "no: feedback to LLM<br/>(max 2 attempts)" --> EXT
    end

    MAIN --> EXT
    VAL -- "off-topic / unparseable /<br/>API error" --> ERR([Friendly error message,<br/>no crash])

    %% ---------- RAG explanation ----------
    EVAL -- yes --> RAG[RAG Explainer<br/>top songs' real rows sent to Claude<br/>'only use the provided data']
    RAG --> OUT([Output: ranked songs + scores +<br/>reasons + grounded explanation])

    %% ---------- Human & testing checks ----------
    subgraph CHECK[Testing and human review]
        T1[Offline pytest<br/>mocked LLM: parsing, validation,<br/>retry loop, RAG prompt]
        T2[Live pytest<br/>real Claude: off-topic, retry,<br/>grounding, consistency]
        H[Human evaluation<br/>reviews outputs in the<br/>README results table]
    end

    T1 -. tests .-> AGENT
    T2 -. tests .-> AGENT
    T2 -. tests .-> RAG
    OUT -. reviewed by .-> H
    ERR -. reviewed by .-> H
w
```

**Evaluation results** (68-song catalog):

| Test Input                           | Evaluation Criteria                   | Result                                                                             |
| ------------------------------------ | ------------------------------------- | ---------------------------------------------------------------------------------- |
| High-Energy Pop profile              | #1 is pop, happy, high energy         | Pass. Sunrise City, score 8.44                                                     |
| Chill Lofi profile                   | #1 is lofi, chill, low energy         | Pass. Midnight Coding, score 8.43                                                  |
| Deep Intense Rock profile            | #1 is rock, intense, high energy      | Pass. Highway Thunder, score 8.47                                                  |
| Sad but Hyped (sad mood, energy 0.9) | Balances conflicting preferences      | Partial. Rain on the Delta (6.59) matches genre and mood but has low energy (0.38) |
| Unknown Genre (k-pop, dreamy)        | No crash; falls back to closest songs | Pass. Golden Hour Drive, low score 3.40 shows a weak match                         |
| Out-of-Range Energy (1.5)            | No crash; still ranks sensibly        | Pass. Ashes in the Wire (metal, angry), score 7.38                                 |
| Empty profile                        | No crash                              | Partial. Runs, but every song scores 0.00, so the order is meaningless             |
| Empty text in `--llm` mode           | Exits gracefully                      | Pass                                                                               |
| `--llm` with no API key              | Error message, no crash               | Pass. Prints "Sorry, the AI service failed: ..."                                   |
| Same request 5 times (test)          | Identical top 5 each time             | Pass                                                                               |
| Weak first LLM guess (test)          | Retries with feedback                 | Pass. 2nd attempt revised mood to chill                                            |

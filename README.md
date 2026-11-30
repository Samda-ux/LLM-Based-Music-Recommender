## Title and Summary

**AI Music Recommender**

The LLM turns free text into structured preferences including; genre, mood, energy, tempo, danceability, valence, and acousticness. Plain code picks the 68 song catalog against those preferences. The LLM has no ability to pick new songs so it can't invent tracks. The LLM writes a short explanation using only the real data of the songs that were retrieved. Type what you want to hear for examples "something mellow for late night studying" and get ranked song recommendations with a clear reason for each pick.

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

## System Architecture

```mermaid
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
```

## Reflections
- Keeping the LLM into a narrow role, only to translate user queries and for explaining results. Using a deterministic code to do the ranking made the system easy to predict and test to make sure that the LLM does not randomly request songs that do not match up with user preferences. The LLM also has several guardrails including irrelevant requests that cannot be translated to music requests sends error messages. Overall it went quite well for the project that I was trying to make.

## Limitations
- It was a small synthetic catalog that made it so songs sometimes defaulted to closest available matches instead of real matches. Using a hand tuned scoring formula was arbitrary and might not match another persons wants or needs. The LLM's interpretations can vary quite widely as it might give different scores for the same user query. It also has no memory which prevents users from creating an LLM that is curated towards their preferences.

Thank you for reading and I had a lot of fun making this project and I hope it is useful to all of you in some capacity.

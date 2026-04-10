# DistortAI Semantic Drift Observatory

A personality driven AI hallucination simulator that corrupts factual statements
across multiple generations, visualising how semantic drift accumulates over time.

Built for IAT 460 Generative Systems - Simon Fraser University.

What It Does

DistortAI takes a factual statement and applies personality-driven mutation
operators across successive generations, corrupting named entities (places,
people, dates, organisations) while preserving grammatical fluency.

Each generation produces:
- A mutated text output with word-level diff highlighting
- Truth Integrity, Confidence, and Distortion scores
- A Julia set fractal with distortion-proportional noise

Two modes:
- **Experiment Mode** — One personality, up to 6 generations
- **Telephone Mode** — All 5 personalities in a chain relay

---

## Personalities

| Personality    | Style         | Behaviour                                      |
|----------------|---------------|------------------------------------------------|
| Trickster      | Smug          | Substitutes, inverts, repeats, deletes         |
| Gen Z Menace   | Chaotic       | Substitutes entities, inverts claims           |
| Overanalyst    | Formal        | Wraps corruption in academic language          |
| DistortAI      | Hostile       | Aggressively denies the original statement     |
| Forgetful      | Fading        | Progressively deletes words across generations |

---

## Setup Instructions

### 1. Requirements

- Python 3.8 or higher
- Google Colab (recommended) or a local Jupyter environment

---

### 2. Install Dependencies

Run this in the first cell:

```python
!pip install -q gradio pillow matplotlib numpy
!pip install -q spacy
!python -m spacy download en_core_web_sm -q
```

---

### 3. Run the Notebook

If using **Google Colab**:

1. Open the `.ipynb` file in Google Colab
2. Go to `Runtime → Run all` (Ctrl + F9)
3. Wait for all blocks to finish (spaCy download takes ~30 seconds)
4. A Gradio public URL will appear at the bottom of the last cell
5. Click the link to open the app

If running **locally**:

```bash
pip install gradio pillow matplotlib numpy spacy
python -m spacy download en_core_web_sm
jupyter notebook Tawshif_IAT_460_Final_Project.ipynb
```

Then run all cells in order.

---

### 4. Using the App

**Experiment Mode:**
1. Enter a factual statement in the text box
   - Example: `Neil Armstrong was the first person to walk on the Moon in 1969.`
2. Select an AI Personality from the dropdown
3. Set the number of Generations (1–6)
4. Click **Run Experiment**
5. Output cards will appear with highlighted mutations and fractal visuals

**Telephone Mode:**
1. Enter a factual statement
2. Set Relay Depth (2–5 personalities in sequence)
3. Click **Start Telephone Chain**
4. Each card shows one personality's retelling of the previous output

---

### 5. Reading the Output

- **Highlighted words** (coloured) = words changed from the original
- **White words** = preserved from the original statement
- **Truth Integrity** = how much factual content remains (higher = more accurate)
- **Confidence** = how certain the personality claims to be (note: can be high even when truth is low)
- **Distortion** = how far the output has drifted from the source
- **Status levels**: STABLE → DRIFTING → UNSTABLE → CORRUPTED → DELUSIONAL
- **Fractal noise** increases proportionally with distortion level

---

### 6. Recommended Test Inputs

| Input | Best Personality | Why |
|-------|-----------------|-----|
| `Neil Armstrong was the first person to walk on the Moon in 1969.` | Trickster | Named entities corrupt clearly |
| `The Amazon River is the largest river by discharge volume in the world.` | Overanalyst | Shows fluency preserved while facts corrupt |
| `Paris is the capital of France and home to the Eiffel Tower.` | Telephone Mode | Multiple entities to corrupt across relay |
| `The Great Wall of China was built during the Ming Dynasty.` | DistortAI | Hostile denial mode works well on historical facts |

---

## Known Issues

- If you see `NameError: PERSONALITY_NAMES is not defined`, run all cells
  from the top using `Runtime → Run all`
- The Gradio CSS deprecation warning is harmless and does not affect functionality
- Short inputs (1–2 words) may not trigger NER detection and will fall back
  to generic substitution

---

## Tech Stack

| Component | Library |
|-----------|---------|
| Interface | Gradio |
| NER Engine | spaCy (en_core_web_sm) |
| Fractal Rendering | NumPy + Matplotlib |
| Image Processing | Pillow |
| Text Diff | Python difflib + regex |

---

## Project Context

**Course:** IAT 460 — Generative Systems
**Institution:** Simon Fraser University
**Author:** Tawshif Al Mehrab
**Year:** 2026

DistortAI is positioned as both a computational creativity artefact and an
AI media literacy tool, making the mechanics of hallucination observable
and legible for non-expert audiences.

---

## License

For academic and educational use only.

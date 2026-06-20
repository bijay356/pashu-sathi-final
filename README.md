<p align="center">
  <img src="demo/pashu-sathi-logo.png" width="200" alt="Pashu Sathi Logo">
</p>

# Pashu Sathi (पशु साथी)

Offline Nepali veterinary AI assistant for rural livestock farmers, powered by Gemma 4 and Ollama.

Pashu Sathi helps farmers describe livestock symptoms in simple Nepali and receive safe first-aid guidance, urgency levels, and veterinarian referral advice. It is designed for villages where internet access is unreliable and licensed veterinary support is not always immediately available.

## Why It Matters

Nepal has millions of livestock farmers, but many rural communities have limited access to timely veterinary advice. A sick buffalo, cow, goat, calf, or poultry flock can create a major financial loss for a family.

Pashu Sathi is built to be:

- **Offline-first**: Runs locally after setup.
- **Nepali-first**: Responds in Devanagari Nepali.
- **Safety-first**: Does not prescribe specific drug names, brands, or doses.
- **Voice-friendly**: Farmers with limited literacy can speak their problem instead of typing.
- **Vet-bridging**: Safely guides farmers toward licensed veterinary care.

## Project Structure

```text
pashu-sathi/
+-- demo/
|   +-- screenshots/       # Preview images of covered diseases
|   +-- pashu-sathi-logo.png
+-- index.html             # The main local web interface for the AI
+-- Modelfile              # The custom Ollama model configuration
+-- pashu_sathi_knowledge.docx
+-- pashu_sathi_prompt.txt
+-- README.md              # This file
```

## Key Features

* **Nepali Devanagari Guidance**: Clear, localized veterinary advice.
* **Voice Input**: Integrated microphone button for illiterate/semi-literate users.
* **Text-to-Speech Playback**: Answers can be read aloud.
* **Local Processing**: Securely connects to a local Ollama instance running the `pashu` model.
* **Conservative Safety Policy**: Prioritizes first aid and strict veterinarian referral.

## Covered Conditions

The AI is specifically tuned to recognize and advise on the following critical livestock conditions:

1. Mastitis (थुनेलो)
2. Foot and Mouth Disease (खोरेत)
3. Bloat (पेट फुल्ने)
4. Milk Fever
5. Calf Diarrhea
6. Internal Parasites
7. Retained Placenta
8. PPR
9. Newcastle Disease
10. Heat Stress

## Run Locally

### 1. Install Dependencies
You need a basic Windows/Linux/Mac laptop (no GPU required).
1. Install [Ollama](https://ollama.com/).

### 2. Pull the Base Model
```bash
ollama pull gemma4
```

### 3. Create the Custom Model
Use the included `Modelfile` to create the localized `pashu` AI:
```bash
ollama create pashu -f Modelfile
```

### 4. Run the Assistant
```bash
ollama run pashu
```

### 5. Open the Interface
Open `index.html` in your web browser. The page will automatically connect to your local Ollama server at `http://127.0.0.1:11434`.

**Example query:**
> मेरो भैंसीको थन सुन्निएको छ, दूधमा रगत आएको छ। के गर्ने?

## Voice Mode

The demo page includes a microphone button so farmers can speak their problem. Browser speech recognition support depends on the browser and device. If speech recognition is unavailable, the text mode remains available.

The answer can also be read aloud with the speaker button. The demo cleans markdown and English medical labels before speaking so playback is smoother for Nepali farmers.

## Safety Policy

**Pashu Sathi is NOT a replacement for a licensed veterinarian.**

**It does NOT provide:**
* Specific drug names or brand names.
* Precise chemical doses (e.g., ml, tablets, mg/kg).
* A final medical diagnosis.

**It DOES provide:**
* Symptom checks.
* Safe, non-medical first aid.
* Urgency assessment.
* Encouragement to contact a local vet immediately.

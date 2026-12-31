# Model card for rasa_female (medium)

* Language: hi_IN (Hindi, India)
* Speakers: 1
* Quality: medium
* Samplerate: 22,050Hz

## Dataset

* URL: https://huggingface.co/datasets/ai4bharat/Rasa
* License: Attribution 4.0 International

The female speaker of AI4Bharat Rasa (Varadhan et al., "Rasa: Building Expressive Speech Synthesis Systems for Indian Languages in Low-resource Settings", Interspeech 2024). Training used a 10-hour subset of the neutral recordings (8,569 clips); the emotion styles were left out, as were lines with digits or Latin letters. Bracketed English glosses and zero-width joiners were removed, and lines with a nukta after a letter that does not take one (typing errors espeak-ng spells out) were dropped.

## Training

Finetuned from the U.S. English hifi_tts_92 base model (medium quality; the voice of Cori Samuel, Hi-Fi TTS reader 92), with MRD and SDP.

Default inference settings are noise_scale 0.5 and noise_w 0.333.

Requires Piper 1.5 or higher.

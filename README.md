# 🎙️ Free AI Voice Cloning Template (F5-TTS)

A plug-and-play Google Colab notebook template for zero-shot voice cloning using the open-source **F5-TTS** (`F5TTS_v1_Base`) model and **Vocos** 24kHz vocoder on a free **Tesla T4 GPU**—with zero server setup or paid subscriptions.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/labonysur-cloud/YOUR_REPO_NAME/blob/main/Free_AI_Voice_Clone_Template.ipynb)
[![Hugging Face Model](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-SWivid%2FF5--TTS-yellow)](https://huggingface.co/SWivid/F5-TTS)

---

## ✨ Features

* **Zero Local Hardware Required:** Runs end-to-end on Google Colab's free T4 GPU runtime.
* **Fast CLI Inference:** Uses `f5-tts_infer-cli` with `F5TTS_v1_Base` and batched text generation.
* **Multi-Format Input:** Supports `.wav`, `.mp3`, and `.ogg` reference voice clips.
* **Instant Browser Playback & Export:** Plays the generated `.wav` file directly inside the notebook and downloads `/content/cloned_voice.wav` automatically.

---

## 🚀 Quick Start

1. **Open the Notebook:** Click the **Open In Colab** badge above (or upload `Free_AI_Voice_Clone_Template.ipynb` to Google Colab).
2. **Enable Free GPU:** Go to **Runtime → Change runtime type**, select **T4 GPU**, and click **Save**.
3. **Install & Verify GPU:** Run Step 1 to install `f5-tts` and confirm `torch.cuda.is_available()` returns `True`.
4. **Upload Reference Voice:** Run Step 2 and upload a clean, noise-free **10–15 second** recording of your voice (`ref_audio`).
5. **Set Transcript & Target Script:**
   * `ref_text`: Enter the **exact** words spoken in your uploaded reference clip.
   * `gen_text`: Enter the new script you want your cloned voice to speak.
6. **Generate & Download:** Run Steps 3 and 4 to generate, preview, and download `cloned_voice.wav`.

---

## 📂 Repository Structure

```text
├── Free_AI_Voice_Clone_Template.ipynb   # Clean, ready-to-run Colab notebook template
└── README.md                            # Project documentation & setup guide

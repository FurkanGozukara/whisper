<!-- SECOURSES:START -->
<div align="center">

# OpenAI Whisper: Speech to Text and Subtitles in Many Languages

**Whisper is OpenAI's speech recognition model for transcription, translation and language detection. See how to run it on Windows and in the faster SECourses Whisper-WebUI app.**

<a href="https://www.patreon.com/posts/145395299"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click"></a>
<a href="https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://www.patreon.com/posts/145395299)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [openai/whisper](https://github.com/openai/whisper)

Whisper turns speech into text, translates speech to English and detects the spoken language. OpenAI trained it on a large and varied set of audio. This repository is a copy of the official Python package and command line tool from April 2023.

SECourses uses Whisper inside Whisper-WebUI Premium, which adds a web page, batch work, speaker labels and subtitle files for editors and YouTube. The older tutorials below show the original command line tool on Windows.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><img src="https://img.youtube.com/vi/yzNhkC3aQuA/maxresdefault.jpg" width="100%" alt="An Easy Way to Get SRT Subtitles From Your Videos on Windows: Whisper-WebUI Premium"></a><br><a href="https://www.youtube.com/watch?v=yzNhkC3aQuA"><b>An Easy Way to Get SRT Subtitles From Your Videos on Windows: Whisper-WebUI Premium</b></a><br><a href="https://furkangozukara.com/videos/turn-any-video-into-subtitles-in-seconds-on-your-pc-whisper-webui/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><img src="https://img.youtube.com/vi/msj3wuYf3d8/maxresdefault.jpg" width="100%" alt="Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)"></a><br><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><b>Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)</b></a><br><a href="https://furkangozukara.com/videos/how-to-do-free-speech-to-text-transcription-better-than-google/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=4lAk6sf1qF8"><img src="https://img.youtube.com/vi/4lAk6sf1qF8/maxresdefault.jpg" width="100%" alt="Huge Subtitle Upgrade: Canary Qwen 2.5B Speech-to-Text App With SRT, VTT, TXT, TSV, LRC"></a><br><a href="https://www.youtube.com/watch?v=4lAk6sf1qF8"><b>Huge Subtitle Upgrade: Canary Qwen 2.5B Speech-to-Text App With SRT, VTT, TXT, TSV, LRC</b></a><br><a href="https://furkangozukara.com/videos/the-new-best-ai-subtitle-model-canary-qwen-2-5b-tested-against/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=AJV_9pqSgng"><img src="https://img.youtube.com/vi/AJV_9pqSgng/maxresdefault.jpg" width="100%" alt="Transcribe 26 Minutes of Audio in Under a Minute: Whisper on Salad Cloud GPUs (2024 Tutorial)"></a><br><a href="https://www.youtube.com/watch?v=AJV_9pqSgng"><b>Transcribe 26 Minutes of Audio in Under a Minute: Whisper on Salad Cloud GPUs (2024 Tutorial)</b></a><br><a href="https://furkangozukara.com/videos/transcribe-26-minutes-of-audio-in-under-a-minute-whisper-on-salad/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=q8Q8CCDdSKo"><img src="https://img.youtube.com/vi/q8Q8CCDdSKo/maxresdefault.jpg" width="100%" alt="RTX 3060 for AI: 22x Faster Than My i7 CPU and 6x Faster Than a GTX 1050 Ti (Whisper Test, 2022)"></a><br><a href="https://www.youtube.com/watch?v=q8Q8CCDdSKo"><b>RTX 3060 for AI: 22x Faster Than My i7 CPU and 6x Faster Than a GTX 1050 Ti (Whisper Test, 2022)</b></a><br><a href="https://furkangozukara.com/videos/how-good-is-rtx-3060-for-ml-ai-deep-learning-tasks-and-comparison/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/): Whisper-WebUI Premium turns video or audio into subtitles in 100 languages; its INT8 engine transcribed a 1 hour 29 minute lecture in 32 seconds.
- [Whisper-WebUI Premium Guide: Transcribe 10 Minutes in 4 Seconds](https://furkangozukara.com/apps/whisper-webui-premium-guide-transcribe-10-minutes-in-4-seconds/): Whisper-WebUI Premium turns video and audio into subtitles and transcripts on Windows; this full guide covers 3 engines, 6 export formats and batch folders.
- [Local ElevenLabs Alternative: Voice Cloning, TTS, Transcription and AI Music on Your Own GPU](https://furkangozukara.com/guides/elevenlabs-alternative-local-voice-cloning-tts/): Looking for an ElevenLabs alternative? Run voice cloning, offline text to speech, transcription, music and lip sync locally on your own GPU. Apps and speeds.
- [RTX 5090 vs 4090 vs 3090 Ti: Measured AI Speeds for Video, Image, Training and Speech](https://furkangozukara.com/guides/gpu-benchmarks-rtx-5090-4090-3090-ai-speeds/): RTX 5090 AI benchmark from real tutorial runs: Wan 2.1, FLUX, LoRA training, Whisper and TTS speeds on RTX 5090, 4090, 3090 Ti, 3060 and cloud GPUs.
- [Voice, Text-to-Speech, Transcription and Music AI](https://furkangozukara.com/topics/voice-tts-music/): Ultimate TTS and voice cloning, IndexTTS, RVC, Whisper-WebUI transcription, ACE-Step and LeVo song generators, MMAudio and other audio apps.

## 🧩 Related SECourses apps and posts

- **[Canary Qwen 2.5B vs Whisper: Open Source Subtitle Generator Full Guide](https://www.patreon.com/posts/157132374)**: Canary Qwen 2.5B in the Whisper-WebUI Premium app reached 5.91% WER and up to 46x real-time speed, ahead of Whisper Large V3 for English subtitles. ([guide](https://furkangozukara.com/apps/canary-qwen-2-5b-vs-whisper-open-source-subtitle-generator-full-guide/))
- **[SECourses Video Captioner Pro: 1-Click Video, Image & Audio Captions](https://www.patreon.com/posts/168757767)**: SECourses Video Captioner Pro captions video, images and sound, transcribes speech with Whisper and builds training datasets using 21 checkpoint variants. ([guide](https://furkangozukara.com/apps/secourses-video-captioner-pro-1-click-video-image-audio-captions/))

## ❓ Questions and answers

**How do I make subtitles with Whisper on Windows?**

Use the command line tool as shown in the 2022 guide above, or use Whisper-WebUI, where you drop a video on a web page and save an SRT file.

**Where do I get the Whisper app with an installer?**

The 1-click installer is on the [Whisper-WebUI Premium post on Patreon](https://www.patreon.com/posts/145395299).

**How much VRAM does Whisper need?**

The table in the original project lists about 1 GB for the tiny and base models, 2 GB for small, 5 GB for medium and 10 GB for large.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Whisper

[[Blog]](https://openai.com/blog/whisper)
[[Paper]](https://arxiv.org/abs/2212.04356)
[[Model card]](https://github.com/openai/whisper/blob/main/model-card.md)
[[Colab example]](https://colab.research.google.com/github/openai/whisper/blob/master/notebooks/LibriSpeech.ipynb)

Whisper is a general-purpose speech recognition model. It is trained on a large dataset of diverse audio and is also a multitasking model that can perform multilingual speech recognition, speech translation, and language identification.


## Approach

![Approach](https://raw.githubusercontent.com/openai/whisper/main/approach.png)

A Transformer sequence-to-sequence model is trained on various speech processing tasks, including multilingual speech recognition, speech translation, spoken language identification, and voice activity detection. These tasks are jointly represented as a sequence of tokens to be predicted by the decoder, allowing a single model to replace many stages of a traditional speech-processing pipeline. The multitask training format uses a set of special tokens that serve as task specifiers or classification targets.


## Setup

We used Python 3.9.9 and [PyTorch](https://pytorch.org/) 1.10.1 to train and test our models, but the codebase is expected to be compatible with Python 3.8-3.10 and recent PyTorch versions. The codebase also depends on a few Python packages, most notably [OpenAI's tiktoken](https://github.com/openai/tiktoken) for their fast tokenizer implementation and [ffmpeg-python](https://github.com/kkroening/ffmpeg-python) for reading audio files. You can download and install (or update to) the latest release of Whisper with the following command:

    pip install -U openai-whisper

Alternatively, the following command will pull and install the latest commit from this repository, along with its Python dependencies:

    pip install git+https://github.com/openai/whisper.git 

To update the package to the latest version of this repository, please run:

    pip install --upgrade --no-deps --force-reinstall git+https://github.com/openai/whisper.git

It also requires the command-line tool [`ffmpeg`](https://ffmpeg.org/) to be installed on your system, which is available from most package managers:

```bash
# on Ubuntu or Debian
sudo apt update && sudo apt install ffmpeg

# on Arch Linux
sudo pacman -S ffmpeg

# on MacOS using Homebrew (https://brew.sh/)
brew install ffmpeg

# on Windows using Chocolatey (https://chocolatey.org/)
choco install ffmpeg

# on Windows using Scoop (https://scoop.sh/)
scoop install ffmpeg
```

You may need [`rust`](http://rust-lang.org) installed as well, in case [tiktoken](https://github.com/openai/tiktoken) does not provide a pre-built wheel for your platform. If you see installation errors during the `pip install` command above, please follow the [Getting started page](https://www.rust-lang.org/learn/get-started) to install Rust development environment. Additionally, you may need to configure the `PATH` environment variable, e.g. `export PATH="$HOME/.cargo/bin:$PATH"`. If the installation fails with `No module named 'setuptools_rust'`, you need to install `setuptools_rust`, e.g. by running:

```bash
pip install setuptools-rust
```


## Available models and languages

There are five model sizes, four with English-only versions, offering speed and accuracy tradeoffs. Below are the names of the available models and their approximate memory requirements and relative speed. 


|  Size  | Parameters | English-only model | Multilingual model | Required VRAM | Relative speed |
|:------:|:----------:|:------------------:|:------------------:|:-------------:|:--------------:|
|  tiny  |    39 M    |     `tiny.en`      |       `tiny`       |     ~1 GB     |      ~32x      |
|  base  |    74 M    |     `base.en`      |       `base`       |     ~1 GB     |      ~16x      |
| small  |   244 M    |     `small.en`     |      `small`       |     ~2 GB     |      ~6x       |
| medium |   769 M    |    `medium.en`     |      `medium`      |     ~5 GB     |      ~2x       |
| large  |   1550 M   |        N/A         |      `large`       |    ~10 GB     |       1x       |

The `.en` models for English-only applications tend to perform better, especially for the `tiny.en` and `base.en` models. We observed that the difference becomes less significant for the `small.en` and `medium.en` models.

Whisper's performance varies widely depending on the language. The figure below shows a WER (Word Error Rate) breakdown by languages of the Fleurs dataset using the `large-v2` model. More WER and BLEU scores corresponding to the other models and datasets can be found in Appendix D in [the paper](https://arxiv.org/abs/2212.04356). The smaller, the better.

![WER breakdown by language](https://raw.githubusercontent.com/openai/whisper/main/language-breakdown.svg)



## Command-line usage

The following command will transcribe speech in audio files, using the `medium` model:

    whisper audio.flac audio.mp3 audio.wav --model medium

The default setting (which selects the `small` model) works well for transcribing English. To transcribe an audio file containing non-English speech, you can specify the language using the `--language` option:

    whisper japanese.wav --language Japanese

Adding `--task translate` will translate the speech into English:

    whisper japanese.wav --language Japanese --task translate

Run the following to view all available options:

    whisper --help

See [tokenizer.py](https://github.com/openai/whisper/blob/main/whisper/tokenizer.py) for the list of all available languages.


## Python usage

Transcription can also be performed within Python: 

```python
import whisper

model = whisper.load_model("base")
result = model.transcribe("audio.mp3")
print(result["text"])
```

Internally, the `transcribe()` method reads the entire file and processes the audio with a sliding 30-second window, performing autoregressive sequence-to-sequence predictions on each window.

Below is an example usage of `whisper.detect_language()` and `whisper.decode()` which provide lower-level access to the model.

```python
import whisper

model = whisper.load_model("base")

# load audio and pad/trim it to fit 30 seconds
audio = whisper.load_audio("audio.mp3")
audio = whisper.pad_or_trim(audio)

# make log-Mel spectrogram and move to the same device as the model
mel = whisper.log_mel_spectrogram(audio).to(model.device)

# detect the spoken language
_, probs = model.detect_language(mel)
print(f"Detected language: {max(probs, key=probs.get)}")

# decode the audio
options = whisper.DecodingOptions()
result = whisper.decode(model, mel, options)

# print the recognized text
print(result.text)
```

## More examples

Please use the [🙌 Show and tell](https://github.com/openai/whisper/discussions/categories/show-and-tell) category in Discussions for sharing more example usages of Whisper and third-party extensions such as web demos, integrations with other tools, ports for different platforms, etc.


## License

Whisper's code and model weights are released under the MIT License. See [LICENSE](https://github.com/openai/whisper/blob/main/LICENSE) for further details.

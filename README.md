# Pashto datasets

Open Pashto data for AI: speech recognition (ASR), text-to-speech (TTS), lip reading, OCR and text. This page lists the datasets I have published and other open Pashto resources I know and use.

د پښتو ژبې پرانیستي ډیټاسېټونه: د وینا پېژندنه، متن ته غږ، او سي ار او متن. هر څوک یې وړیا کارولی شي.

If you work on Pashto AI and can't find what you need, open an issue or start a discussion. I'm happy to help.

## My datasets

All on the [Mozilla Data Collective](https://mozilladatacollective.com/datasets?q=pashto). You need a free account there to download.

### Speech (ASR)

| Dataset | Size | Notes |
|---|---|---|
| [Common Voice Scripted Speech 28.0, Pashto](https://mozilladatacollective.com/datasets/cmxnwyrtq00hl06mnd2vqupqy) | large, growing | Read sentences from many volunteers. CC0. Our Digital Pashto Association campaign has been feeding it since 2025. |
| [Common Voice Spontaneous Speech 6.0, Pashto](https://mozilladatacollective.com/datasets/cmxnwwv3n00he06mn3uug53ec) | growing | People answering questions in their own words. CC0. |
| [Pashto Multi-Speaker Informational Speech Corpus](https://mozilladatacollective.com/datasets/cmvgn9zo7000x07o4w7lexs8z) | 3,880 clips, 8.9 h | Five presenters from Afghanistan and Pakhtunkhwa, with transcripts. |
| [Pashto Single-Speaker Spontaneous Vlog Speech Corpus](https://mozilladatacollective.com/datasets/cmw55bnm300vs07nukjj2iykd) | 799 clips, 1.94 h | Everyday speech recorded outside a studio. |

### Text-to-speech (TTS)

| Dataset | Size | Notes |
|---|---|---|
| [Pashto Book Summaries and Reviews TTS Corpus](https://mozilladatacollective.com/datasets/cmvgn8l8u000t08nwtq4u9tr6) | 1,810 recordings, 5.48 h | One clear voice with matching text. |
| [Pashto Hekmat Aryan Poetry Recitation Corpus](https://mozilladatacollective.com/datasets/cmw24dnk8000q08mqbqk2x6kz) | 270 clips, 0.63 h | A poet reading his own poems. Good for prosody. |

### Audio-visual

| Dataset | Size | Notes |
|---|---|---|
| [Pashto Audio-Visual Speech Corpus](https://mozilladatacollective.com/datasets/cmuzrhfbd006l07nxoe3inrzq) | 9,421 recordings, 12.67 h | Speech, mouth-region video and text. For lip reading, ASR and multimodal models. |

### OCR and handwriting

| Dataset | Size | Notes |
|---|---|---|
| [PashtoAI Vision Corpus](https://mozilladatacollective.com/datasets/cmw24fhe1000o07nxyqhcm3vi) | 46,957 image-text pairs + 30,182 files | Printed text, handwriting, notebooks, pages and PDFs. |

## Other open Pashto resources

| Resource | What it is |
|---|---|
| [Mozilla Common Voice, Pashto](https://commonvoice.mozilla.org/ps) | Record or check Pashto sentences. Every voice helps. |
| [FLEURS (ps_af)](https://huggingface.co/datasets/google/fleurs) | Small Pashto test set used in many ASR papers. |
| [Whisper](https://github.com/openai/whisper) | Speech recognition model that includes Pashto. Weak out of the box, better after fine-tuning. |
| [MMS](https://huggingface.co/facebook/mms-1b-all) | Meta's speech model for 1,000+ languages, including Pashto. |
| [NLLB-200](https://huggingface.co/facebook/nllb-200-distilled-600M) | Translation model; Pashto code is pbt_Arab. |
| [CC-100](https://data.statmt.org/cc-100/) | Large web text collection with a Pashto part (ps). |
| [Pashto Wikipedia dumps](https://dumps.wikimedia.org/pswiki/) | Clean encyclopedic text. |
| [OPUS](https://opus.nlpl.eu/) | Parallel text for translation, search for Pashto (ps). |

## Tools

- [pashto-text-normalizer](https://github.com/JandadJahani/pashto-text-normalizer): clean Pashto text before training (letter forms, digits, spaces, spelling).

## Tips for working with Pashto data

- Normalise text first. Arabic ك and ى, Urdu ہ, گ vs ګ and mixed digits cause many fake "different" words.
- Report CER as well as WER. Pashto spelling varies a lot, so WER alone looks worse than the model really is.
- Keep test speakers out of training. Common Voice has a few speakers with very many clips.
- Check dialects. Southern (Kandahar), northern/eastern (Nangarhar, Peshawar) and central speech differ in sounds and words.

## Cite

If you use these datasets in research, please cite the dataset page and our paper on the Pashto Common Voice corpus in Procedia Computer Science (KES 2026), with Mursal Dawodi and Jawid Ahmad Baktash.

GitHub's "Cite this repository" button gives the details too.

## Contribute

- Add a missing open Pashto resource: open a pull request with a link and one line about it.
- Questions and ideas: use Discussions.
- Want to record Pashto? Go to [Common Voice](https://commonvoice.mozilla.org/ps).

Keywords: Pashto dataset, Pashto speech dataset, Pashto ASR, Pashto speech recognition, Pashto TTS, Pashto text-to-speech, Pashto OCR, Pashto handwriting dataset, Pashto corpus, Pashto NLP, Pashto AI, Pushto, Pakhto, Afghan languages, low-resource languages.
پښتو ډیټاسېټ، د پښتو وینا ډیټاسېټ، د پښتو وینا پېژندنه، پښتو مصنوعي ځیرکتیا، پښتو کورپس.

Maintained by [Jandad Jahani](https://github.com/JandadJahani), Digital Pashto Association.

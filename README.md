# Cross-Speaker Encoding Network for Multi-Talker Speech Recognition

<em> International Conference on Acoustics, Speech, and Signal Processing (ICASSP), 2024</em>

[Paper Poster](assets/poster.pdf) | [PDF Paper](https://arxiv.org/pdf/2401.04152v1.pdf) | [HTML Paper](https://arxiv.org/html/2401.04152v1) 

<img src="assets/img.png" width=100%>
 
This repository contains the core implementation of the <em>Cross-Speakre Encoding (CSE)</em> and <em>CSE-SOT </em> network. 


## Requirements
- ESPnet and its required dependencies
- Additional packages used for scoring can be found in `./scoring/requirements.txt`

## Usage
To use this code, please:
1. Replace the original ESPnet code with code under the `./espnet2-patch` directory
2. Copy `run.sh`, `asr_local.sh`, `config/` and the contents of `scoring/` into the [ESPnet 202209 LibriSpeech recipe directory](https://github.com/espnet/espnet/tree/v.202209/egs2/librispeech/asr1) and place `local/scoring.sh` in its `local/` directory.
3. Run `./run.sh` from that directory. The demo starts at stage 10 and assumes the multi-talker data, tokenizer and stage 9 statistics are already prepared. The [AliMeeting-based script](https://github.com/yufan-aslp/AliMeeting/blob/692a034fd510f1720f547c2c91e0fbadc9c24bf2/asr/asr_local.sh) uses AliMeeting-specific data preparation in stage 1.
4. For permutation-invariant scoring, set `decode_root` in the copied `run_pi_scoring.sh` to the decoding directory and run `./run_pi_scoring.sh` from the recipe directory. Both scoring steps require `sclite`.

Please note that this code was developed under <b>ESPnet 202209 version</b> and could be incompatible with later versions.

## Acknowledgements
This repository is based on [ESPnet speech processing toolkit](https://github.com/espnet/espnet), version 202209.

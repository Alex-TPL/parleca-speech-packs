# Parleca speech packs

Language packs for the speech recognition built into the [Parleca](https://parleca.com) app.

Parleca can listen to spoken answers on the phone itself, with no network. For that the app
downloads the pack of the learner's language once, from the releases of this repository.

## What is here

Release `packs-1` holds:

- 36 language packs, `<languages>.tzf.gz` (30 to 39 MB each). The name lists the languages of
  the pack, for example `en-ru-uk.tzf.gz` or `fr-de.tzf.gz`.
- the voice detector `silero_vad.onnx.gz`, which every pack works with.

The files are unchanged copies of the model files of
[TinyASR](https://github.com/dkaraush/tinyasr) at commit
`c2e03f26442ab2e4b9e14c3919a85eede2f86d84`. This is the version the recognition library of
the app is built from, so the packs and the library always match.

## Licences

- The language packs are part of TinyASR and are licensed under the Apache License 2.0, see
  [LICENSE](LICENSE). The models were trained primarily on
  [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet,
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)); see the dataset card for the
  attribution of its sources. The Uzbek model was trained in collaboration with
  [kotib.ai](https://kotib.ai/).
- The voice detector is [Silero VAD](https://github.com/snakers4/silero-vad), MIT licence, see
  [SILERO_VAD_LICENSE](SILERO_VAD_LICENSE).

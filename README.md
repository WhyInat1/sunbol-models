# sunbol-models

Model files for [Sunbol](https://github.com/WhyInat1/sunbol), the open-source speech engine for Indian languages and English. This repository holds no code. It is the **checksum and provenance record** for the model files Sunbol downloads. The files themselves are hosted on Hugging Face at [`https://huggingface.co/WhyInat1/indic-conformer-600m-onnx`](https://huggingface.co/WhyInat1/indic-conformer-600m-onnx) (a public model repository, MIT, no login), so that a plain `pip install sunbol` can download the Indian-language model with no account and no API key.

Sunbol downloads these files on first use and checks each file's size and SHA-256 against the values pinned in its own `models.json` before using it. A changed or replaced file is refused, never used.

## Model: IndicConformer 600M ONNX (`ff6bbf95`)

| | |
|---|---|
| Model | IndicConformer 600M multilingual, ONNX export (CTC decoder files only) |
| Author | [AI4Bharat](https://ai4bharat.iitm.ac.in/) (IIT Madras) |
| Upstream | [`ai4bharat/indic-conformer-600m-multilingual`](https://huggingface.co/ai4bharat/indic-conformer-600m-multilingual) on Hugging Face |
| Bytes taken from | the public mirror `sunilmahendrakar/indic-conformer-600m-multilingual`, revision `ff6bbf95f1e30b772248f0b2ddb1dd1f0a20b422` (its files are identical to the upstream ones; CTC files only) |
| Licence | MIT, as declared by the upstream model card (see [LICENSE](LICENSE)) |
| Files | 373 (1 `config.json` + 372 files from the upstream `assets/` folder), 2,496,903,482 bytes in total |
| Changes | None. Every file is byte-identical to its upstream file. Nothing was converted, quantised or renamed inside the files. |
| Checksums | [SHA256SUMS](SHA256SUMS), one line per file: `<sha256>  <file name>` |

### File names

`SHA256SUMS` lists each file by its file name only (upstream `assets/encoder.onnx` appears as `encoder.onnx`; `config.json` stays `config.json`). All 373 names are unique. On Hugging Face the files keep their original paths (`assets/...` and `config.json`).

### Download URL

```
https://huggingface.co/WhyInat1/indic-conformer-600m-onnx/resolve/main/<original path>
```

### Verifying a download yourself

```sh
curl -L -O https://huggingface.co/WhyInat1/indic-conformer-600m-onnx/resolve/main/config.json
curl -L -O https://raw.githubusercontent.com/WhyInat1/sunbol-models/main/SHA256SUMS
grep '  config.json$' SHA256SUMS | sha256sum -c -
```

## Credits

IndicConformer is the work of AI4Bharat. This repository only redistributes the released files under their MIT licence, with the licence text and this notice, so that Sunbol users do not each have to fetch them by hand. This repository and Sunbol are independent projects and are not affiliated with or endorsed by AI4Bharat or Hugging Face; their names are used only to say where the model comes from.

If you use the model in research, please cite AI4Bharat's IndicConformer work as described on the upstream model page.

## Reporting a problem

A wrong checksum, a missing file or a licence question: open an issue on this repository. Security reports for Sunbol itself go through the [Sunbol repository](https://github.com/WhyInat1/sunbol).

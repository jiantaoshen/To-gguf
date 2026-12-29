# Convert LLMs to GGUF in Google Colab

GGUF is a file format for storing large language models (LLMs). With [llama.cpp](https://github.com/ggml-org/llama.cpp), you can run a GGUF model on a CPU using system RAM. No GPU is required.

**Quantization** uses fewer bits to store model weights, reducing file size and RAM usage. This can slightly reduce output quality.

In `Q4_K_M`, `Q4` means most weights use 4 bits, `K` refers to llama.cpp's [K-quant family](https://github.com/ggml-org/llama.cpp/pull/1684), and `M` stands for medium. This preset keeps some weights at higher precision to help preserve output quality.

| Qwen3.5-4B | GGUF format | Approx. file size |
|---|---|---:|
| Before quantization | FP16 | 8.65 GB |
| After quantization | Q4_K_M | 2.80 GB |

Quantization reduced the model's file size by about 68%.

Open [To_GGUF.ipynb](./To_GGUF.ipynb) in [Google Colab](https://colab.research.google.com/) and run the cells in order. The notebook converts Qwen3.5-4B to GGUF, quantizes it to `Q4_K_M`, and saves it to Google Drive.

To run just the conversion and quantization steps, paste this into a Colab cell after downloading the model and building llama.cpp in the notebook.

```bash
%%bash
set -e

python llama.cpp/convert_hf_to_gguf.py ./Qwen3.5-4B \
  --outfile Qwen3.5-4B-f16.gguf --outtype f16

./llama.cpp/build/bin/llama-quantize \
  Qwen3.5-4B-f16.gguf Qwen3.5-4B-Q4_K_M.gguf Q4_K_M
```

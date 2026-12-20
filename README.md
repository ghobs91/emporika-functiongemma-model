# Emporika FunctionGemma shopping planner runtime

Compiled WebLLM/MLC runtimes for Emporika's on-device query planner: a
fine-tuned `FunctionGemma-270M-it` model served over GitHub Pages for the
Emporika web app to load in the browser.

- `resolve/main/functiongemma-270m-shopping-q4e8f16_1-MLC/` — current runtime.
  Mixed precision: 4-bit embeddings + 8-bit linears. The 270M model loses too
  much quality with 4-bit linears (`q4f16_1` mis-emits tool calls), while q8
  embedding weights would exceed GitHub Pages' 100 MB per-file limit. All
  weight shards here are under 100 MB.
- `resolve/main/functiongemma-270m-shopping-q4f16_1-MLC/` — legacy all-4-bit
  runtime kept so already-deployed app builds still resolve their model URL.

The `resolve/main` segment matches WebLLM/Hugging Face model URL normalization.

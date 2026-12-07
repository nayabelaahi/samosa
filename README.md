# SAMOSA: Script-Aware Multilingual Open Study Atlas

**Live site:** https://nayabelaahi.github.io/samosa/

A free, interactive portal for learning Natural Language Processing, from tokenization to Transformers, LLMs, RAG and RLHF, built around Pakistani languages. The interface and demos work in English, Urdu and Punjabi (Shahmukhi and Gurmukhi).

## What's inside
- Live preprocessing playground (tokenization, normalization, stop words) in four scripts
- Urdu/Shahmukhi script normalizer (Arabic look-alike letters, diacritics, digits)
- BPE trainer and token visualizer, plus a "token tax" comparison across scripts
- Directory of NLP libraries and models, with notes on Urdu and Punjabi support

## Notes
- One self-contained HTML file with no build step.
- The token visualizer uses a small educational mock tokenizer, so its counts are illustrative. Use `tiktoken` or a Hugging Face tokenizer for real counts.
- The translation demo uses free public endpoints and may be rate-limited.

Built by Nayab Elahi.

# transformer-text-generation-from-scratch
A character-level GPT-style Transformer implemented from scratch in PyTorch for autoregressive text generation using The Wizard of Oz dataset.


## Overview
Before the Transformer architecture, RNNs and Long Short-Term Memory (LSTM) networks relied on processing sequences one token at a time, making training slow and limiting their ability to capture long-range dependencies. Unlike RNNS, with the publication of "Attention Is All You Need" in June 2017, the Transformer architecture achieved training much faster due to full parallelization(eliminating recurrence) and also proved to be applicable not only for translation but also for text generation with prediction.

The initial Transformer architecture has an Encoder and Decoder and was originally proposed for Language translation.  However, I worked on implementing the Decoder part of the model, as we are only making predictions for a new text based on the input corpus. Thus, the problem that we are trying to solve here is that the model attempts to predict the most likely next character (or token). Once it predicts one character, that character is appended to the sequence, and the model predicts the next one. This technique is known as autoregressive text generation, where each prediction becomes part of the context used for the next prediction.
Unlike modern LLMs, which usually operate on words or subword tokens, this implementation uses characters as tokens. The model is trained on the book “The Wizard of Oz” so that it can generate a new text similar to the nature of the book. Unlike many NLP pipelines, no additional preprocessing such as punctuation removal, stemming, or stop-word filtering is performed. Every character, like spaces, punctuation, quotation marks, etc, is treated as meaningful input, which helps to preserve the original writing style of the book.

## Resources
https://drive.google.com/file/d/1B_si0NlPIHcuyscfMbQvIFDiEjvFV8f3/view?usp=sharing

## Dataset
https://drive.google.com/file/d/18a5IoivW2cKhz93_fkh8pnTspQfRpf_C/view?usp=sharing

## Project Structure
Its a Python notebook, so run each cell in sequence.

[← Library](../README.md)

# Optional · Mathematics and model training

Skip this section while learning to use LLMs. Return for a specific question, such as how a model updates its weights or how attention scores are calculated.

## Linear algebra and mathematical foundations

- [ ] [3Blue1Brown · Essence of linear algebra](https://www.3blue1brown.com/topics/linear-algebra)

  **Video** · Focus on vectors, dot products and matrix multiplication before attention.

- [ ] [Goodfellow, Bengio and Courville · Deep Learning](https://www.deeplearningbook.org/)

  **Book** · Free online edition. Use part I for mathematical background and chapter 6 for feedforward networks.

- [ ] [Zhang et al. · Dive into Deep Learning](https://d2l.ai/)

  **Book** · Free interactive textbook. Start with chapter 2 and use the end-of-section exercises for practice.

## Gradients and backpropagation

- [ ] [PyTorch · Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html)

  **Lab** · Follow tensors through automatic differentiation and an optimization loop. A good first coding session.

- [ ] [Karpathy · Building micrograd](https://www.youtube.com/watch?v=VMj-3S1tku0)

  **Video** · Implement backpropagation with scalar operations before relying on automatic differentiation.

## Attention and transformer architecture

- [ ] [3Blue1Brown · Attention step by step](https://www.3blue1brown.com/lessons/attention)

  **Video** · Watch how queries and keys determine which values contribute to a token representation.

- [ ] [Jay Alammar · The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)

  **Guide** · Diagrams of the original encoder–decoder model. Compare its cross-attention with decoder-only GPT.

- [ ] [Jurafsky and Martin · Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/)

  **Book** · Free draft. Read the sections on word representations, transformers and pretraining when a video leaves gaps.

## Implementing tokenizers and models

- [ ] [Karpathy · Build the GPT tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE)

  **Video** · Code along to see how repeated byte pairs become vocabulary entries.

- [ ] [Karpathy · minBPE exercise](https://github.com/karpathy/minbpe/blob/master/exercise.md)

  **Lab** · A first independent exercise. Implement the basic tokenizer before tackling regular expressions and special tokens.

- [ ] [Karpathy · Build GPT from scratch](https://www.youtube.com/watch?v=kCc8FmEb1nY)

  **Video** · Start with a bigram baseline and follow the code through masked attention. A GPU speeds up longer runs.

- [ ] [Sebastian Raschka · LLMs from scratch](https://github.com/rasbt/LLMs-from-scratch)

  **Lab** · Free companion code for a separately sold book. Compare the attention and GPT notebooks with the video.

## Advanced training

- [ ] [Stanford CS336 · Language Modeling from Scratch](https://stanford-cs336.github.io/spring2025/)

  **Course** · Advanced 2025 syllabus covering data, training and systems. Use after implementing a small transformer.

- [ ] [Stanford CS336 · Assignment 1](https://github.com/stanford-cs336/assignment1-basics)

  **Lab** · Use the supplied tests to check tokenizer and transformer components. Full training is compute-intensive. Match the handout to the repository version.

- [ ] [Hugging Face TRL · GRPO Trainer](https://huggingface.co/docs/trl/grpo_trainer)

  **Guide** · Advanced reference for reinforcement learning with reward functions. Training can require substantial GPU resources.

## Research papers

- [ ] [Vaswani et al. · Attention Is All You Need](https://arxiv.org/abs/1706.03762)

  **Paper** · Read Figure 1 and section 3 after the animations. Trace the dimensions in scaled dot-product attention.

- [ ] [Lewis et al. · Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)

  **Paper** · Read the original retriever–generator architecture after trying semantic search.

- [ ] [Hu et al. · LoRA](https://arxiv.org/abs/2106.09685)

  **Paper** · See which weights remain frozen and why low-rank updates reduce trainable parameters.

- [ ] [Dettmers et al. · QLoRA](https://arxiv.org/abs/2305.14314)

  **Paper** · Read after LoRA to distinguish weight quantization from adapter training.


# Sylo — Rig Companion

Hardware assembly vision agent built on NVIDIA Cosmos Reason 2.

## What it does

Analyzes PC build videos frame by frame. For each frame:

- Identifies visible components with confidence levels
- Flags assembly errors and risks
- Recommends the next action

## Background

Built while assembling my own HP laptop. I wanted something that could watch what I was doing and tell me if I was getting it wrong.

## Results

Tested on 5 real build videos. The model correctly identified a Samsung 990 EVO Plus 1TB SSD, SK Hynix 8GB RAM, HP Li-ion battery, and flagged a dusty cooling fan as a warning.

## Running it

Requires a GPU with 16GB+ VRAM. Tested on RunPod A40.

1. Upload your build videos
2. Set your HuggingFace token
3. Run cells in order

Dependencies:
```
transformers==4.51.3
accelerate==0.33.0
torch
huggingface_hub
matplotlib
imageio[pyav]
```

## Model

`nvidia/Cosmos-Reason2-8B` via HuggingFace. Loaded with `Qwen2_5_VLForConditionalGeneration`.

## Submission

NVIDIA Cosmos Cookoff 2026
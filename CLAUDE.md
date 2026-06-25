# CLAUDE.md

## Project Overview

**clasificador-basura** (Spanish: "garbage classifier") is a trained image classification model for waste sorting. It uses a TensorFlow.js model built with [Google Teachable Machine](https://teachablemachine.withgoogle.com/) to classify images into waste categories.

## Repository Contents

```
clasificador-basura/
  tm-my-image-model (1).zip   # Exported Teachable Machine model
```

The ZIP archive contains:
- `model.json` — Neural network topology (MobileNet-based sequential CNN)
- `weights.bin` — Trained model weights (~2.15 MB)
- `metadata.json` — Labels, image size, and model metadata

## Model Details

- **Framework**: TensorFlow.js 1.3.1 (`@teachablemachine/image` v0.8.4-alpha2)
- **Architecture**: MobileNet-based CNN (Conv2D, DepthwiseConv2D, BatchNormalization, ReLU6)
- **Input**: 224x224x3 RGB images
- **Classes**: `plumon`, `lata` (can)
- **Created**: August 18, 2024 via Teachable Machine v2.4.7

## Usage

To use this model in a web application with Teachable Machine's image library:

```js
import * as tmImage from '@teachablemachine/image';

const modelURL = '<path>/model.json';
const metadataURL = '<path>/metadata.json';
const model = await tmImage.load(modelURL, metadataURL);
const prediction = await model.predict(imageElement);
```

## Development Notes

- This repository stores a pre-trained model artifact; there is no source code, build system, or test suite.
- No CI/CD, linting, or formatting configuration exists.
- No `.gitignore` is configured — be careful not to commit sensitive files or large binaries.
- The model was trained via a no-code UI (Teachable Machine), so retraining requires using that platform and re-exporting.

## Conventions for AI Assistants

- The repository language context is bilingual (Spanish project name and labels, English tooling).
- When adding application code, use TensorFlow.js for compatibility with the existing model format.
- If expanding this into a full application, consider adding: `package.json`, `.gitignore`, a `src/` directory, and a `models/` directory for extracted model files.
- Filenames with spaces (like the current ZIP) should be quoted in shell commands.

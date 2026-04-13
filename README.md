# Multi-modal QA System

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-Generative-AI-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Advanced-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Answer questions about images, charts, PDFs, and tables using GPT-4 Vision.

## Tech Stack
openai,langchain,gradio,pillow

## Project Structure
```
multimodal-qa-system/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/multimodal-qa-system.git
cd multimodal-qa-system
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT

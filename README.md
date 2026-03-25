# Jupyter Notebook to PowerPoint Converter

Convert Jupyter notebooks (.ipynb) into professional PowerPoint presentations with AI enhancement.

## Features

- Convert Jupyter notebooks to PowerPoint (.pptx)
- AI-powered content analysis using Ollama
- Professional blue theme styling
- Code syntax highlighting
- Markdown rendering
- Auto-generated summary slide

## Installation

```bash
# Install dependencies
uv pip install -e .
```

## Requirements

- Python 3.11+
- nbformat
- python-pptx
- requests
- Ollama (for AI enhancement)

## Usage

### Basic Conversion

```bash
python main.py notebook.ipynb
```

### With Custom Output

```bash
python main.py notebook.ipynb -o presentation.pptx
```

### Without AI Enhancement

```bash
python main.py notebook.ipynb --no-ai
```

### Custom Ollama Model

```bash
python main.py notebook.ipynb -m llama2
```

## Options

| Option | Description |
|--------|-------------|
| `input` | Path to the input .ipynb file (required) |
| `-o, --output` | Path for the output .pptx file |
| `--no-ai` | Disable AI enhancement |
| `-m, --model` | Ollama model to use (default: qwen3.5:cloud) |
| `-v, --verbose` | Enable verbose output |

## Setup Ollama

To use AI features, install and run Ollama:

```bash
# Install Ollama
curl https://ollama.com/install.sh

# Pull a model
ollama pull qwen3.5:cloud
```

## Example

```bash
python main.py notbook-01.ipynb -o my_presentation.pptx
```

This will create `my_presentation.pptx` with all notebook cells converted to slides.
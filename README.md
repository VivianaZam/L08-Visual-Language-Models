# Visual Language Models (VLMs)

**ITAI 1378 – Computer Vision**  
**Lab 08 | Viviana Zamora**

## Project Overview

This project explores Vision Transformers and Visual Language Models using SmolVLM-500M-Instruct to analyze images, answer visual questions, and perform practical workplace tasks.

## Problem Statement

Visual Language Models can interpret images and generate natural language responses. However, their accuracy and reliability must be evaluated before they can be trusted in professional environments.

## Technical Approach

- Visualized image patches using 48-pixel and 96-pixel grids.
- Implemented visual question answering.
- Tested image classification, object counting, and description.
- Generated accessibility alt text using different prompts.
- Evaluated chart and receipt interpretation.
- Tested AI hallucinations.
- Conducted a construction site safety monitoring reliability audit.

## Results

- Chart interpretation: 2 out of 3 questions answered correctly.
- Receipt interpretation: 2 out of 2 questions answered correctly.
- Professional prompts generated more concise and specific image descriptions.
- Smaller image patches preserved more visual detail.
- Reliability testing demonstrated the importance of human verification.

## Key Findings

Visual Language Models are flexible because they can perform multiple tasks by changing the prompt. However, they can produce inaccurate or misleading responses. Human oversight remains important, especially in workplace safety and financial applications.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers 4.49.0
- SmolVLM-500M-Instruct
- Pillow (PIL)
- Matplotlib
- Google Colab
- Jupyter Notebook

## Data and Images

This project uses a Hugging Face sample cat image, a castle image, construction worker images, and a programmatically generated sales chart and receipt.

[Sample Cat Image](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/diffusers/cat.png)

[SmolVLM Model](https://huggingface.co/HuggingFaceTB/SmolVLM-500M-Instruct)

## How to Run

1. Download the Jupyter notebook from this repository.
2. Open the notebook in Google Colab.
3. Select a T4 GPU runtime or use the CPU fallback.
4. Upload the required supporting images:
   - disney castle.png
   - workers_safe.jpg
   - workers_unsafe.jpg
5. Run the notebook cells in order.

## Project Status

Completed academic lab with saved notebook outputs. Supporting image files are needed to reproduce all experiments.

## Acknowledgments

Original lab materials provided by Patricia McManus, with Claude (Anthropic) credited as a collaborator in the original notebook.

## Author

Viviana Zamora  
Applied Artificial Intelligence Student  
Houston Community College

[Main AI Portfolio](https://github.com/VivianaZam/Viviana-Zamora-AI-Portfolio)

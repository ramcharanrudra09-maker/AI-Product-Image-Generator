# AI Product Image Generator(stable diffusion)

An AI-powered application that generates product images from text descriptions using Large Language Models and Stable Diffusion.

## Project Overview

This project transforms simple product descriptions into detailed AI-generated product images. It uses Qwen2.5-0.5B-Instruct for prompt engineering and Stable Diffusion v1.5 for image generation, with a Gradio interface for user interaction.

## Tech Stack

- **Python**
- **Qwen2.5-0.5B-Instruct** – Prompt engineering
- **Stable Diffusion v1.5** – Image generation
- **Hugging Face Transformers**
- **Diffusers**
- **PyTorch**
- **Gradio** – User interface
- **Sentence Transformers & CLIP** – Evaluation

## Workflow

1. Input a product description.
2. Qwen generates an enhanced image-generation prompt.
3. Stable Diffusion generates the product image.
4. Gradio provides an interactive interface.
5. Generated images are evaluated using semantic similarity and CLIP-based scoring.

## Results

| Evaluation Metric | Score |
|---|---:|
| Prompt Quality | 70.30% |
| Image Quality | 76.79% |
| Gradio UI Detection | 100% |
| **Overall Score** | **78.8/100** |

*Results reported by the Kaggle notebook evaluation.*

## Project Files

- `notebookc740bcae3e (2).ipynb` – Project implementation
- `product_images.zip` – 15 generated product images
- `submission.csv` – Generated prompts and submission data
- `final_scores (1).csv` – Evaluation results

## Execution

The project was developed and executed using Kaggle GPU (NVIDIA Tesla T4).

To run locally, install the required Python libraries and configure a compatible GPU environment. Model downloads and GPU memory requirements apply.

## Future Improvements

- Improve prompt accuracy and product-description preservation.
- Add functional image upload and editing workflows.
- Deploy the application for public access.
- Improve image quality and generation speed.

## Author
https://ramcharanrudra09-maker.github.io/AI-Product-Image-Generator/

**Ram Charan**

B.Tech Student | AI & Full Stack Development

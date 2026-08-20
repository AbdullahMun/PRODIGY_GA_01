# PRODIGY_GA_01

# Task 01 - Text Generation with GPT-2

## Overview

This project was completed as part of the **Generative AI Internship**. The objective of this task was to understand how GPT-2 works and fine-tune it on a custom text dataset to generate coherent and contextually relevant text.

The implementation was completed using **Google Colab**, **Hugging Face Transformers**, **PyTorch**, and a **custom dataset**. The project covers the complete workflow from dataset preparation to text generation.

---

## Objective

The main objectives of this project were:

- Understand the fundamentals of Generative AI.
- Learn the working principle of GPT-2.
- Load and preprocess a custom dataset.
- Tokenize text using the GPT-2 tokenizer.
- Fine-tune GPT-2 on a custom dataset.
- Generate text using the fine-tuned model.
- Understand the complete workflow of text generation using transformer models.

---

## Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- Hugging Face Datasets
- PyTorch
- GPT-2

---

## Project Workflow

The following steps were performed during this project:

1. Installed the required Python libraries.
2. Imported the required modules.
3. Loaded the pre-trained GPT-2 model.
4. Tested GPT-2 using a sample prompt.
5. Loaded the custom dataset.
6. Cleaned and prepared the training dataset.
7. Loaded the GPT-2 tokenizer.
8. Tokenized the dataset.
9. Loaded the GPT-2 language model.
10. Created the data collator.
11. Configured the training parameters.
12. Initialized the Hugging Face Trainer.
13. Fine-tuned GPT-2 on the custom dataset.
14. Observed the training progress and training loss.
15. Saved the fine-tuned model.
16. Loaded the saved model.
17. Generated text using custom prompts.
18. Evaluated the generated output.



## Dataset

A custom text dataset was used for fine-tuning GPT-2.

The dataset contained text samples for training the language model and was uploaded to Google Colab as:

```
custom_dataset.zip
```

After extracting the dataset, the following files were used:

- `train.txt`
- `test.txt`

The training file was used for fine-tuning the model, while the test file was used for verification.

---

## Training Summary

The GPT-2 model was successfully fine-tuned on the custom dataset.

Training Details:

- Model: GPT-2
- Epochs: 1
- Training completed successfully
- Model saved after fine-tuning

The model learned language patterns from the dataset and was able to generate coherent text for different prompts.

---

## Sample Prompts

Example prompts used after fine-tuning:

- Artificial Intelligence
- The history of

Generated outputs are available inside the **outputs** folder.

---

## Files Included

| File | Description |
|------|-------------|
| Prodigy_GA_Task01.ipynb | Complete Google Colab notebook |
| Task01_Report.docx | Detailed theory report with code explanations |
| dataset | Dataset used for training |
| outputs/output1.txt | Generated text using Prompt 1 |
| outputs/output2.txt | Generated text using Prompt 2 |
| outputs/training_output.png | Training summary |
| requirements.txt | Required Python libraries |

---

## Requirements

Install the required libraries using:

```bash
pip install transformers datasets accelerate torch
```

---

## Results

The project successfully demonstrated the complete GPT-2 fine-tuning workflow.

The model was able to:

- Load a custom dataset.
- Learn language patterns.
- Generate meaningful text.
- Produce contextually relevant responses.

---

## What I Learned

During this project, I learned:

- Basics of Generative AI
- GPT-2 Architecture
- Transformer-based language models
- Dataset preprocessing
- Tokenization
- Fine-tuning
- Text generation
- Hugging Face Transformers
- Google Colab workflow

---

## References

1. Hugging Face Transformers Documentation  
https://huggingface.co/docs/transformers

2. Hugging Face GPT-2 Documentation  
https://huggingface.co/docs/transformers/model_doc/gpt2

3. Hugging Face Datasets Documentation  
https://huggingface.co/docs/datasets

4. Hugging Face Trainer Documentation  
https://huggingface.co/docs/transformers/main_classes/trainer

5. Hugging Face TrainingArguments Documentation  
https://huggingface.co/docs/transformers/main_classes/trainer#trainingarguments

6. Hugging Face Data Collator Documentation  
https://huggingface.co/docs/transformers/main_classes/data_collator

7. Hugging Face Pipelines Documentation  
https://huggingface.co/docs/transformers/main_classes/pipelines

8. Hugging Face Model Saving Documentation  
https://huggingface.co/docs/transformers/main_classes/model

9. OpenAI. *Language Models are Unsupervised Multitask Learners (GPT-2).*  
https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf

10. PyTorch Documentation  
https://pytorch.org/docs/stable/


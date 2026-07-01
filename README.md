# Structured Output Fine-Tuning: Llama 3.2 for JSON Extraction

## Overview

This project fine-tunes **Llama 3.2 (3B-Instruct)** using **LlamaFactory** and **LoRA** to extract structured JSON from unstructured business documents such as invoices and purchase orders.

The objective is to improve the model's ability to generate **valid, consistent, and machine-readable JSON** with all required fields.

---

## Objectives

* Fine-tune Llama 3.2 using LoRA.
* Extract structured information from invoices and purchase orders.
* Improve JSON parse success rate.
* Compare the performance of the base model and the fine-tuned model.
* Analyze failure cases and evaluate prompt engineering.

---

## Project Workflow

### 1. Schema Design

* Create JSON schemas for invoices and purchase orders.
* Ensure consistent field names, data types, and formatting.

### 2. Data Curation

* Collect 80 high-quality training examples.
* Convert each document into:

  * Instruction
  * Input (document text)
  * Output (structured JSON)
* Store all examples in JSONL format.

### 3. Baseline Evaluation

* Test the base Llama model on 20 unseen documents.
* Evaluate:

  * Valid JSON generation
  * Required key coverage
  * Key accuracy
  * Value accuracy

### 4. Fine-Tuning

* Fine-tune the model using LlamaFactory with LoRA.
* Configure suitable hyperparameters such as LoRA rank, learning rate, epochs, and batch size.
* Monitor the training loss and save configuration screenshots.

### 5. Post-Tuning Evaluation

* Evaluate the fine-tuned model using the same 20 test documents.
* Compare results with the baseline model.
* Measure improvements in JSON parse success rate and extraction quality.

### 6. Failure Analysis

* Study five incorrect predictions.
* Identify the reason for each failure.
* Suggest improvements to the training dataset.

### 7. Prompt Engineering

* Test multiple prompt variations on difficult documents.
* Compare prompt engineering with fine-tuning.
* Analyze which approach produces more reliable outputs.

---

## Project Structure

```text
.
├── schema/
├── data/
├── eval/
├── prompts/
├── screenshots/
├── training_config.md
└── report.md
```

---

## Technologies Used

* Llama 3.2 (3B-Instruct)
* LlamaFactory
* LoRA (Low-Rank Adaptation)
* Python
* JSON / JSONL

---

## Evaluation Metrics

* Parse Success Rate
* Key Accuracy
* Value Accuracy
* Required Key Coverage

**Target:** Achieve **95% or higher** valid JSON outputs for reliable production use.

---

# Conclusion

This project demonstrates how parameter-efficient fine-tuning using **LoRA** can significantly improve the consistency and reliability of structured JSON extraction from business documents. By comparing the base model with the fine-tuned model, evaluating failure cases, and experimenting with prompt engineering, the project highlights the importance of both high-quality training data and careful model optimization. The resulting model is designed to produce accurate, consistent, and machine-parseable JSON suitable for real-world document processing applications.

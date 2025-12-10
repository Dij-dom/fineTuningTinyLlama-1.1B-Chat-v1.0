# SLM Fine-Tuning: Customer Support Ticket Classification

This project demonstrates how to fine-tune a **Small Language Model (SLM)** using **LoRA (PEFT)** to reliably convert free-text customer support messages into **strict, machine-readable JSON classifications**.

The goal is not to improve general reasoning, but to enforce:
- deterministic output format
- restricted label vocabulary
- consistent behavior suitable for production systems

---

## Problem Statement

Customer support systems receive unstructured text, but downstream tools (CRM, analytics, routing) require **structured data**.

Prompt-only LLM solutions often fail due to:
- inconsistent labels  
- broken JSON  
- hallucinated fields  
- extra explanatory text  

**Objective:**  
Fine-tune an instruction-tuned SLM so that it converts customer messages into a strict JSON schema with:
- a fixed set of categories
- an urgency level

---

## Input → Output Specification

### Input
Free-text customer message.

Example:

"I was charged twice for my subscription this month."


### Output (JSON only)
```json
{
  "category": "billing_issue",
  "urgency": "high"
}

## Allowed Labels

### Categories
- `billing_issue`
- `login_problem`
- `feature_request`
- `bug_report`
- `account_cancellation`

### Urgency
- `low`
- `medium`
- `high`

> **Constraint:**  
> The model must **not** generate labels outside this set.

---

## Methodology

The project follows a **scoped, industry-relevant fine-tuning approach** focused on enforcing structured output and label discipline.

### Base Model
- **TinyLlama-1.1B-Chat**
  - Small
  - Fast
  - Instruction-tuned

### Training Style
- Supervised fine-tuning using **LoRA (PEFT) adapters**
- Base model weights remain **frozen**

### Dataset
- ~20–30 high-quality synthetic examples
- Chat-style format:
  - `system`
  - `user`
  - `assistant`
- Focus on **output discipline**, not reasoning

### What the Model Learns
- Strict JSON schema enforcement
- Label consistency
- Reduced hallucination and verbosity

### What the Model Does *Not* Learn
- Business logic
- Complex reasoning
- Domain knowledge beyond predefined labels


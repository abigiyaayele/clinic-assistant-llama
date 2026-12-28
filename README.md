# Clinic front desk assistant

A small Llama model fine-tuned with LoRA to answer front desk questions for a clinic, in English and Amharic.

It covers opening hours, booking, services, payment and what to bring. It is trained to refuse medical advice and to send emergencies to a hospital.

**The clinic is made up.** Its facts, questions and phone number were written for this project, and no patient data is used. This is a learning project, not a tool for a real clinic.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abigiyaayele/clinic-assistant-llama/blob/main/notebooks/finetune_clinic_llama.ipynb)

## How it works

1. The clinic's facts are given to the model with every question, so it can look answers up.
2. LoRA trains small extra layers on example questions and answers. The original weights stay frozen.
3. The model answers a separate set of test questions before and after training, so the two can be compared.

| Language | Starting model | Training questions | Test questions |
|---|---|---|---|
| English | [Llama 3.2 1B Instruct](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) | 160 | 40 |
| Amharic | [Llama 3.2 1B Amharic Instruct](https://huggingface.co/rasyosef/Llama-3.2-1B-Amharic-Instruct) | 354 (first version: 90) | 30 |

Amharic also has 40 validation questions, used to choose the best epoch.

The test questions ask about the same topics as the training questions, in different words. They measure how well the model handles new wording, not new topics.

## Results

First run. The Amharic model has not been retrained on the updated data yet.

| Language | Training data | Test loss | Key facts | Strict score |
|---|---|---|---|---|
| English | `train_en.jsonl` | 1.206 → 0.103 | 19 → 34 of 40 | |
| Amharic | `train_am.jsonl` | 2.177 → 0.456 | 4 → 10 of 30 | 3 → 6 of 30 |

The strict score leaves out answers that contain the key fact but wrongly say yes, such as "Yes, we are closed on Sunday".

## Run it

1. Request access to [Llama 3.2 1B Instruct](https://huggingface.co/meta-llama/Llama-3.2-1B-Instruct) and create a Hugging Face read token.
2. Open the notebook in Colab with the button above and choose a T4 GPU.
3. Run all cells for English. Then set `LANGUAGE = "am"`, restart the session and run it again for Amharic.

## Files

- `notebooks/finetune_clinic_llama.ipynb`: training and evaluation
- `data/facts_*.txt`: the made-up clinic's facts and the assistant's rules
- `data/train_*.jsonl` and `data/test_*.jsonl`: questions and answers
- `data/train_am_v2.jsonl`: the updated Amharic training data, which the notebook uses
- `data/changes_am.md`: every difference between the two Amharic training files
- `data/val_am.jsonl`: Amharic validation questions

## Limits

- A model this small can still give wrong answers, even with the facts in front of it.
- The key fact score only checks that an important detail appears in the answer, so the answers also need to be read.

## Author

[abigiyaayele](https://github.com/abigiyaayele)

Built with Llama. Llama 3.2 is licensed under the Llama 3.2 Community License.

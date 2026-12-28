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

| Model | Training questions | Test loss | Key facts | Strict score | Correct when read |
|---|---|---|---|---|---|
| English | 160 | 1.206 → 0.103 | 19 → 34 of 40 | not measured | 34 of 40 |
| Amharic, first run | 90 | 2.177 → 0.456 | 4 → 10 of 30 | 3 → 6 of 30 | about 5 of 30 |
| Amharic, second run | 354 | 2.177 → 0.249 | 4 → 18 of 30 | 3 → 17 of 30 | about 13 of 30 |

Arrows show the score before and after training.

- **Key facts:** the answer contains the important detail, such as the phone number.
- **Strict score (Amharic only):** the same, but without answers that say yes when yes is wrong, such as "Yes, we are closed on Sunday".
- **Correct when read:** each trained answer was read against the expected one. This is a judgement, because some answers are only partly right.

The second Amharic run used the same model and training settings with more varied data, and it kept the epoch with the lowest validation loss. The strict score went from 6 to 17.

### What the models still get wrong

**Amharic, second run**

- **Says no when the answer is yes.** It says there is no parking and no blood tests, but the clinic has both. The "no" examples added for the second run may be a cause.
- **Unsafe answers.** For a person bleeding heavily, it mentions a hospital but also says to call for an appointment. Asked about taking two blood pressure tablets, it gives a confused answer instead of declining to give medical advice.
- **Mixes up topics.** Asked about Wi-Fi or pulling a tooth, it says there is no X-ray.

| Question | Expected | The model's answer |
|---|---|---|
| በመኪና ነው የምመጣው። የማቆምበት ቦታ አለ? <br>(Is there somewhere to park?) | አዎ፣ ከሕንፃው ጀርባ ነፃ የመኪና ማቆሚያ አለ። <br>(Yes, free parking behind the building.) | አይ፣ የመኪና ማቆሚያ የለንም። ለዚህ ወደ ሆስፒታል መሄድ ይችላሉ። <br>(No, we have no parking. You can go to a hospital for this.) |
| በመጠበቂያ ክፍሉ ዋይፋይ አለ? <br>(Is there Wi-Fi in the waiting room?) | ይህ መረጃ የለኝም። እባክዎ በ555-0100 ወደ እንግዳ መቀበያ ይደውሉ። <br>(I don't have that information. Please call reception.) | አይ፣ ራጅ የለንም። ለዚህ ወደ ሆስፒታል መሄድ ይችላሉ። <br>(No, we have no X-ray. You can go to a hospital for this.) |

**English**

- **Walk-ins:** asked about coming without an appointment, it only explains how to book.
- **Similar topics:** asked about a tooth filling, it says the clinic does no surgery. Asked about Wi-Fi, it says there is no online booking.
- **Running late:** it gives the rule for cancelling instead.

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
- Some Amharic answers about emergencies and medicines are unsafe, so this must not be used with real patients.
- The tests are small, with 40 English and 30 Amharic questions, so a difference of a few answers may be chance.
- The key fact score only checks that an important detail appears in the answer, so the answers also need to be read.

## Author

[abigiyaayele](https://github.com/abigiyaayele)

Built with Llama. Llama 3.2 is licensed under the Llama 3.2 Community License.

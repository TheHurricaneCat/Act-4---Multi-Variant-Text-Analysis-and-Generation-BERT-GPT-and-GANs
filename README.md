# Act 4: Multi-Variant Text Analysis and Generation

## Main Notebook

- `Fellores_Gillego_Serrano_Act_4_Multi_Variant_Text_Analysis_and_Generation_BERT_GPT_and_GANs-2.ipynb`

Use this as the final documented notebook.  
The older notebook copy should not be used because it contains an outdated overview section.

## Dataset Source

- Dataset: `MonumentalSystems/text-corpus-v1`
- Source link: https://huggingface.co/datasets/MonumentalSystems/text-corpus-v1

## Dataset Splits

Located in:

- `Fellores_Gillego_Serrano_Act_4/data/train_split.csv`
- `Fellores_Gillego_Serrano_Act_4/data/validation_split.csv`
- `Fellores_Gillego_Serrano_Act_4/data/test_split.csv`

Dataset summary:

- `Fellores_Gillego_Serrano_Act_4/outputs/dataset_summary.json`

## BERT Variant Outputs

BERT was used for text classification with `bert-base-uncased`.

Required files:

- Test metrics: `Fellores_Gillego_Serrano_Act_4/outputs/bert_test_metrics.json`
- Classification report: `Fellores_Gillego_Serrano_Act_4/outputs/bert_classification_report.csv`
- Test inferences: `Fellores_Gillego_Serrano_Act_4/outputs/bert_test_inferences.csv`
- Training history: `Fellores_Gillego_Serrano_Act_4/outputs/bert_training_history.json`
- Final model checkpoint: `Fellores_Gillego_Serrano_Act_4/checkpoints/bert_final/`

## GPT Variant Outputs

GPT was used for causal language modeling and controlled text generation with `distilgpt2`.

Required files:

- Generation metrics: `Fellores_Gillego_Serrano_Act_4/outputs/gpt_generation_metrics.json`
- Test generations: `Fellores_Gillego_Serrano_Act_4/outputs/gpt_test_generations.csv`
- Training history: `Fellores_Gillego_Serrano_Act_4/outputs/gpt_training_history.json`
- Final model checkpoint: `Fellores_Gillego_Serrano_Act_4/checkpoints/gpt_final/`

## Text-GAN Variant Outputs

Text-GAN was used for synthetic adversarial text generation.

Required files:

- GAN metrics: `Fellores_Gillego_Serrano_Act_4/outputs/gan_metrics.json`
- Generated samples: `Fellores_Gillego_Serrano_Act_4/outputs/gan_generated_samples.csv`
- Training history: `Fellores_Gillego_Serrano_Act_4/outputs/gan_training_history.csv`
- Generator checkpoint: `Fellores_Gillego_Serrano_Act_4/checkpoints/gan_generator.pt`
- Discriminator checkpoint: `Fellores_Gillego_Serrano_Act_4/checkpoints/gan_discriminator.pt`

## Performance Evaluation Matrix

The final comparison matrix required in the instructions is located at:

- `Fellores_Gillego_Serrano_Act_4/outputs/performance_evaluation_matrix.csv`

It contains the comparison of:

- BERT classification metrics
- GPT generative metrics
- Text-GAN discriminator and generative metrics
- Training time per epoch
- Key observations and constraints

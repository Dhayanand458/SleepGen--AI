# SleepGen AI

**Synthetic Sleep-EEG Feature Generation using a VAE and a Conditional GAN, with Prompt-Driven Control and an Autonomous Validation Agent**

CS4204 – Generative Models and Prompt Engineering | RV University | B.Sc. (Hons.), Semester VII | December 2026

## Project Overview

SleepGen AI is a generative and agentic AI system designed to investigate the scarcity and class imbalance of labelled sleep electroencephalography (EEG) data.

The system generates stage-specific synthetic EEG feature profiles using a Variational Autoencoder (VAE) and a Conditional Generative Adversarial Network (cGAN). It integrates natural-language prompt control, autonomous synthetic-data validation, classification experiments and an interactive Streamlit dashboard.

## Key Features

- Sleep-EEG preprocessing and feature extraction.
- VAE and Conditional GAN-based synthetic data generation.
- Natural-language prompt-driven generation.
- FLAN-T5 zero-shot and few-shot prompting.
- Real-versus-synthetic data comparison.
- Random Forest-based sleep-stage classification.
- Autonomous synthetic-data validation agent.
- Rule-based Preventive Sleep Agent.
- Interactive Streamlit dashboard and CSV downloads.

## Dataset

| Property | Details |
|---|---|
| Dataset | Sleep-EDF Database Expanded |
| Source | PhysioNet |
| Subjects | 5 |
| Total epochs | 5,156 |
| EEG channel | Fpz-Cz |
| Sampling frequency | 100 Hz |
| Epoch duration | 30 seconds |
| Sleep stages | Wake, N1, N2, N3, REM |
| Extracted features | 8 |

The eight extracted features consist of five relative spectral band powers — delta, theta, alpha, sigma and beta — and three time-domain features: mean, standard deviation and RMS.

Subject-wise data splitting and training-only feature scaling are used to prevent data leakage.

## System Workflow

Sleep-EDF Dataset → EEG Preprocessing → Feature Extraction → Data Splitting and Scaling → VAE and cGAN Training → Prompt-Driven Generation → Evaluation → Autonomous Validation → Streamlit Dashboard

## Generative Model Architecture

| Parameter | VAE | Conditional GAN |
|---|---|---|
| Output features | 8 | 8 |
| Latent/noise dimension | 4 | 16 |
| Training epochs | 100 | 300 |
| Batch size | 128 | 128 |
| Optimizer | Adam | Adam |
| Loss function | MSE + KL Divergence | BCE with logits |

## Prompt Engineering

Users can generate synthetic EEG feature profiles using natural-language prompts.

**Example prompts:**

- Generate 10 synthetic EEG feature profiles for N3 sleep using Conditional GAN.
- Create 20 REM samples using VAE.

The system extracts the requested sleep stage, number of samples and generative model using a validated rule-based parser.

FLAN-T5 zero-shot and few-shot prompting techniques were also explored, although their accuracy was not quantitatively evaluated.

## Agentic AI

### Autonomous SleepGen Agent

The agent follows a structured decision-making cycle:

Observe → Plan → Generate → Validate → Evaluate → Decide → Remember

It identifies minority-class deficits, generates candidate synthetic samples, checks physical validity, measures distribution similarity and evaluates classifier performance.

Synthetic batches that fail the acceptance criteria are rejected using a safe fallback mechanism.

### Preventive Sleep Agent

A deterministic, rule-based agent that provides educational sleep-related guidance based on self-reported sleep duration and symptoms.

This agent is intended for educational support, not medical diagnosis or disease prediction.

## Streamlit Dashboard

The dashboard consists of three main modules:

- **Generator:** Prompt-driven generation, manual controls, visualizations and CSV downloads.
- **Autonomous Agent:** Dataset analysis, validation metrics, decision history and approved samples.
- **Preventive Sleep:** Rule-based sleep-habit assessment and educational recommendations.

## Experimental Results

### Experiment 1: Synthetic Data Augmentation

| Training Data | Accuracy | Macro-F1 |
|---|---:|---:|
| Real data only | 0.718 | 0.618 |
| Real + VAE | 0.709 | 0.624 |
| Real + cGAN | 0.674 | 0.585 |

### Synthetic Data Fidelity

| Model | Mean Wasserstein Distance |
|---|---:|
| VAE | 0.951 |
| Conditional GAN | 0.738 |

The cGAN demonstrated better distribution similarity but frequently generated physically invalid features.

### Experiment 2: Autonomous Agent

| Evaluation | Baseline F1 | Agentic F1 |
|---|---:|---:|
| Validation subject | 0.5842 | 0.6326 |
| Unseen test subject | 0.5977 | 0.5705 |

The autonomous agent accepted 498 synthetic samples, consisting of 274 N1 samples generated using the VAE and 224 REM samples generated using the cGAN.

Although validation performance improved, synthetic augmentation did not reliably improve classification on the unseen test subject.

## Technologies Used

- Python
- PyTorch
- MNE-Python
- NumPy and pandas
- SciPy
- scikit-learn
- Hugging Face Transformers (FLAN-T5)
- Matplotlib
- Streamlit
- Google Colab

## How to Run the Project

1. Download the Jupyter Notebook (.ipynb) from this repository.
2. Upload the notebook to Google Colab.
3. Run the dependency installation and dataset acquisition cells.
4. Execute the preprocessing, feature extraction and model training sections.
5. Execute the prompt engineering, evaluation and Agentic AI sections.
6. Run the final Streamlit application cells to access the dashboard.

Internet access is required for dataset and language-model downloads. Google Drive authorization is needed only if using the optional Drive export cell.

## Future Enhancements

- Train on a larger Sleep-EDF cohort.
- Implement a Conditional VAE and physically constrained cGAN.
- Explore raw EEG waveform and spectrogram generation.
- Improve multi-subject validation.
- Quantitatively evaluate prompt engineering performance.
- Conduct experiments across multiple random seeds.

## Conclusion

SleepGen AI demonstrates an integrated pipeline combining Generative AI, Prompt Engineering, Agentic AI and interactive data visualization for synthetic sleep-EEG feature generation.

The experimental findings highlight both the potential and limitations of synthetic data augmentation, emphasizing the importance of physical validity, autonomous validation and subject-wise generalization.

## Team Members

- Prathana S Patel
- Suman Patel
- Dhayanand M B

**University:** RV University

**School:** School of Computer Science and Engineering

**Course:** CS4204 – Generative Models and Prompt Engineering

**Academic Year:** 2026–27

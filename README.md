# Human Emotion Recognition From Text And Voice Data

Explores emotion recognition from text and voice data.

**Status:** Research code | **Stack:** Python

[What It Does](#what-it-does) · [Project Structure](#project-structure) · [How To Run](#how-to-run) · [Notes And Limits](#notes-and-limits)

## What It Does

The original project description outlines a system that reads emotion from two inputs, written text and recorded voice. The design below follows that description and the folder names in the repository.

* **Text input**: BERT embeddings carry the wording and context of a sentence into the model
* **Voice input**: Mel Frequency Cepstral Coefficients summarize the audio signal for convolutional and recurrent layers
* **Fusion model**: An LSTM and MLP combination joins the text and audio features before classification
* **Evaluation**: Precision, F1 score, and accuracy measure the predictions against held out labels

Possible uses named in the original description include human computer interaction, customer service, and mental health support tools.

## Project Structure

* **`text_processing/`**: Code for processing text data with BERT
* **`voice_processing/`**: Code for voice data processing and feature extraction
* **`model/`**: LSTM and MLP model code for emotion recognition
* **`main.py`**: Main script to run the project
* **`requirements.txt`**: Python packages the project depends on
* **`README.md`**: This file

## How To Run

Install the dependencies, then run the main script.

```bash
pip install -r requirements.txt
python main.py
```

## Notes And Limits

* **Unverified run**: The setup steps above come from the original README and were not run again for this revision
* **Accuracy claim removed**: The original README quoted an accuracy figure with no recorded run in the repository to support it, so the figure is cut here
* **Acknowledgements**: Thanks to the creators of BERT and the Hugging Face Transformers library, as noted in the original README

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.

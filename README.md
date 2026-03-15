# The Empathy Engine: Giving AI a Human Voice

## Overview

The Empathy Engine is an AI-powered system designed to improve traditional Text-to-Speech (TTS) systems by introducing emotional awareness. Instead of producing 
monotonous robotic speech, the system analyzes the emotional tone of input text and dynamically adjusts voice parameters to generate more expressive and human-like 
speech output.
The system detects the sentiment of a sentence and maps it to specific speech characteristics such as speech rate and volume before generating an audio output.

This project demonstrates how Natural Language Processing (NLP) and Text-to-Speech technologies can be combined to create emotionally responsive AI communication.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------

## Features

* Accepts user text input
* Detects emotion using a transformer-based NLP model
* Classifies text into three emotional categories:

  * Positive (Happy)
  * Negative (Frustrated)
  * Neutral
* Dynamically modifies voice parameters:

  * Speech Rate
  * Volume
* Generates a playable `.wav` audio file
* Supports audio playback within Jupyter Notebook

------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Technologies Used

* Python
* Transformers
* PyTorch
* pyttsx3 (Text-to-Speech Engine)
* Jupyter Notebook

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Project Structure

Empathy-Engine
│
├── empathy_engine.ipynb
├── README.md
└── output.wav

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Installation

### 1. Open Jupyter Notebook

### 2. Create a new folder and create a new kernal
Empathy-Engine.ipynb

### 3. Install required dependencies

!pip install transformers torch pyttsx3
!pip install PyTorch

## 3. Run all the cells.

##4. Enter a sentence when prompted.
Example:
Enter your sentence:
Hey! the weather is quite good.

## 4. The program will:

* Detect the emotion of the input text
* Modify voice parameters
* Generate an audio file called `output.wav`
* You will find the audio in the folder in the ".wav" form.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Emotion to Voice Mapping Logic

The detected emotion controls how the text is spoken by modifying vocal parameters.

Happy / Positive

* Faster speech rate
* Higher volume
* Represents enthusiasm and excitement

Frustrated / Negative

* Slower speech rate
* Slightly reduced volume
* Represents calm and controlled speech

Neutral

* Standard speech rate
* Normal volume
* Represents a balanced conversational tone

----------------------------------------------------------------------------------------------------------------------------------------------------------------

## System Architecture

User Input Text
↓
Emotion Detection (Transformer Model)
↓
Emotion Classification
(Happy / Frustrated / Neutral)
↓
Voice Parameter Mapping
(rate, volume)
↓
Text-to-Speech Engine (pyttsx3)
↓
Generated Audio Output (.wav)

------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Example

Input Text - Hey! the weather is quite good.

Detected Emotion - Happy

Output - output.wav

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

## Author

Paras Parimal
National Institute of Technology (NIT) Jamshedpur

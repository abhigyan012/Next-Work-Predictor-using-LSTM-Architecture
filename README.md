Next Word Predictor

A small natural language processing project that predicts the next word in a sentence using a trained **Long Short-Term Memory (LSTM)** model. A **Streamlit** interface lets you enter text and view the model's prediction in your browser.

## Features

- Predicts one next word from the text you enter.
- Uses a saved TensorFlow/Keras model and its tokenizer.
- Provides a simple Streamlit interface with empty-input validation.
- Caches the model and preprocessing resources across interface updates.
- Includes a Windows launcher for the project's virtual environment.

## How It Works

1. The saved tokenizer converts your input into a sequence of word IDs.
2. The sequence is padded at the beginning to `max_len - 1` tokens. Longer inputs are truncated from the beginning.
3. The LSTM model produces scores for the output vocabulary.
4. The app selects the highest-scoring index using NumPy's `argmax` and maps it back to a word.
5. The predicted word appears in the interface.

```text
Input text → Tokenization → Padding → LSTM model → Predicted next word
```

## Technology Stack

- **Python** — application code
- **TensorFlow / Keras** — loading and running the LSTM model
- **Streamlit** — browser-based interface
- **NumPy** — selecting the predicted word index
- **Pickle** — loading the saved tokenizer and sequence length

## Project Structure

```text
Next_Word_Predictor/
├── app.py              # Streamlit interface and prediction logic
├── lstm_model.h5       # Trained LSTM model
├── tokenizer.pkl       # Tokenizer used to preprocess input
├── max_len.pkl         # Saved maximum training sequence length
├── requirements.txt    # Python dependencies
├── run_app.cmd         # Windows launcher using .venv
└── README.md           # Project documentation
```

The `.venv/` folder is created during setup and should not be committed to version control.

## Installation

This project was tested with **Python 3.12**. The commands below use PowerShell on Windows.

1. Clone or download this repository, then open a terminal in the project folder.
2. Make sure `lstm_model.h5`, `tokenizer.pkl`, and `max_len.pkl` are present alongside `app.py`.
3. With Python 3.12 installed and available through the Python launcher, create a virtual environment:

   ```powershell
   py -3.12 -m venv .venv
   ```

4. Install the dependencies into that environment:

   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

The model, tokenizer, and sequence length must come from the same training workflow.

## Running the App

After setup, run:

```powershell
.\run_app.cmd
```

Alternatively, launch Streamlit directly with the project's Python interpreter:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Open the local URL printed in your terminal, usually `http://localhost:8501`.

### Usage

1. Enter a few words or an unfinished sentence.
2. Click **Predict Next Word**.
3. Read the predicted word below the button.

Example observed with the included model:

```text
Input:      the world
Prediction: is
```

To stop the app, press `Ctrl+C` in the terminal running Streamlit.

## Troubleshooting

### `No module named streamlit`

The Python interpreter used to launch the app does not have Streamlit installed. Install the dependencies into `.venv` and launch the app using the commands above. Running plain `python` may use a different Python installation.

### Missing model or tokenizer files

Keep all three saved resources in the same folder as `app.py`, using the exact filenames shown in the project structure. The app resolves these paths relative to `app.py`.

### Dependency installation fails

Check that the virtual environment uses Python 3.12, the version used to test this project:

```powershell
.\.venv\Scripts\python.exe --version
```

## Limitations

- Prediction quality depends on the model's training data and learned vocabulary.
- The app predicts one word at a time; it does not generate complete sentences automatically.
- Unfamiliar words are handled according to the saved tokenizer's configuration and may provide limited useful context.
- The app always chooses the highest-scoring output rather than sampling alternative words.
- If the selected output index has no matching word in the tokenizer, the current app displays an empty prediction.
- This repository contains the inference app and saved resources. Training code, dataset details, and evaluation metrics are not included.

## Possible Improvements

- Show the top few predicted words and their model scores.
- Add an option to generate multiple words.
- Improve handling of inputs with no recognized vocabulary words.
- Include the training notebook, dataset description, and evaluation results.
- Add a screenshot or short demo of the interface.

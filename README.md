# College Enquiry Chatbot

A web-based college information and enquiry application developed as a BCA main project in 2023. The project combines a Flask web application with a machine-learning-based chatbot that answers common college-related questions.

## Overview

The application allows users to explore college information and submit enquiries through website forms. Its chatbot accepts a question in natural language, processes the text, predicts an intent using a trained PyTorch neural network, and returns one of the responses associated with that intent in `intents.json`.

The supplied project templates identify the sample institution as **P.A.S International College of Science and Technology**.

## Features found in the source code

- User registration and login.
- Separate admin and user login paths.
- Chatbot endpoint that accepts a message and returns a response.
- College information pages, including courses, campus, library, athletics and about pages.
- Admission form and admission-record viewing page.
- Contact enquiry form and contact-record viewing page.
- Research application form and research-record viewing page.
- Blood donor information form and donor-record viewing page.
- Intent-based chatbot responses for greetings, goodbye, thanks, jokes, courses, seats, syllabus, fees, address, class timings, office timings and admission enquiries.

> This list describes routes and templates present in the uploaded source. It does not imply that every feature has production-level authentication, validation or security.

## Technology stack

- **Python** – application and chatbot logic
- **Flask** – web framework
- **MySQL** – relational database
- **PyMySQL** – Python MySQL driver
- **PyTorch** – neural network implementation and model training
- **NLTK** – tokenization and stemming
- **NumPy** – numerical processing and bag-of-words vectors
- **HTML, CSS and JavaScript** – frontend
- **Bootstrap and jQuery** – frontend assets included in `static/`

Exact runtime and package versions are not recorded in the supplied project files.

## Chatbot workflow

1. The user enters a question in the website chat interface.
2. The Flask `/predict` route receives the message as JSON.
3. `chat.py` tokenizes the question using NLTK.
4. The words are stemmed and converted into a bag-of-words vector using the vocabulary saved in the trained model data.
5. The PyTorch neural network predicts an intent category.
6. If the predicted probability is greater than `0.75`, the application selects a response associated with that intent from `intents.json`.
7. If the confidence threshold is not met, the chatbot returns `I do not understand...`.

### Model training

Run `train.py` to train the model from the patterns and tags in `intents.json`. The training script saves the trained model state, vocabulary and intent tags to `data.pth`.

The training settings currently written in `train.py` are:

- Epochs: `1000`
- Batch size: `8`
- Learning rate: `0.001`
- Hidden layer size: `8`
- Loss function: PyTorch `CrossEntropyLoss`
- Optimizer: Adam

The neural network architecture is defined in `model.py` and contains three linear layers with ReLU activation between the first two layers.

## Project structure

```text
college_enquiry_chatbot/
├── main.py                 # Flask application and website routes
├── chat.py                 # Loads model and generates chatbot responses
├── train.py                # Trains the chatbot model
├── model.py                # PyTorch neural network definition
├── nltk_utils.py           # Tokenization, stemming and bag-of-words utilities
├── intents.json            # Chatbot intent patterns and responses
├── data.pth                # Saved trained model data
├── templates/              # Jinja/HTML pages
└── static/                 # CSS, JavaScript, images and frontend libraries
```

## Requirements

Install Python and MySQL on your machine. The original project does not include a `requirements.txt` file or pinned dependency versions, so compatible package versions may need to be selected for your Python environment.

The Python packages imported by the source include:

- Flask
- PyMySQL
- PyTorch (`torch`)
- NLTK
- NumPy

Install them with:

```bash
pip install Flask PyMySQL torch nltk numpy
```

Depending on your NLTK installation, you may need to download the tokenizer data used by `nltk.word_tokenize`:

```bash
python -c "import nltk; nltk.download('punkt')"
```

If your installed NLTK version reports that an additional tokenizer resource is missing, follow the resource name in its error message.

## Database setup

The Flask application connects to a local MySQL database and uses the following table names in its SQL queries:

- `acc` – account/login records
- `rsp` – research application records
- `adii` – admission records
- `cc` – contact enquiry records
- `blo` – blood donor records

The uploaded project does not include a database export or SQL schema. Create the database and tables with columns that match the `INSERT` and `SELECT` statements in `main.py` before running the application. The database name and connection settings in the original source should be reviewed and configured for your own environment.

## Configure database credentials securely

**Do not publish database passwords or secret credentials to GitHub.** The original `main.py` contains hardcoded local database connection credentials. Before making this repository public:

1. Remove the hardcoded credentials from `main.py`.
2. Read the database host, username, password and database name from environment variables or a local configuration file excluded by `.gitignore`.
3. If credentials have already been pushed to a remote repository, change the database password. Removing a password from the latest commit does not remove it from Git history.

Also note that the original login implementation should be reviewed before deployment. In particular, passwords should be securely hashed, sessions and authorization should be implemented and checked, and forms should receive appropriate validation and CSRF protection.

## Run the application

After installing the dependencies and configuring the MySQL database connection and required tables:

```bash
python main.py
```

The Flask development server starts using the settings in `main.py`. Open the local address printed in the terminal (typically `http://127.0.0.1:5000/`) in your browser.

The project currently starts Flask with `debug=True`. This is suitable only for local development. Disable debug mode before deploying the application.

## Retrain the chatbot

If you edit the patterns or responses in `intents.json`, retrain the model:

```bash
python train.py
```

This regenerates `data.pth`, which is loaded by `chat.py` when the chatbot starts.

## Important notes

- `data.pth` is the trained model artifact supplied with this project.
- `intents.json` contains the chatbot's intent patterns and response text.
- The exact Python, Flask, PyTorch, NLTK, NumPy, PyMySQL and MySQL versions used in the original 2023 environment could not be confirmed from the supplied files.
- The project is preserved as an academic project. Review and update its security, database configuration and error handling before any public or production deployment.

## Academic project

**Project title:** College Enquiry Chatbot  
**Project type:** BCA Main Project  
**Development year:** 2023

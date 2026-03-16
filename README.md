# 🧠 Text Summarization Project
The Text Summarization Project is a comprehensive solution for generating concise summaries from long documents, specifically designed for the Marathi language. This project aims to provide an efficient and accurate text summarization model, utilizing natural language processing techniques and graph-based ranking algorithms. The core features of this project include text preprocessing, tokenization, sentence splitting, stemming, and text ranking.

## 🚀 Features
- **Text Preprocessing**: The project includes a robust text preprocessing module, capable of handling tokenization, sentence splitting, and stemming.
- **Graph-Based Ranking**: The project utilizes a graph-based ranking model to generate a summary based on keyphrases.
- **Positional Distribution**: The project calculates the positional distribution for each word in the sentences, allowing for more accurate text analysis.
- **User Interface**: The project includes a user-friendly interface built using the Streamlit library, making it easy to interact with the model.
- **Marathi Language Support**: The project is specifically designed for the Marathi language, providing a unique solution for text summarization in this language.

## 🛠️ Tech Stack
- **Python**: The primary programming language used for the project.
- **NLTK Library**: Used for natural language processing tasks, including tokenization and sentence splitting.
- **Networkx Library**: Used for creating and manipulating complex networks for the graph-based ranking model.
- **Streamlit Library**: Used for building the user interface.
- **IO Library**: Used for input/output operations, such as reading files.
- **Re Library**: Used for regular expression operations.

## 📦 Installation
To install the project, follow these steps:
1. Clone the repository using `git clone`.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Run the project using `streamlit run text_rank_positional_Marathi.py`.

## 💻 Usage
To use the project, follow these steps:
1. Run the project using `streamlit run text_rank_positional_Marathi.py`.
2. Upload a text file or enter text manually in the user interface.
3. Click the "Summarize" button to generate a summary.

## 📂 Project Structure
```markdown
.
├── preprocess.py
├── text_rank_positional_Marathi.py
├── word_list_marathi.txt
├── README.md
└── requirements.txt
```

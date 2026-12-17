# 🎓 E-Learning Content Recommendation System

## 📖 Overview
This project recommends online courses from a Coursera dataset. A user enters a topic or learning interest, and the system finds courses that are related to it. Users can also give feedback on the recommendations so that the next list can be improved.

**Important:** The source code expects a file named `CourseraDataset-Clean.csv`. That dataset was not present in the repository file list reviewed for this README. Add the dataset to the project folder before running the application.

## 💡 Motivation
A large course catalogue can make it difficult to find the right course. This project uses text matching and course information to make course discovery easier.

## ✨ Features
- Accepts a topic or learning interest from the user.
- Cleans course descriptions and learning-skill text.
- Finds related courses using TF-IDF and cosine similarity.
- Uses nearest-neighbour search to find similar course entries.
- Accepts positive and negative feedback to refine recommendations.
- Considers course ratings and review counts when ranking results.
- Shows course links and saves selected course titles to `recommendations.csv`.

## 🧰 Tech Stack
- **Language:** Python
- **Interface:** Streamlit
- **Data handling:** NumPy, pandas
- **Text processing:** NLTK
- **Machine learning:** scikit-learn
- **Sparse matrices:** SciPy

## 🏗 Architecture
```mermaid
flowchart TD
    A[Coursera CSV dataset] --> B[Text cleaning and preparation]
    B --> C[TF-IDF feature vectors]
    C --> D[Nearest-neighbour search]
    E[User topic] --> F[Query cleaning and expansion]
    F --> D
    D --> G[Initial course recommendations]
    G --> H[User feedback]
    H --> I[Rocchio-style feedback update]
    I --> J[Re-ranked courses]
    J --> K[Streamlit interface and CSV output]
```

## 🔬 Methodology
1. The code combines the course title, course learning outcomes, and skill information into one text field.
2. It converts text to lowercase, removes unwanted characters and English stop words, and applies lemmatization.
3. It expands the search query with related words from WordNet.
4. TF-IDF converts course text into numerical vectors. The current code limits the vocabulary to 7,000 features.
5. K-nearest neighbours and cosine distance find courses related to the query.
6. A Rocchio-style feedback step moves the query representation towards liked courses and away from disliked courses.
7. The final ranking also uses course rating and review count. The code uses a weighted score based on semantic similarity (60%), rating (25%), and normalized review count (15%).

## 📦 Installation
Use Python 3. Install the required packages:

```bash
python -m pip install numpy pandas nltk scikit-learn scipy streamlit
```

Download the NLTK data used by the project:

```bash
python -c "import nltk; [nltk.download(x) for x in ['punkt', 'punkt_tab', 'stopwords', 'wordnet', 'omw-1.4']]"
```

Place `CourseraDataset-Clean.csv` in the project folder. The current `Main.py` also contains a Windows-specific NLTK data path. On another computer, remove or update that path so NLTK can use its normal data folder.

## ▶️ Execution
From the project folder, start the Streamlit application:

```bash
streamlit run GUI.py
```

Open the local URL printed by Streamlit. Enter a learning interest, review the suggested courses, and provide feedback through the interface. Selected course titles are written to `recommendations.csv`.

## 📊 Results
The application produces a list of relevant courses, course URLs, and a CSV file containing selected course titles. The repository does not provide a fixed accuracy score or a formal benchmark, so no numerical performance claim is made here.

## 🔮 Future Improvements
- Add the dataset or a clear download link and data licence.
- Move file paths and NLTK settings into a configuration file.
- Add tests for text cleaning, ranking, and feedback.
- Compare recommendations with a simple baseline and report precision, recall, or NDCG.
- Add filters for course level, duration, language, and rating.
- Save user feedback between sessions.

# Personalized Course Recommendation Engine

This project implements a **personalized course recommendation engine** using embeddings, a vector database, and the Gemini-2.0-Flash LLM. Given a user query (completed courses + interests), it returns the top recommended courses along with a relevance comment for each.

---

## Features

* Convert course descriptions into embeddings using `GoogleGenerativeAIEmbeddings`.
* Store embeddings in a **Chroma vector database** for fast semantic search.
* Retrieve top-k most relevant courses based on cosine similarity.
* Generate per-course **relevance comments** using Gemini-2.0-Flash.
* Interactive CLI where users can enter a query and get recommendations.

---

## Setup

1. **Clone the repository** (or download the files).

2. **Install required libraries**:

```bash
pip install -r requirements.txt
```

3. **Set your Google API key**:

Create a `.env` file in the project root and add:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

3. **Test with your own query**:
Use the last cell of the jupyter notebook to enter your own query regarding course recommendations

---

## Dependencies

Key libraries used:

* `langchain`
* `langchain_chroma`
* `langchain_google_genai`
* `pandas`
* `python-dotenv`

---

## Notes

* Ensure your `.env` contains a valid `GOOGLE_API_KEY` before running.
* The Gemini-2.0-Flash LLM is used for generating relevance comments.
* Adjust `TOP_K_RETURN` in `recommendation.py` to change the number of recommended courses.

---

## Example Usage

```
Enter your learning profile or interest: I know Azure basics and want to manage containers and build CI/CD pipelines.

Top Recommendations with Relevance:

- C008: DevOps Practices and CI/CD
  Relevance: Directly relevant as it covers CI/CD pipelines and DevOps practices.

- C025: MLOps: Productionizing Machine Learning
  Relevance: Useful if the user expands into ML workflows, though not directly tied to Azure.

- C006: Data Engineering on AWS
  Relevance: Somewhat relevant for cloud engineering but less aligned with Azure knowledge.
```

---

## License

This project is provided for educational purposes.

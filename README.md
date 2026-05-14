# 📚 Hybrid Book Recommender System

ML-проект по построению рекомендательной системы книг с использованием content-based filtering, collaborative filtering и matrix factorization.

Проект охватывает полный pipeline рекомендательной системы:
- exploratory data analysis;
- feature engineering;
- построение baseline моделей;
- content-based recommendations;
- SVD matrix factorization;
- hybrid recommendations;
- evaluation ranking-метриками.

---

# 🎯 Project Goal

Построить систему рекомендаций книг, которая учитывает:

- историю оценок пользователей;
- похожесть книг по контенту;
- скрытые предпочтения пользователей;
- комбинацию нескольких рекомендательных подходов.

---

# 📊 Dataset

Используется Goodreads Books Dataset.

Основные таблицы:

| Table | Description |
|---|---|
| `books` | информация о книгах |
| `ratings` | пользовательские оценки |
| `tags` | текстовые теги |
| `book_tags` | связь книг и тегов |

---

# 🔍 Exploratory Data Analysis

В рамках EDA были проанализированы:

- распределение пользовательских оценок;
- популярность книг;
- активность пользователей;
- количество оценок на книгу;
- разреженность user-item матрицы;
- cold-start проблема.

EDA помог определить ограничения данных и выбрать подходящие модели рекомендаций.

---

# 🧠 Implemented Models

## Popularity-Based Recommender

Baseline модель, рекомендующая:
- самые популярные книги;
- книги с высоким средним рейтингом;
- книги с достаточным количеством оценок.

---

## Content-Based Filtering

Для каждой книги создавался текстовый профиль:

```text
book profile = original_title + tags
```

После этого применялись:
- TF-IDF Vectorizer;
- cosine similarity;
- Nearest Neighbors.

Модель ищет книги, похожие по контенту и тегам.

---

## SVD Matrix Factorization

Для collaborative filtering была построена user-item матрица:

```text
rows    = users
columns = books
values  = ratings
```

После этого применялось SVD-разложение:

```text
R ≈ UΣVᵀ
```

где:
- `U` — user embeddings;
- `V` — book embeddings;
- скрытые факторы описывают предпочтения пользователей и характеристики книг.

---

## Hybrid Recommender

Hybrid модель объединяет:
- content-based score;
- SVD collaborative score.

Финальный score вычисляется как взвешенная комбинация двух моделей.

---

# 🔄 Project Pipeline

```text
Raw Data
    ↓
Data Cleaning
    ↓
EDA
    ↓
Feature Engineering
    ↓
Train/Test Split
    ↓
Model Training
    ↓
Top-N Recommendations
    ↓
Evaluation
    ↓
Hybrid Recommendations
```

---

# 📈 Evaluation

Для оценки качества top-N рекомендаций использовались ranking-метрики:

- Precision@K
- Recall@K
- nDCG@K

Релевантными считались книги с высокой пользовательской оценкой.

---

# 📊 Results

## Main Evaluation

| Model | Precision@10 | Recall@10 | nDCG@10 |
|---|---:|---:|---:|
| Content-Based | 0.0010 | 0.0050 | 0.0039 |
| SVD | 0.0110 | 0.0216 | 0.0146 |
| Hybrid | 0.0010 | 0.0050 | 0.0031 |

## Additional SVD Evaluation

| Model | Precision@10 | Recall@10 | nDCG@10 |
|---|---:|---:|---:|
| SVD | 0.0266 | 0.0410 | 0.0403 |

---

# 📌 Key Findings

- Popularity-based рекомендации подходят как baseline.
- Content-based filtering хорошо ищет похожие книги.
- SVD показывает лучший результат среди реализованных моделей.
- Hybrid модель требует дополнительной настройки score normalization и weighting.
- Разреженность user-item матрицы сильно влияет на качество рекомендаций.

---

# 🛠 Tech Stack

- Python
- pandas
- numpy
- scipy
- scikit-learn
- TF-IDF
- Nearest Neighbors
- SVD Matrix Factorization
- Jupyter Notebook

---

# 🗂 Project Structure

```text
book-recommender-system/
│
├── hybrid_recommender_system.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 🚀 Installation

## Clone repository

```bash
git clone https://github.com/aryanDarvishy/book-recommender-system.git
```

## Go to project folder

```bash
cd book-recommender-system
```

## Install dependencies

```bash
pip install -r requirements.txt
```

## Run notebook

```bash
jupyter notebook
```

Open:

```text
hybrid_recommender_system.ipynb
```

---

# 🧪 Example Usage

```python
recommend_svd_df(
    user_id=48386,
    R=R,
    train_matrix=rating_matrix_train,
    user_voc=user_voc,
    book_voc=book_voc,
    books=books,
    top_n=10
)
```

Example output:

| title | authors |
|---|---|
| The Shining | Stephen King |
| City of the Beasts | Isabel Allende |

---

# 🚧 Future Improvements

- Add ALS model for implicit feedback
- Implement ANN retrieval with Annoy or Faiss
- Add FastAPI service
- Improve hybrid score normalization
- Split notebook into separate modules
- Add experiment tracking
- Improve recommendation diversity

---

# ✅ Conclusion

Проект демонстрирует полный цикл разработки рекомендательной системы:

- анализ данных;
- feature engineering;
- построение baseline моделей;
- content-based filtering;
- collaborative filtering;
- matrix factorization;
- hybrid recommendations;
- evaluation ranking-метриками.

Лучший результат среди реализованных моделей показал SVD-based collaborative filtering.
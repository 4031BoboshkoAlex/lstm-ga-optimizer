# lstm-ga-optimizer
 LSTM-классификатор с оптимизацией гиперпараметров через генетический алгоритм и ансамблем бэггинга для задачи обнаружения отказов.
Исходные данные предоставлены институтом и не подлежат публикации. В репозитории — только код и результаты экспериментов
# Основные этапы

-  Разведочный анализ данных, инженерия признаков и отбор по Mutual Information

-  Три варианта признаков: original, filtered, full_engineered

-  Поиск гиперпараметров LSTM (число слоёв, units, dense-слои, dropout, L1/L2, оптимизатор) с помощью генетического алгоритма (DEAP)

-  Построение бэггинг-ансамбля (7 моделей) на лучших гиперпараметрах

-  Предобучение LSTM-автоэнкодера на неразмеченных данных + fine-tuning классификатора

-  Оценка: Classification Report, Balanced Accuracy, ROC-AUC, матрицы ошибок
# Лучший результат
| Dataset             | Balanced Accuracy | ROC-AUC |
|---------------------|-------------------|---------|
| filtered            | 0.9214            | 0.9829  |
| filtered_fine_tuned | 0.8599            | 0.9838  |
| full_engineered     | 0.8580            | 0.9919  |
| original            | 0.8495            | 0.9921  |
# Структура репозитория
- ResearchAnalyze.ipynb — анализ данных, feature engineering, подготовка датасетов
- Release_model.ipynb — генетический алгоритм, обучение бэггинг-ансамбля, автоэнкодер + fine-tuning
- models/ — сохранённые ансамбли
# Технологии
Python, TensorFlow / Keras, DEAP, scikit-learn, pandas, NumPy, seaborn, matplotlib, Jupyter Notebook

---

### Лицензия

MIT License

---

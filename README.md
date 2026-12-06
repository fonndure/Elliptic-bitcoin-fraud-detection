# Elliptic Bitcoin Fraud Detection

Выявление нелегальных (мошеннических) транзакций в блокчейн-сети Bitcoin на открытом датасете **Elliptic** с помощью методов машинного обучения. Учебный проект по дисциплине «Интеллектуальные системы управления и обработки информации в сфере финансовой безопасности и компьютерной криминалистике» (НИУ ВШЭ).

**Тема проекта:** методы выявления мошеннических схем в блокчейн-сетях.

## Задача

Для каждой размеченной транзакции Bitcoin предсказать, относится ли она к нелегальной активности (класс `illicit`). Сравниваются:

- логистическая регрессия на всех признаках (AF);
- Random Forest на локальных признаках (LF);
- Random Forest на всех признаках (AF).

Качество оценивается на **временном разбиении**: обучение на шагах 1-34, тест на шагах 35-49 (как в работе Weber et al., 2019). Это важно: модель проверяется на «будущем», а не на случайной выборке.

## Данные

Датасет **Elliptic Data Set** (открытый, обезличенный: адресов и персональных данных нет, признаки анонимизированы):

- Kaggle: <https://www.kaggle.com/datasets/ellipticco/elliptic-data-set>
- 203 769 транзакций (узлов), 234 355 рёбер, 49 временных шагов;
- 4 545 нелегальных, 42 019 легальных, 157 205 без метки;
- 166 признаков: временной шаг, 93 локальных, 72 агрегата по соседям.

Файлы данных **не хранятся в репозитории** (файл `features` весит более 650 МБ). Скачайте их с Kaggle и положите в `data/elliptic/`:

```
data/elliptic/
├── elliptic_txs_features.csv
├── elliptic_txs_classes.csv
└── elliptic_txs_edgelist.csv
```

## Структура репозитория

```
.
├── elliptic_baseline.py      # основной эксперимент на Elliptic
├── requirements.txt          # зависимости
├── results/
│   └── elliptic_results.json # метрики, матрицы ошибок, метрики по шагам, важность признаков
├── figures/
│   ├── elliptic_pr.png       # кривые precision-recall
│   └── elliptic_time.png     # метрики по временным шагам
└── README.md
```

## Установка и запуск

Требуется Python 3.10 или выше.

```bash
git clone https://github.com/fonndure/Elliptic-bitcoin-fraud-detection.git
cd Elliptic-bitcoin-fraud-detection
pip install -r requirements.txt
# положите три CSV-файла в data/elliptic/
python elliptic_baseline.py --dir data/elliptic
```

Скрипт выведет метрики в консоль и сохранит `results/elliptic_results.json`, `figures/elliptic_pr.png`, `figures/elliptic_time.png`. Время работы: несколько минут; нужно около 2-3 ГБ оперативной памяти.

### Запуск в Google Colab

1. Загрузите `elliptic_baseline.py` и `requirements.txt` в Colab.
2. Поместите три CSV-файла в папку `data/elliptic/` (для большого файла `features` удобнее подключить Google Drive и указать путь через `--dir`).
3. Выполните:
   ```
   !pip install -r requirements.txt
   !python elliptic_baseline.py --dir data/elliptic
   ```

## Методика

- **Единица анализа:** транзакция.
- **Метки:** `illicit` = 1, `licit` = 0; транзакции без метки в обучении и оценке не используются.
- **Разбиение:** обучение - шаги 1-34 (29 894 размеченных транзакций, 11,6 % нелегальных), тест - шаги 35-49 (16 670, 6,5 % нелегальных).
- **Модели:** логистическая регрессия (стандартизация, веса классов); Random Forest (300 деревьев, веса классов, `random_state=42`). Порог классификации 0,5, гиперпараметры не подбирались.
- **Метрики для класса illicit:** precision, recall, F1, PR-AUC.

## Результаты

Тест, шаги 35-49:

| Модель | Precision | Recall | F1 | PR-AUC |
|---|---|---|---|---|
| Логистическая регрессия (AF) | 0,184 | 0,879 | 0,304 | 0,292 |
| Random Forest (LF) | 0,939 | 0,696 | 0,800 | 0,785 |
| Random Forest (AF) | 0,991 | 0,692 | 0,815 | 0,795 |

Матрица ошибок Random Forest (AF): TP = 749, FP = 7, FN = 334, TN = 15 580.

![Precision-recall](figures/elliptic_pr.png)

### Дрейф во времени

Качество резко зависит от периода (Random Forest, AF):

| Период | Нелегальных | Найдено | Recall | F1 |
|---|---|---|---|---|
| Шаги 35-42 | 914 | 746 | 0,816 | 0,898 |
| Шаги 43-49 | 169 | 3 | 0,018 | 0,034 |

После шага 43 модель практически перестаёт находить нелегальные транзакции. В литературе это связывают с изменением типов нелегальной активности (закрытие крупного нелегального сервиса); в данной работе причина отдельно не проверялась. Практический вывод: модели с учителем нужны мониторинг дрейфа и регулярное переобучение.

![Метрики по шагам](figures/elliptic_time.png)

## Ограничения

- Признаки Elliptic анонимизированы, поэтому их смысл установить нельзя; размечено лишь около 23 % транзакций.
- Единица анализа - транзакция, а не кошелёк; типологии схем (Ponzi, peel chain и др.) в разметке не выделены.
- Один запуск, один `random_state`, без подбора гиперпараметров и калибровки порога; доверительные интервалы не оценивались.
- У логистической регрессии использованы веса классов, из-за чего её precision заметно ниже, чем в публикациях; прямое сравнение с ними некорректно.
- Графовые нейросети (GCN и др.) не реализованы.

## Литература

1. Weber M. et al. Anti-money laundering in Bitcoin: Experimenting with graph convolutional networks for financial forensics. KDD Workshop on Anomaly Detection in Finance, 2019. arXiv:1908.02591.
2. Elliptic Data Set, Kaggle: <https://www.kaggle.com/datasets/ellipticco/elliptic-data-set>.
3. Elmougy Y., Liu L. Demystifying fraudulent transactions and illicit nodes in the Bitcoin network for financial forensics (Elliptic++). KDD, 2023. arXiv:2306.06108.
4. Breiman L. Random forests. Machine Learning, 2001, 45, 5-32.
5. Pedregosa F. et al. Scikit-learn: Machine learning in Python. JMLR, 2011, 12, 2825-2830.

## Лицензия и данные

Датасет Elliptic распространяется на условиях, указанных на странице Kaggle; перед использованием ознакомьтесь с ними. Лицензия на код не указана; при публикации добавьте файл `LICENSE` (например, MIT).

 Automatization Notebook 🧠📊

Аналитический проект на языке **R**, посвящённый автоматизации обработки и анализа данных клинического исследования.

---

## 📁 Структура проекта

.
├── data/ # исходные данные и промежуточные файлы
├── Aut_hw.Rmd # основной R Markdown отчёт
├── outliers.csv # сохранённые аутлаеры
├── README.md # описание проекта (этот файл)
└── automatisation_061025.Rproj # проект RStudio

yaml
Copy code

---

## ⚙️ Описание анализа

В проекте выполняется:
- объединение датасетов (`dm`, `vs`, `lb`);
- предобработка данных (удаление дубликатов, пропусков, аутлаеров);
- расчёт описательной статистики;
- визуализация распределений и категориальных переменных;
- подготовка отчёта в Word-формате через **R Markdown**.

---

## 📦 Используемые пакеты

```r
library(tidyverse)
library(flextable)
library(summarytools)
library(usethis)
library(gert)
🚀 Как воспроизвести анализ
Клонируйте репозиторий:

bash
Copy code
git clone https://github.com/<твой_логин>/automatisation_061025.git
Откройте проект в RStudio (.Rproj файл).

Установите зависимости:

r
Copy code
install.packages(c("tidyverse", "flextable", "summarytools", "usethis", "gert"))
Запустите анализ:

r
Copy code
rmarkdown::render("Aut_hw.Rmd")
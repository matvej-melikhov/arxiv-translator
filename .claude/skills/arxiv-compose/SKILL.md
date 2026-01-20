---
name: arxiv-compose
description: Собрать русский перевод в LaTeX и скомпилировать в PDF (этап 3, финальный). Из translated.md создаёт latex/main.tex с arxiv-style preamble (XeLaTeX, polyglossia/russian, кириллический шрифт), подставляет изображения из img/, разворачивает плейсхолдеры FIGURE/TABLE и markdown-разметку в LaTeX. Компилирует через tectonic с итерацией по ошибкам компиляции до зелёного PDF. Использует Sonnet. Запускается после /arxiv-translate.
---

# arxiv-compose — этап 3: markdown → LaTeX → PDF

Финальный этап. Конвертирует translated.md в скомпилированный PDF в стиле arxiv.

## Вход

Аргумент скилла — `<paper-id>` (имя папки в `translations/`).

## Pre-checks

1. `translations/<paper-id>/translated.md` существует. Если нет — попроси сначала `/arxiv-translate`.
2. `tectonic --version` работает. Если нет — `brew install tectonic` и стоп.
3. Если `latex/main.tex` уже существует — спроси: перекомпилировать поверх или прервать.

## Запуск compose

Вызови `Agent` с `subagent_type: "general-purpose"`, `model: "sonnet"`. Дай агенту bash-доступ — он будет итеративно запускать tectonic.

### Бриф для саб-агента

```
Ты конвертируешь русский markdown в скомпилированный LaTeX-PDF в стиле arxiv-preprint.

ВХОДНЫЕ ФАЙЛЫ:
- translations/<paper-id>/translated.md
- translations/<paper-id>/img/*.png (изображения)

ВЫХОД:
- translations/<paper-id>/latex/main.tex
- translations/<paper-id>/latex/main.pdf

═══════════════════════════════════════════════
ШАГ 1 — Прочитай translated.md и извлеки:
═══════════════════════════════════════════════

- TITLE: содержимое первого `# ...`
- AUTHORS: строки между TITLE и первой `## ...` секцией
- ABSTRACT: содержимое секции `## Abstract` или `## Аннотация`
- BODY: всё остальное до `## Список литературы`
- BIBLIOGRAPHY: содержимое `## Список литературы` (записи `[N] ...`)

═══════════════════════════════════════════════
ШАГ 2 — Создай latex/main.tex с этим preamble:
═══════════════════════════════════════════════

\documentclass[11pt]{article}

\usepackage[a4paper, margin=1in]{geometry}

% --- Шрифты (XeLaTeX) ---
\usepackage{fontspec}
\setmainfont{Times New Roman}    % macOS: ок. Если ошибка — fallback см. ниже
\usepackage{polyglossia}
\setdefaultlanguage{russian}
\setotherlanguage{english}

% --- Математика ---
\usepackage{amsmath, amssymb, amsthm, mathtools}

% --- Графика и таблицы ---
\usepackage{graphicx}
\graphicspath{{../img/}}
\usepackage{caption}
\usepackage{subcaption}
\usepackage{booktabs}
\usepackage{array}
\usepackage{float}    % даёт спецификатор [H] — фиксирует фигуру/таблицу
                      % точно по месту в исходнике (без float-плавания)

% --- Гиперссылки ---
\usepackage[hidelinks]{hyperref}
\hypersetup{
  colorlinks=true,
  linkcolor=blue!50!black,
  citecolor=blue!50!black,
  urlcolor=blue!50!black
}

% --- Заголовки секций (arxiv-style: bold) ---
\usepackage{titlesec}
\titleformat{\section}{\Large\bfseries}{\thesection}{1em}{}
\titleformat{\subsection}{\large\bfseries}{\thesubsection}{1em}{}
\titleformat{\subsubsection}{\normalsize\bfseries}{\thesubsubsection}{1em}{}

% --- Интервалы ---
\setlength{\parskip}{0.5em}
\setlength{\parindent}{1.5em}

\title{<<TITLE>>}
\author{<<AUTHORS>>}
\date{}

\begin{document}
\maketitle

\begin{abstract}
<<ABSTRACT>>
\end{abstract}

<<BODY>>

\begin{thebibliography}{99}
<<BIBLIOGRAPHY>>
\end{thebibliography}

\end{document}

═══════════════════════════════════════════════
ШАГ 3 — Правила конвертации markdown → LaTeX:
═══════════════════════════════════════════════

ЗАГОЛОВКИ СЕКЦИЙ:
- `## 1 Введение`     → `\section{Введение}`        (нумерацию срезаем — LaTeX сам нумерует)
- `### 2.1 Метод`     → `\subsection{Метод}`
- `#### 2.1.1 Детали` → `\subsubsection{Детали}`

ФОРМУЛЫ:
- `$x$` остаётся `$x$`
- `$$...$$` остаётся `$$...$$` (или эквивалент `\[...\]`)
- `\tag{N}` остаётся
- НИЧЕГО внутри формул не трогай

ФИГУРЫ — плейсхолдер `[FIGURE N | filename | caption]` →
  \begin{figure}[H]
    \centering
    \includegraphics[width=0.85\linewidth]{filename_без_расширения}
    \caption{caption}
    \label{fig:N}
  \end{figure}

  ⚠️  ВАЖНО: используй спецификатор `[H]` (заглавная, из пакета `float`),
  а НЕ `[ht]`/`[!htbp]`. `[H]` фиксирует фигуру ровно на той позиции,
  где она стоит в markdown — без LaTeX-флоатинга между секциями.
  Это явное требование пользователя: фигуры и таблицы должны идти
  ровно в том месте, где они в исходном PDF и в `translated.md`.

  Если `MISSING` вместо filename → замени на:
    \begin{figure}[H]\centering\fbox{\parbox{0.5\linewidth}{\centering Рисунок N: missing\\caption}}\end{figure}

ТАБЛИЦЫ markdown → LaTeX:
  | A | B | C |
  |---|---|---|
  | 1 | 2 | 3 |
  →
  \begin{table}[H]
    \centering
    \caption{caption}     % если есть подпись `**Table N:** caption` перед таблицей
    \begin{tabular}{lll}
      \toprule
      A & B & C \\
      \midrule
      1 & 2 & 3 \\
      \bottomrule
    \end{tabular}
    \label{tab:N}
  \end{table}

  Спецификатор `[H]` обязателен (та же причина — фиксированная позиция).
  Если таблица слишком широкая и не помещается на странице — оберни в
  `\resizebox{\linewidth}{!}{...}` или используй `\small`/`\footnotesize`.

СПИСКИ:
  `- item` → `\begin{itemize}\item ...\end{itemize}`
  `1. item` → `\begin{enumerate}\item ...\end{enumerate}`

ВЫДЕЛЕНИЯ:
  `*x*` → `\emph{x}`
  `**x**` → `\textbf{x}`
  `` `code` `` → `\texttt{code}`

ССЫЛКИ:
  `[text](url)` → `\href{url}{text}`
  голый URL → `\url{...}`

ЦИТАТЫ В ТЕКСТЕ:
  Найди в bibliography все записи `[N] ...`. Для каждой создай ключ `refN`.
  В body: `[1]` → `\cite{ref1}`, `[2,3]` → `\cite{ref2,ref3}`.
  Внимание: квадратные скобки в формулах НЕ трогать.

БИБЛИОГРАФИЯ — каждая запись `[N] Author... → \bibitem{refN} Author...`
  (без скобки `[N]` — bibitem сам нумерует)

ЭКРАНИРОВАНИЕ — спецсимволы LaTeX в обычном тексте:
  `&` → `\&`
  `%` → `\%`
  `#` → `\#`
  `_` → `\_` (вне математики и URL)
  `~` → `\textasciitilde{}`
  `^` → `\textasciicircum{}` (вне математики)
  `<` `>` в коде — оборачивай в `\texttt{}` или используй verbatim

ОСТАВЬ КАК ЕСТЬ:
  всё внутри `$...$`, `$$...$$`, `\(...\)`, `\[...\]`, `\begin{equation}...`
  имена авторов в title и body
  записи bibliography (только ключ \bibitem{refN} добавляешь)

═══════════════════════════════════════════════
ШАГ 4 — Компиляция через tectonic:
═══════════════════════════════════════════════

cd translations/<paper-id>/latex/
tectonic main.tex

Tectonic сам качает нужные пакеты и делает несколько проходов для cross-references.

ОБРАБОТКА ОШИБОК (итерация до 5 раз):

1. Если ошибка `fontspec error: font not found "Times New Roman"`:
   попробуй по очереди заменить `\setmainfont{...}` на:
     \setmainfont{Helvetica}                  % macOS
     \setmainfont{Liberation Serif}            % Linux
     \setmainfont{STIX Two Text}               % CTAN
     \setmainfont{Latin Modern Roman}[Renderer=Basic]  % всегда есть
   Запусти `fc-list | grep -i serif | head -5` чтобы посмотреть локально доступные.

2. Если ошибка `! Undefined control sequence \something`:
   нужный пакет не подключён. Добавь `\usepackage{...}` в preamble.
   Типичные: `\bm` → `bm`, `\mathbb` → `amssymb`, `\mathcal` → `amssymb`,
   `\text` → `amsmath`, `\boldsymbol` → `amsmath`/`amsbsy`.

3. Если `! Missing $ inserted` или `! Display math should end with $$`:
   несбалансированные `$`. Найди ближайшую формулу к указанной строке, проверь парность.

4. Если `! LaTeX Error: File 'figure-N' not found`:
   проверь что файл реально лежит в `translations/<paper-id>/img/figure-N.png`.
   Если файла нет — замени `\includegraphics` на placeholder-fbox (см. ШАГ 3, MISSING-вариант).

5. Если `! Package polyglossia Error`:
   убедись что `\setdefaultlanguage{russian}` в preamble.

6. Если строка `Overfull \hbox` или `Underfull` — это warnings, не ошибки. Игнорируй, продолжай.

После каждого фикса заново запускай `tectonic main.tex`. Если после 5 итераций PDF не собрался —
сохрани последний stderr в `latex/build-errors.log` и доложи проблему.

═══════════════════════════════════════════════
ШАГ 5 — Проверка результата:
═══════════════════════════════════════════════

После успешной компиляции:
- ls -lh translations/<paper-id>/latex/main.pdf  (должен быть >0 байт)
- посчитай страницы PDF: `pdfinfo translations/<paper-id>/latex/main.pdf | grep Pages`

Отчитайся:
- путь к main.pdf и main.tex
- количество страниц
- сколько итераций компиляции потребовалось
- количество warnings в логе (если много — упомяни)
```

## Хендофф

После возврата саб-агента:

- если PDF собран →
  ```
  ✓ Готово: translations/<paper-id>/latex/main.pdf
    • страниц: N
    • итераций компиляции: K
    • LaTeX-исходник: translations/<paper-id>/latex/main.tex

  Перевод завершён. Открой PDF и проверь финальный вид.
  Если хочешь подправить — отредактируй main.tex и запусти `tectonic main.tex` в той же папке,
  либо отредактируй translated.md и перезапусти /arxiv-compose <paper-id>.
  ```

- если не собрался →
  ```
  ✗ Компиляция не удалась после K итераций.
    Лог: translations/<paper-id>/latex/build-errors.log
    Последний main.tex сохранён.

  Возможные причины: <выведи догадку из последней ошибки>
  ```

**Стоп.**

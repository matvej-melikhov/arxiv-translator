# arxiv translator

![cover](assets/cover.jpg)

Пайплайн перевода научных статей с [arxiv](https://arxiv.org/) с английского
на русский. Работает поверх [Claude Code](https://claude.com/claude-code) —
четыре скилла оркестрируются как 4 последовательных этапа: PDF → markdown →
русский markdown → LaTeX → скомпилированный PDF в стиле arxiv-preprint.

На обложке выше — слева первая страница оригинальной статьи [Schulman et al.,
2017, *Proximal Policy Optimization Algorithms*](https://arxiv.org/abs/1707.06347),
справа результат прогона через пайплайн.

## Что внутри

- **Транскрибация PDF через Claude Vision** (Opus). Восстанавливает текст,
  формулы в LaTeX (`$...$` / `$$...$$` с `\tag{}`), markdown-таблицы,
  плейсхолдеры под рисунки. Двухколоночная вёрстка читается в правильном
  порядке.
- **Двухпроходный перевод** (Sonnet). Сначала по тексту строится глоссарий
  EN→RU, затем перевод выполняется с этим глоссарием для консистентной
  терминологии. `\cite{}`, имена авторов и записи списка литературы
  остаются нетронутыми.
- **Сборка LaTeX и компиляция через Tectonic** (Sonnet + Tectonic). Готовый
  `.tex` с XeLaTeX-preamble, `polyglossia/russian`, кириллическим шрифтом
  и фиксированными `[H]`-позициями фигур. Tectonic сам подкачивает CTAN-пакеты.
- **Human-in-the-loop между этапами**. После каждого этапа можно проверить
  и поправить промежуточный markdown руками — следующий этап подхватит правки.
- **Никаких слэш-команд при использовании**. Достаточно кинуть PDF и говорить
  «дальше» / «ок» — оркестратор (CLAUDE.md) сам определяет текущий этап
  по содержимому `translations/<slug>/`.

## Архитектура

| Этап | Скилл | Модель | Вход → Выход |
|------|-------|--------|--------------|
| 0 | [`arxiv-init`](.claude/skills/arxiv-init/SKILL.md) | — | `PDF` → `translations/<slug>/{pages,img,latex}/` |
| 1 | [`arxiv-transcribe`](.claude/skills/arxiv-transcribe/SKILL.md) | Opus 4.7 (vision) | `pages/page-*.png` → `raw.md` |
| 2 | [`arxiv-translate`](.claude/skills/arxiv-translate/SKILL.md) | Sonnet 4.6 | `raw.md` → `glossary.md` → `translated.md` |
| 3 | [`arxiv-compose`](.claude/skills/arxiv-compose/SKILL.md) | Sonnet 4.6 + Tectonic | `translated.md` → `latex/main.tex` → `latex/main.pdf` |

Каждый этап завершается стопом и хендофф-сообщением. Оркестратор
([`CLAUDE.md`](CLAUDE.md)) автоматически определяет следующий этап
по состоянию папки.

## Установка

### Требования

- [Claude Code](https://claude.com/claude-code) — CLI или IDE-расширение
- macOS или Linux (тестировалось на macOS 25)
- Системные зависимости: `pdftoppm` (poppler) для рендера PDF в PNG
  и `tectonic` для компиляции LaTeX

```bash
brew install poppler tectonic
```

Tectonic выбран вместо MacTeX из-за размера (~80 МБ против ~5 ГБ) и
способности автоматически подкачивать нужные CTAN-пакеты при первом
запуске.

### Шрифты

В preamble используется `Times New Roman` (есть на macOS из коробки).
Для других ОС в `arxiv-compose/SKILL.md` прописана fallback-цепочка:
`Helvetica → Liberation Serif → STIX Two Text → Latin Modern Roman`.

### Получение проекта

```bash
git clone <url> arxiv-translator
cd arxiv-translator
claude
```

Скиллы находятся в `.claude/skills/` и подгрузятся автоматически при запуске
Claude Code в этом каталоге.

## Использование

Самый короткий путь:

```
$ claude
> переведи /Users/me/papers/attention.pdf
```

Дальше идёт диалог:

1. **arxiv-init** создаст `translations/attention-is-all-you-need/`,
   отрендерит страницы PDF и попросит положить скриншоты рисунков
   в `img/`. Имена файлов любые — например, дефолтные macOS-скриншоты
   `Снимок экрана 2026-05-07 в 01.50.50.png` отсортируются по timestamp
   и переименуются автоматически.
2. **arxiv-transcribe** прочитает страницы (Opus vision) и сохранит
   `raw.md` с восстановленными формулами и плейсхолдерами фигур.
3. **arxiv-translate** соберёт `glossary.md`, потом переведёт `raw.md`
   в `translated.md`.
4. **arxiv-compose** конвертирует в `latex/main.tex` и скомпилирует
   `main.pdf` через tectonic, итеративно правя LaTeX-ошибки.

Между любыми этапами можно открыть промежуточный `.md` в редакторе и
поправить — следующий этап увидит правки.

### Перезапуск этапа

Скажи «переделай транскрипцию» / «перепрогни перевод» / «пересобери pdf» —
оркестратор удалит соответствующий выход и запустит этап заново.

### Несколько статей параллельно

Каждая статья живёт в своём `translations/<slug>/`. Если в `translations/`
несколько папок, оркестратор по умолчанию работает с самой свежей или
спрашивает явно.

## Структура папки перевода

```
translations/<slug>/
├── original.pdf          # копия исходного PDF
├── pages/page-NN.png     # рендер страниц для vision (200 DPI)
├── img/figure-N.png      # скриншоты рисунков от пользователя
├── raw.md                # транскрипция (английский)
├── glossary.md           # терминологический словарь EN → RU
├── translated.md         # перевод (русский)
└── latex/
    ├── main.tex
    └── main.pdf          # финальный результат
```

`<slug>` выводится из названия статьи через метаданные PDF (`pdfinfo`)
или, если их нет, через vision-чтение первой страницы.
Например: `Proximal Policy Optimization Algorithms` → `proximal-policy-optimization-algorithms`.

## Кастомизация

| Хочешь поменять | Где править |
|-----------------|-------------|
| Стиль LaTeX-вёрстки (шрифт, поля, размер) | preamble в `arxiv-compose/SKILL.md` |
| Правила перевода (тон, форматы кавычек, аббревиатуры) | бриф саб-агента в `arxiv-translate/SKILL.md` |
| Отбор терминов в глоссарий | бриф «Проход A» в `arxiv-translate/SKILL.md` |
| Триггерные фразы для перехода между этапами | таблица в `CLAUDE.md` |
| DPI рендера страниц | флаг `-r` у `pdftoppm` в `arxiv-init/SKILL.md` |

## Особенности и ограничения

- **PDF-only.** Поддерживается только формат PDF. Загрузка arxiv-исходников
  в `.tar.gz` не реализована.
- **Изображения — руками.** Pdftoppm и vision-транскрибация не извлекают
  растровые рисунки из PDF — пользователь добавляет их сам как скриншоты.
  Это сознательный выбор: качество скриншотов выше, чем reverse-engineering
  растровых вложений.
- **Список литературы — verbatim.** Записи bibliography остаются на английском
  (это названия других статей; переводить их = ломать поиск). Переводится
  только заголовок раздела: `References` → `Список литературы`.
- **Только Claude Code.** Скиллы — формат Claude Code. Без него пайплайн
  не работает: транскрибация и перевод требуют LLM-вызовов.

## Стек

- [Claude Code](https://claude.com/claude-code) — оркестрация и инфраструктура скиллов
- [Claude Opus 4.7](https://www.anthropic.com/claude/opus) — vision-транскрипция
- [Claude Sonnet 4.6](https://www.anthropic.com/claude/sonnet) — перевод и LaTeX-конвертация
- [Tectonic](https://tectonic-typesetting.github.io/) — XeLaTeX-движок с автодокачкой пакетов
- [Poppler](https://poppler.freedesktop.org/) — `pdftoppm` для рендера и `pdfinfo` для метаданных
- [polyglossia](https://ctan.org/pkg/polyglossia) — multilingual support

## Лицензия

MIT

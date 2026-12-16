# Автоматизированное научное открытие и интерфейс исследования окружающего мира
16.12.2026 · Обзор и инженерная дорожная карта · Новые эксперименты не проводились.

## Цель
Разработать универсальный инструмент, который превращает вопрос человека в поиск известных закономерностей, измерение свойств, извлечение механизмов, проверку гипотез и применение знания. «Общение со Вселенной» используется как метафора взаимодействия с наблюдаемой средой через эксперименты и обратную связь, а не как доказанная персональная коммуникация.

## Предшествующие исследования
| Работа | Результат и значение |
|---|---|
| BACON, Langley и коллеги, с 1977 | Исторические системы индуктивного обнаружения закономерностей из данных. |
| Schmidt & Lipson (2009), Distilling Free-Form Natural Laws from Experimental Data | Символьный поиск математических зависимостей в измерениях физических систем. [Статья](https://pubmed.ncbi.nlm.nih.gov/19342586/) |
| King et al. (2009), The Automation of Science | Robot Scientist Adam: автоматизация генерации и лабораторной проверки гипотез в ограниченном биологическом домене. [DOI](https://doi.org/10.1126/science.1165620) |
| Udrescu & Tegmark (2020), AI Feynman | Символьная регрессия с использованием физических структур и декомпозиции. [Статья](https://pmc.ncbi.nlm.nih.gov/articles/PMC7159912/) |
| Boiko et al. (2023), Autonomous chemical research with large language models | Coscientist: применение LLM и инструментов к химическим экспериментам. [DOI](https://doi.org/10.1038/s41586-023-06792-0) |
| Szymanski et al. (2023), An autonomous laboratory for the accelerated synthesis of novel materials | A-Lab: автоматизированный цикл выбора и синтеза материалов. [DOI](https://doi.org/10.1038/s41586-023-06734-w) |
| AskNature | Каталог биологических стратегий по функциям. [Каталог](https://asknature.org/biological-strategies/), [таксономия](https://asknature.org/resource/biomimicry-taxonomy/) |
| PySR | Открытый инструмент символьной регрессии. [GitHub](https://github.com/astroautomata/PySR) |

Дополнительные направления из исходного обзора для проверки: Robin, AI Co-Scientist, Eve, EXHYTE и современные системы active causal discovery. Датировки и конкретные версии этих работ требуют отдельной сверки; не утверждать неподтверждённые результаты. Ссылки выше перенесены из обсуждения и известных библиографических идентификаторов, независимая повторная веб-проверка в этой итерации не проводилась.

## Карта компонентов
| Функция | Научное направление |
|---|---|
| Измерение свойств | Метрология, экспериментальная наука |
| Выявление закономерностей | Pattern discovery, symbolic regression |
| Восстановление динамики | System identification |
| Поиск причин | Causal discovery, causal inference |
| Выбор вопроса | Active learning |
| Проектирование эксперимента | Optimal experimental design |
| Оценка нового знания | Information gain |
| Перенос механизма | Biomimetics, analogical reasoning |
| Автономное исследование | Automated scientific discovery |
| Представление среды | World models |

## Архитектура
```mermaid
flowchart TD
 A[Вопрос и цель] --> B[Поиск готовых знаний]
 B --> C[Альтернативные гипотезы]
 C --> D[Выбор информативного эксперимента]
 D --> E[Измерения]
 E --> F[Закономерность и механизм]
 F --> G[Проверка причинности и переноса]
 G --> H[Библиотека проверенного опыта]
 H --> I[Следующий согласованный вопрос]
```
## Связь с methodology
- [EII](https://github.com/denis-linux/methodology/blob/main/environmental-inquiry-interface.md): общий интерфейс исследования.
- [FME](https://github.com/denis-linux/methodology/blob/main/fundamental-mechanism-extraction.md): извлечение механизма.
- [FML](https://github.com/denis-linux/methodology/tree/main/fundamental-mechanism-library): библиотека механизмов.
- [FMS](https://github.com/denis-linux/methodology/blob/main/fundamental-mechanism-substitution.md): подстановка.
- [MPU](https://github.com/denis-linux/methodology/blob/main/mechanism-potential-unfolding.md): раскрытие потенциала.
- [MFE](https://github.com/denis-linux/methodology/blob/main/mechanism-frontier-extension.md): расширение границ.

## Практический следующий этап
CPU-first прототип: взять открытый набор измерений, применить PySR или AI Feynman, сравнить восстановленную зависимость с известной и отложенными данными, сохранить контракт механизма, затем проверить перенос на другой набор. После этого добавить выбор экспериментов и причинные тесты. Метрики: ошибка, воспроизводимость, стоимость измерений, время, ложные закономерности и успешность переноса.

## Ограничения
Известные системы решают ограниченные задачи. Их объединение не доказывает универсальности или научной новизны. Корреляция не доказывает причинность; найденная формула не обязательно объясняет механизм. Случайные совпадения и эмоции не устанавливают наличие внешних сообщений. Приоритет — прямой поиск, измерение и воспроизводимый эксперимент.

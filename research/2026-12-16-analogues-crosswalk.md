# Научные аналоги Universe Research — сравнительная карта
16.12.2026. Прочитаны все 10 файлов исходного снимка main (485842916a7b59371ef539d396371a231a43dc7e). Поиск литературы целевой, не систематический; просмотрены доступные аннотации и описания, не все полные тексты. Новые эксперименты не проводились.

## Главный вывод
Наиболее близкая инженерная комбинация — ecological psychology (возможности среды), active inference (модель, действие, обратная связь), Brunswik lens model (эмпирическая информативность признаков), intrinsic motivation (прогресс обучения), automated scientific discovery (извлечение закономерностей и эксперимент). Это разные научные модели, не доказательство сознательной Вселенной или адресованных сообщений.

## Новые источники и соответствие проекту
| Источник | Что исследует | Связь |
|---|---|---|
| Friston et al., Action and behavior: a free-energy formulation (2010), https://pubmed.ncbi.nlm.nih.gov/20148260/ | Связь восприятия, действия и вероятностного вывода | EII, Universe Navigator |
| Parr, Pezzulo, Friston, Active Inference (2022), https://mitpress.mit.edu/9780262045353/active-inference/ | Единая формализация восприятия, планирования и действий | Модель среды и выбор действий |
| Lobo et al., The History and Philosophy of Ecological Psychology (2018), https://pmc.ncbi.nlm.nih.gov/articles/PMC6280920/ | Гибсон: affordances, возможности действия в отношении организма и среды | FME, OFU, поиск возможностей |
| Karelaia & Hogarth, Determinants of linear judgment (2008), https://pubmed.ncbi.nlm.nih.gov/18444703/ | Метаанализ 249 задач из 86 статей по модели линзы Брунсвика: информативность признаков, их использование и обратная связь | OVT, оценка надёжности измеримых признаков |
| Brunswik’s fundamental principle explained: A diffusion lens model of vicarious functioning (2026), https://pmc.ncbi.nlm.nih.gov/articles/PMC12913299/ | Формализация накопления свидетельств и адаптации к информативности признаков | Калибровка выбора информации |
| Williams, Adaptive management of natural resources (2011), https://www.sciencedirect.com/science/article/pii/S0301479710003737 | Структурированное обучение через управление и наблюдение результатов | ALN, EII |
| Wolf & De Groot, A Conceptual Framework for Personal Science (2020), https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2020.00021/full | Эмпирические методы для личных вопросов, главным образом здоровья | Universe Navigator; перенос вне здоровья требует проверки |
| Oudeyer & Kaplan, What is intrinsic motivation? (2007), https://pubmed.ncbi.nlm.nih.gov/18958277/ | Вычислительная типология внутренней мотивации и исследования | Functional Affective Controller |
| Kaplan & Oudeyer, In search of the neural circuits of intrinsic motivation (2007), https://pubmed.ncbi.nlm.nih.gov/18982131/ | Гипотеза выбора задач по ожидаемому прогрессу обучения | SDIA, HEMP |
| Varela, Thompson, Rosch, The Embodied Mind (1991), https://mitpress.mit.edu/9780262529365/the-embodied-mind/ | Энактивизм, воплощённое познание и субъективный опыт | UDM, философия восприятия |
| Konkoly et al., Real-time dialogue between experimenters and dreamers during REM sleep (2021), https://pubmed.ncbi.nlm.nih.gov/33607035/ | В лаборатории некоторые спящие отвечали экспериментаторам | UDM-2; не доказывает иную реальность |
| Bostrom, Are We Living in a Computer Simulation? (2003), https://academic.oup.com/pq/article-abstract/53/211/243/1610975 | Условный философский аргумент, не эмпирическое подтверждение симуляции | UDM-1 |
| Towards Robot Scientists for autonomous scientific discovery (2010), https://link.springer.com/article/10.1186/1759-4499-2-1 | Замкнутый цикл гипотез, инструментов, экспериментов и формализованной записи | EII/FME |
| Kramer et al., Automated Scientific Discovery: From Equation Discovery to Autonomous Discovery Systems (29.04.2026), https://link.springer.com/article/10.1007/s10994-025-06955-2 | Обзор от символьного поиска уравнений до автономных агентов и открытых проблем | RSD, EII |
| Makke & Chawla, Interpretable scientific discovery with symbolic regression (2024), https://link.springer.com/article/10.1007/s10462-023-10622-0 | Обзор извлечения интерпретируемых формул из данных | RSD, FME |

## Карта всех направлений репозитория
- UDM: философские модели реальности — Бостром, энактивизм; сон — лабораторная работа Konkoly; вопросы о посмертном сознании остаются неразрешёнными, философские гипотезы не равны физическим фактам.
- Universe Navigator / ALN: affordances, active inference, адаптивное управление, personal science. Использовать явно выбранные цели и измеримые результаты, не интерпретировать случайные события как инструкции.
- Реконструкция и функциональный аффект: обратные задачи и причинный вывод (см. существующий обзор), intrinsic motivation и learning progress; субъективные эмоции не доказывают истинность.
- RSD и возможности математики/физики: символьная регрессия, системная идентификация, управление, обратные задачи; см. существующий каталог.
- Автоматическое научное открытие: Robot Scientist, обзор Kramer 2026, символьная регрессия, экспериментальный дизайн; см. предыдущий обзор.

## Готовые программы
- https://github.com/infer-actively/pymdp — Python для дискретного active inference; POMDP, не универсальная модель мира.
- https://github.com/ActiveInferenceInstitute/pymcp — интерфейс MCP/REST к PyMDP по описанию проекта; не проверен запуском.
- https://github.com/astroautomata/PySR — символьная регрессия, ранее найден.
- https://asknature.org/biological-strategies/ — база природных стратегий, ранее найден.
Ни один инструмент в этой итерации не запускался.

## Предлагаемый пилот
В контролируемой программной среде агент получает конкретную техническую цель, набор доступных действий и измеримые наблюдения. Сравнить baseline, active inference и гибрид с FML/FME. Проверять полезность признаков на отложенных данных, калибровку прогнозов, стоимость действий, прирост знания и достижение цели. Не использовать личные совпадения как обучающие метки. Отдельно проверить перенос найденной закономерности через PySR. Новизна объединения не установлена.

## Ограничения
Источники подтверждают существование перечисленных направлений, но не эффективность Universe Navigator или EII. Не установлено наличие внешнего сознательного отправителя, скрытых персональных сообщений, переноса сознания после смерти или физической симуляции. Обзор не является исчерпывающим.

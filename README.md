# Привет, я yoursauze

Разрабатываю **приложения для Windows** и **инструменты для работы с ИИ**. Пишу на C# и TypeScript, для графики использую OpenGL и GLSL.

Мне нравится, когда одного взгляда хватает, чтобы понять, что происходит. В ScreenEditor уровень воды меняется вместе с температурой процессора. В AgentBus Cockpit разбираюсь, почему панель показывает пустой список задач, пока агент ещё работает.

## [ScreenEditor](https://github.com/yoursauze/ScreenYourWay) · живые сцены для мини-дисплеев

<p align="center">
  <a href="https://github.com/yoursauze/ScreenYourWay"><img src="https://raw.githubusercontent.com/yoursauze/ScreenYourWay/main/docs/square.png" height="160" alt="Квадратный дисплей с часами, температурой и музыкой"></a>&nbsp;&nbsp;
  <a href="https://github.com/yoursauze/ScreenYourWay"><img src="https://raw.githubusercontent.com/yoursauze/ScreenYourWay/main/docs/round.png" height="160" alt="Круглый дисплей в игре с температурой и FPS"></a>&nbsp;&nbsp;
  <a href="https://github.com/yoursauze/ScreenYourWay"><img src="https://raw.githubusercontent.com/yoursauze/ScreenYourWay/main/docs/landscape.png" height="160" alt="Прямоугольный дисплей с музыкой слева и температурой справа"></a>
</p>

Сделал редактор для экранов водоблоков и дополнительных мониторов. В нём можно собрать сцену из виджетов и задать, как она реагирует на запуск игры. Например, вместо обложки трека появится счётчик FPS. После выхода вернётся обложка.

Редактор сам подстраивает раскладку под форму экрана. Проверить, как это работает, можно без USB-панели и даже без игры.

**[Скачать для Windows](https://github.com/yoursauze/ScreenYourWay/releases/latest)** · [Как запустить демо](https://github.com/yoursauze/ScreenYourWay#попробовать-без-подключения-экрана) · [Как устроена поддержка дисплеев](https://github.com/yoursauze/ScreenYourWay/blob/main/docs/DISPLAY-DEVELOPMENT.md)

## [LearnHarness RU](https://github.com/yoursauze/learnharness-ru) · ИИ-репетитор на русском

Выпускаю русскую сборку [LearnHarness](https://github.com/amosblomqvist/learnharness) для Windows. Адаптировал интерфейс и инструкции для уроков, настроил русский язык диктовки по умолчанию и подготовил отдельный установщик.

**[Скачать LearnHarness RU](https://github.com/yoursauze/learnharness-ru/releases/latest)**

## [AgentBus Cockpit](https://github.com/StaysUp/agentbus-cockpit) · вклад в open source

Разобрался, почему панель теряла активную задачу. Если за время её выполнения завершались 200 новых задач, долгая задача уходила на следующую страницу истории. Панель проверяла только первую.

В [PR #254](https://github.com/StaysUp/agentbus-cockpit/pull/254) предложил искать активные задачи и на следующих страницах, а при обновлении проверять их по ID. В синтетическом тесте на **10 001 задаче** первый обход занял **51 запрос**, повторная проверка с одной долгой задачей — **2 запроса**.

[Все мои предложения для AgentBus Cockpit →](https://github.com/StaysUp/agentbus-cockpit/pulls?q=is%3Apr+author%3Ayoursauze)

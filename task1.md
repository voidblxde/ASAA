# Задание 1. Рефакторинг системы управления курсами (10 баллов)

Дисциплина: Архитектуры сервисов и приложений

## 1. Краткий анализ исходной системы

Система построена вокруг класса CourseManager. Он создаёт курсы, хранит данные, считает оценки, отправляет уведомления и вызывает платёжный API. В одном классе смешаны разные задачи.

Проблемы:

1. В CourseManager собраны создание курсов, бизнес-логика, уведомления и работа с внешними сервисами.
2. Курсы создаются через if/else; новый тип курса требует правки существующего кода.
3. Алгоритм расчёта оценки зашит в одном методе.
4. Уведомления отправляются вызовами sendEmail(...) из методов бизнес-логики.
5. Платёжная система вызывается напрямую через классы внешнего API.
6. Одинаковые действия повторяются в разных методах CourseManager.

При изменении email или платежей приходится править CourseManager. Код сложно тестировать.

## 2. Диаграмма классов (UML)

![Диаграмма классов](task1uml.png)

Рис. 1. Структура классов после рефакторинга.

## 3. Описание основных классов и их ответственности

CourseManager - вызывает enrollStudent и completeCourse. Сам не создаёт курсы, не считает оценку, не шлёт письма и не ходит в платёжный API.

CourseFactory - интерфейс createCourse(type): Course. OnlineCourseFactory и OfflineCourseFactory создают курсы нужного типа.

Course - интерфейс с методом calculateBaseGrade(). OnlineCourse и OfflineCourse - реализации.

GradingStrategy - интерфейс calculate(student, course). StandardGradingStrategy и PremiumGradingStrategy - разные алгоритмы расчёта.

CourseEventPublisher - хранит подписчиков, вызывает notifyObservers(event). NotificationObserver - интерфейс notify(event). EmailNotificationService и SmsNotificationService отправляют уведомления.

PaymentGateway - интерфейс processPayment(amount). ExternalPaymentAdapter вызывает LegacyPaymentService.charge(amount).

При регистрации CourseManager через фабрику создаёт курс, через PaymentGateway проводит оплату, через CourseEventPublisher шлёт событие подписчикам. При завершении курса оценку считает GradingStrategy, затем снова публикуется событие.

## 4. Используемые паттерны проектирования

Factory Method - OnlineCourseFactory и OfflineCourseFactory. Убирает if/else: новый тип курса - новая фабрика, CourseManager не меняется.

Strategy - GradingStrategy и реализации. Алгоритм оценки меняется без правки CourseManager.

Observer - CourseEventPublisher и NotificationObserver. Вместо sendEmail(...) публикуется событие, email и SMS обрабатывают отдельные классы.

Adapter - ExternalPaymentAdapter между PaymentGateway и LegacyPaymentService. При смене платёжного API меняется только адаптер.

## 5. Таблица соответствия проблем и решений

| Проблема | Решение | Используемый паттерн | Обоснование |
|---|---|---|---|
| Разнородные обязанности в CourseManager | Логика разнесена по классам, CourseManager только вызывает нужные компоненты | SRP | У каждого класса своя задача |
| Создание курсов через if/else | Создание в CourseFactory и конкретных фабриках | Factory Method | Новый тип курса без правки CourseManager |
| Жёсткий алгоритм оценки | Расчёт в GradingStrategy | Strategy | Меняется реализация интерфейса |
| sendEmail в бизнес-логике | Событие публикует CourseEventPublisher, доставку делают наблюдатели | Observer | Новый канал - новый класс-наблюдатель |
| Прямой вызов платёжного API | CourseManager использует PaymentGateway, детали API в адаптере | Adapter | Бизнес-код не зависит от LegacyPaymentService |
| Дублирование в методах CourseManager | Повторяющиеся шаги идут через одни и те же зависимости | DRY, KISS | Код не копируется в каждый метод |

## 6. Краткий вывод

CourseManager перестал делать всё сам и передаёт работу отдельным классам. Паттерны Factory Method, Strategy, Observer и Adapter решают проблемы из условия. CourseManager зависит от интерфейсов, поэтому систему проще менять и тестировать.

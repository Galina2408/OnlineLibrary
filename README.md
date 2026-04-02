# 📚 Online Library — ASP.NET Core MVC

## Как запустить в Visual Studio

1. Открой Visual Studio 2022
2. **File → Open → Project/Solution**
3. Выбери файл `OnlineLibrary.csproj`
4. Дождись загрузки NuGet пакетов
5. Нажми **F5** или кнопку ▶ (зелёный треугольник)
6. Браузер откроется автоматически на `https://localhost:7080`

---

## 🗂️ Структура проекта

```
OnlineLibrary/
├── Controllers/
│   ├── HomeController.cs      ← Главная + страница паттернов
│   └── BookController.cs      ← Каталог + детальная страница
├── Models/
│   └── Book.cs                ← Модель книги + Prototype
├── Patterns/
│   └── LibraryPatterns.cs     ← ВСЕ 5 ПАТТЕРНОВ
├── Views/
│   ├── Home/
│   │   ├── Index.cshtml       ← Главная страница
│   │   └── About.cshtml       ← Страница с описанием паттернов
│   ├── Book/
│   │   ├── Index.cshtml       ← Каталог книг
│   │   └── Details.cshtml     ← Страница книги
│   └── Shared/
│       └── _Layout.cshtml     ← Шаблон всех страниц
├── wwwroot/
│   ├── css/site.css           ← Стили (тёмная тема)
│   └── js/site.js             ← JavaScript
└── Program.cs                 ← Точка входа
```

---

## 🎯 5 Паттернов проектирования

### 1. SINGLETON (Одиночка) — `LibraryDatabase`
- **Файл:** `Patterns/LibraryPatterns.cs`
- **Суть:** Один экземпляр БД на всё приложение
- **Использование:** `LibraryDatabase.GetInstance()` во всех контроллерах

### 2. ABSTRACT FACTORY (Абстрактная фабрика) — `ILibraryThemeFactory`
- **Файл:** `Patterns/LibraryPatterns.cs`
- **Суть:** Создаёт семейства UI-компонентов (карточки + бейджи) для разных тем
- **Реализации:** `LightThemeFactory`, `DarkThemeFactory`

### 3. PROTOTYPE (Прототип) — `IBookPrototype`
- **Файл:** `Models/Book.cs`, `Patterns/LibraryPatterns.cs`
- **Суть:** Клонирование объектов книг через `book.Clone()`
- **Демонстрация:** На странице Details показан клон книги

### 4. FACTORY METHOD (Фабричный метод) — `PageCreator`
- **Файл:** `Patterns/LibraryPatterns.cs`
- **Суть:** Абстрактный создатель страниц; подклассы решают, какую страницу создать
- **Реализации:** `HomePageCreator`, `CatalogPageCreator`

### 5. BUILDER (Строитель) — `BookBuilder`
- **Файл:** `Patterns/LibraryPatterns.cs`
- **Суть:** Пошаговое создание объекта `Book` через Fluent Interface
- **Демонстрация:** Рекомендованная книга на главной создана через `BookDirector`

---

## 📄 Страницы сайта

| URL | Описание |
|-----|----------|
| `/` | Главная — герой, рекомендованная книга, каталог-превью |
| `/Book` | Каталог книг с фильтром по жанру и поиском |
| `/Book/Details/{id}` | Страница книги с демонстрацией Prototype + Factory |
| `/Home/About` | Описание всех 5 паттернов с кодом |

---

## 🛠 Требования

- .NET 8.0 SDK
- Visual Studio 2022 (Community/Professional/Enterprise)

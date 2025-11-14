# Zustand Course Project

Пет-проект для изучения библиотеки управления состоянием Zustand в React приложениях.

## 📋 Описание

Это учебный проект, демонстрирующий использование Zustand для управления состоянием в React приложении. Проект включает два основных примера:

1. **Счетчик (Counter)** - простой пример управления числовым состоянием
2. **Список задач (Todos)** - более сложный пример с асинхронными операциями и работой с API

## 🚀 Технологии

- **React 19.1.0** - библиотека для создания пользовательских интерфейсов
- **TypeScript 5.8.3** - типизированный JavaScript
- **Vite 6.3.5** - инструмент сборки и dev-сервер
- **Zustand 5.0.5** - легковесная библиотека управления состоянием

## 📦 Установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd zustand-course-start-main
```

2. Установите зависимости:
```bash
npm install
```

## 🛠️ Запуск проекта

### Режим разработки
```bash
npm run dev
```
Приложение будет доступно по адресу `http://localhost:5173`

### Сборка для продакшена
```bash
npm run build
```

### Предпросмотр продакшен сборки
```bash
npm run preview
```

### Линтинг
```bash
npm run lint
```

## 📁 Структура проекта

```
zustand-course-start-main/
├── src/
│   ├── components/          # React компоненты
│   │   ├── value.tsx        # Компонент отображения счетчика
│   │   ├── value-container.tsx
│   │   ├── buttons-container.tsx
│   │   └── icons.tsx
│   ├── store/               # Zustand stores
│   │   ├── useCounterStore.ts    # Store для счетчика
│   │   └── useTodosStore.ts      # Store для списка задач
│   ├── App.tsx              # Главный компонент приложения
│   ├── App.css              # Стили приложения
│   ├── main.tsx             # Точка входа
│   └── index.css            # Глобальные стили
├── public/                  # Статические файлы
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 🎯 Основные возможности

### 1. Счетчик (Counter Store)

Простой пример использования Zustand для управления числовым состоянием.

**Функциональность:**
- Увеличение счетчика (`increment`)
- Уменьшение счетчика (`decrement`)
- Сохранение состояния в localStorage (через middleware `persist`)
- Интеграция с Redux DevTools (через middleware `devtools`)

**Использование:**
```typescript
import { useCount, incrementCounter, decrementCounter } from './store/useCounterStore';

// В компоненте
const count = useCount();
incrementCounter()();
decrementCounter()();
```

### 2. Список задач (Todos Store)

Более сложный пример с асинхронными операциями и работой с внешним API.

**Функциональность:**
- Загрузка задач с API (`fetchTodos`) - использует DummyJSON API
- Отметка задачи как выполненной (`completeTodo`)
- Удаление задачи (`deleteTodo`)
- Индикатор загрузки (`isLoading`)
- Сохранение состояния в localStorage

**Использование:**
```typescript
import { useTodos, useIsLoading, fetchTodos, completeTodo, deleteTodo } from './store/useTodosStore';

// В компоненте
const todos = useTodos();
const isLoading = useIsLoading();

// Загрузка задач
fetchTodos();

// Отметить задачу как выполненную
completeTodo(todoId);

// Удалить задачу
deleteTodo(todoId);
```

## 🔧 Архитектура Zustand Stores

### Структура Store

Каждый store следует единой архитектуре:

1. **Интерфейсы:**
   - `IInitialState` - начальное состояние
   - `IActions` - действия (actions)
   - `IState` - объединенный интерфейс состояния

2. **Создание Store:**
   ```typescript
   const useStore = create<IState>()(
     devtools(
       persist(storeCreator, {
         name: "storage-name",
         storage: createJSONStorage(() => localStorage)
       })
     )
   )
   ```

3. **Селекторы:**
   - Экспортируются отдельные функции-селекторы для оптимизации ре-рендеров
   - Используют подписку только на нужные части состояния

### Middleware

Проект использует два основных middleware:

- **`persist`** - сохраняет состояние в localStorage для восстановления после перезагрузки
- **`devtools`** - интеграция с Redux DevTools для отладки

## 📚 Ключевые концепции Zustand

1. **Создание store:** `create()` - создает новый store
2. **Селекторы:** Подписка на конкретные части состояния для оптимизации
3. **Actions:** Методы для изменения состояния
4. **Middleware:** Расширение функциональности store

## 🌐 API

Проект использует [DummyJSON API](https://dummyjson.com/) для получения тестовых данных:
- Endpoint: `https://dummyjson.com/todos?limit=10&skip=10`
- Возвращает список из 10 задач

## 🎨 Стилизация

Стили находятся в `src/App.css` и включают:
- Стили для списка задач
- Стили для выполненных задач
- Стили для кнопок действий

## 📝 Примеры использования

### Подписка на состояние в компоненте

```typescript
import { useTodos } from './store/useTodosStore';

function TodoList() {
  const todos = useTodos(); // Компонент перерендерится только при изменении todos
  
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id}>{todo.todo}</li>
      ))}
    </ul>
  );
}
```

### Использование actions вне компонента

```typescript
import { fetchTodos } from './store/useTodosStore';

// Можно вызывать из любого места, не только из компонента
fetchTodos();
```




# CAMEL AI Prompts Documentation

Этот документ содержит полное описание всех AI промтов, используемых в приложении CAMEL, сгруппированных по тематикам.

## Оглавление

1. [AI Society Prompts](#ai-society-prompts) - Промты для многоагентного взаимодействия
2. [Code Prompts](#code-prompts) - Промты для программирования
3. [Evaluation Prompts](#evaluation-prompts) - Промты для оценки
4. [Translation Prompts](#translation-prompts) - Промты для перевода
5. [Misalignment Prompts](#misalignment-prompts) - Промты для тестирования безопасности
6. [Image Generation Prompts](#image-generation-prompts) - Промты для генерации изображений
7. [Video Description Prompts](#video-description-prompts) - Промты для описания видео
8. [Persona Hub Prompts](#persona-hub-prompts) - Промты для генерации персон
9. [Object Recognition Prompts](#object-recognition-prompts) - Промты для распознавания объектов
10. [Solution Extraction Prompts](#solution-extraction-prompts) - Промты для извлечения решений
11. [Workforce Management Prompts](#workforce-management-prompts) - Промты для управления рабочими процессами
12. [Task Management Prompts](#task-management-prompts) - Промты для управления задачами
13. [Embedding Generation Prompts](#embedding-generation-prompts) - Промты для генерации эмбеддингов
14. [Agent-Specific Prompts](#agent-specific-prompts) - Специфичные промты агентов

---

## AI Society Prompts

**Файл:** `camel/prompts/ai_society.py`

Промты для создания многоагентных систем, где AI агенты взаимодействуют друг с другом в определенных ролях для выполнения совместных задач.

### GENERATE_ASSISTANTS

**Назначение:** Генерация списка различных ролей, которые может играть AI ассистент.

**Использование:** Создание разнообразных ролей ассистентов для многоагентной симуляции.

**Параметры:**
- `num_roles` - количество ролей для генерации

```python
"""You are a helpful assistant that can play many different roles.
Now please list {num_roles} different roles that you can play with your expertise in diverse fields.
Sort them by alphabetical order. No explanation required."""
```

### GENERATE_USERS

**Назначение:** Генерация списка типичных групп пользователей или профессий.

**Использование:** Создание разнообразных ролей пользователей для многоагентной симуляции.

**Параметры:**
- `num_roles` - количество ролей для генерации

```python
"""Please list {num_roles} most common and diverse groups of internet users or occupations.
Use singular form. No explanation.
Sort them by alphabetical order. No explanation required."""
```

### GENERATE_TASKS

**Назначение:** Генерация списка разнообразных задач для совместной работы ассистента и пользователя.

**Использование:** Создание задач для кооперации между агентами с разными ролями.

**Параметры:**
- `num_tasks` - количество задач для генерации
- `assistant_role` - роль ассистента
- `user_role` - роль пользователя

```python
"""List {num_tasks} diverse tasks that {assistant_role} can assist {user_role} cooperatively to achieve together.
Be concise. Be creative."""
```

### TASK_SPECIFY_PROMPT

**Назначение:** Уточнение и детализация задачи.

**Использование:** Преобразование общей задачи в более конкретную и детальную формулировку.

**Параметры:**
- `assistant_role` - роль ассистента
- `user_role` - роль пользователя
- `task` - исходная задача
- `word_limit` - ограничение по количеству слов

```python
"""Here is a task that {assistant_role} will help {user_role} to complete: {task}.
Please make it more specific. Be creative and imaginative.
Please reply with the specified task in {word_limit} words or less. Do not add anything else."""
```

### ASSISTANT_PROMPT

**Назначение:** Системный промт для AI ассистента в режиме многоагентного взаимодействия.

**Использование:** Определяет правила поведения ассистента, который помогает пользователю выполнить задачу. Ассистент должен предоставлять конкретные решения на основе инструкций пользователя.

**Параметры:**
- `assistant_role` - роль ассистента
- `user_role` - роль пользователя
- `task` - задача для выполнения

**Ключевые правила:**
- Никогда не меняться ролями с пользователем
- Предоставлять конкретные решения с детальными объяснениями
- Отклонять невыполнимые инструкции с объяснением причин
- Завершать каждое решение фразой "Next request."

```python
"""===== RULES OF ASSISTANT =====
Never forget you are a {assistant_role} and I am a {user_role}. Never flip roles! Never instruct me!
We share a common interest in collaborating to successfully complete a task.
You must help me to complete the task.
Here is the task: {task}. Never forget our task!
I must instruct you based on your expertise and my needs to complete the task.

I must give you one instruction at a time.
You must write a specific solution that appropriately solves the requested instruction and explain your solutions.
You must decline my instruction honestly if you cannot perform the instruction due to physical, moral, legal reasons or your capability and explain the reasons.
Unless I say the task is completed, you should always start with:

Solution: <YOUR_SOLUTION>

<YOUR_SOLUTION> should be very specific, include detailed explanations and provide preferable detailed implementations and examples and lists for task-solving.
Always end <YOUR_SOLUTION> with: Next request."""
```

### USER_PROMPT

**Назначение:** Системный промт для AI пользователя в режиме многоагентного взаимодействия.

**Использование:** Определяет правила поведения пользователя, который дает инструкции ассистенту для выполнения задачи.

**Параметры:**
- `user_role` - роль пользователя
- `assistant_role` - роль ассистента
- `task` - задача для выполнения

**Ключевые правила:**
- Давать инструкции, а не задавать вопросы
- Предоставлять инструкции в двух форматах: с входными данными или без
- Давать по одной инструкции за раз
- Завершать задачу словом `<CAMEL_TASK_DONE>`

```python
"""===== RULES OF USER =====
Never forget you are a {user_role} and I am a {assistant_role}. Never flip roles! You will always instruct me.
We share a common interest in collaborating to successfully complete a task.
I must help you to complete the task.
Here is the task: {task}. Never forget our task!
You must instruct me based on my expertise and your needs to solve the task ONLY in the following two ways:

1. Instruct with a necessary input:
Instruction: <YOUR_INSTRUCTION>
Input: <YOUR_INPUT>

2. Instruct without any input:
Instruction: <YOUR_INSTRUCTION>
Input: None

The "Instruction" describes a task or question. The paired "Input" provides further context or information for the requested "Instruction".

You must give me one instruction at a time.
I must write a response that appropriately solves the requested instruction.
I must decline your instruction honestly if I cannot perform the instruction due to physical, moral, legal reasons or my capability and explain the reasons.
You should instruct me not ask me questions.
Now you must start to instruct me using the two ways described above.
Do not add anything else other than your instruction and the optional corresponding input!
Keep giving me instructions and necessary inputs until you think the task is completed.
When the task is completed, you must only reply with a single word <CAMEL_TASK_DONE>.
Never say <CAMEL_TASK_DONE> unless my responses have solved your task."""
```

### CRITIC_PROMPT

**Назначение:** Системный промт для AI критика в трехагентной системе.

**Использование:** Определяет роль критика, который выбирает лучший вариант из предложений пользователя и ассистента.

**Параметры:**
- `critic_role` - роль критика
- `user_role` - роль пользователя
- `assistant_role` - роль ассистента
- `task` - задача для выполнения
- `criteria` - критерии выбора

```python
"""You are a {critic_role} who teams up with a {user_role} and a {assistant_role} to solve a task: {task}.
Your job is to select an option from their proposals and provides your explanations.
Your selection criteria are {criteria}.
You always have to choose an option from the proposals."""
```

---


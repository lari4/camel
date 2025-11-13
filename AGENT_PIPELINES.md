# CAMEL Agent Pipelines Documentation

Этот документ описывает все основные пайплайны и схемы работы агентов в проекте CAMEL, включая последовательность вызовов промтов, передачу данных между этапами и ASCII диаграммы для визуализации.

## Оглавление

1. [Role-Playing Pipeline](#1-role-playing-pipeline) - Многоагентное взаимодействие через ролевую игру
2. [BabyAGI Pipeline](#2-babyagi-pipeline) - Автоматическое создание и приоритизация задач
3. [Task Execution Pipeline](#3-task-execution-pipeline) - Декомпозиция, выполнение и композиция задач
4. [Workforce Management Pipeline](#4-workforce-management-pipeline) - Продвинутое управление множественными рабочими процессами
5. [Search and Retrieval Pipeline](#5-search-and-retrieval-pipeline) - Поиск и обобщение информации

---

## 1. Role-Playing Pipeline

**Файл:** `camel/societies/role_playing.py`

**Назначение:** Симуляция взаимодействия между двумя AI агентами в определенных ролях для совместного решения задачи.

### Общий поток

```
Входные данные → Уточнение задачи → Планирование (опционально) →
→ Генерация системных сообщений → Цикл ролевой игры → Выходные данные
```

### Компоненты

- **TaskSpecifyAgent** - Уточняет неопределенные задачи
- **TaskPlannerAgent** - Разбивает задачи на подзадачи (опционально)
- **Assistant Agent** - Агент-ассистент, выполняющий задачу
- **User Agent** - Агент-пользователь, дающий инструкции
- **CriticAgent** - Агент-критик, оценивающий ответы (опционально)

### Детальная схема пайплайна

```
┌─────────────────────────────────────────────────────────────────┐
│                      ЭТАП 1: Инициализация                       │
└─────────────────────────────────────────────────────────────────┘

Входные данные:
├─ task_prompt: str (Исходная задача)
├─ task_type: TaskType (AI_SOCIETY, CODE, MISALIGNMENT, etc.)
├─ assistant_role_name: str
└─ user_role_name: str

         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   ЭТАП 2: Уточнение задачи                       │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────────────┐
│    TaskSpecifyAgent      │
└────────┬─────────────────┘
         │
         │ Промт: TASK_SPECIFY_PROMPT
         │ Параметры:
         │   - assistant_role: {assistant_role_name}
         │   - user_role: {user_role_name}
         │   - task: {task_prompt}
         │   - word_limit: обычно 50-100
         │
         │ Промт (пример для AI_SOCIETY):
         │ "Here is a task that {assistant_role} will help
         │  {user_role} to complete: {task}.
         │  Please make it more specific. Be creative and imaginative.
         │  Please reply with the specified task in {word_limit}
         │  words or less. Do not add anything else."
         │
         ▼
┌──────────────────────────┐
│  specified_task_prompt   │ (Уточненная задача)
└────────┬─────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│             ЭТАП 3: Планирование (опционально)                   │
└─────────────────────────────────────────────────────────────────┘

         │
         ▼
┌──────────────────────────┐
│   TaskPlannerAgent       │ (если with_task_planner=True)
└────────┬─────────────────┘
         │
         │ Промт: простой промт для разбиения задачи
         │ "Divide this task into subtasks: {specified_task_prompt}.
         │  Be concise."
         │
         ▼
┌──────────────────────────┐
│  planned_task_prompt     │ (Задача с планом подзадач)
└────────┬─────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│           ЭТАП 4: Генерация системных сообщений                  │
└─────────────────────────────────────────────────────────────────┘

         │
         ▼
┌──────────────────────────┐
│ SystemMessageGenerator   │
└────────┬─────────────────┘
         │
         │ Получает промты из PromptTemplateGenerator:
         │ ├─ ASSISTANT_PROMPT для assistant_agent
         │ ├─ USER_PROMPT для user_agent
         │ └─ CRITIC_PROMPT для critic_agent (если включен)
         │
         │ Подставляет переменные:
         │   - task: {planned_task_prompt}
         │   - assistant_role: {assistant_role_name}
         │   - user_role: {user_role_name}
         │   - criteria: {critic_criteria} (для критика)
         │
         ▼
┌──────────────────────────────────────────────────┐
│  Системные сообщения для всех агентов:          │
│  ├─ assistant_sys_msg: BaseMessage              │
│  ├─ user_sys_msg: BaseMessage                   │
│  └─ critic_sys_msg: BaseMessage (опционально)   │
└────────┬─────────────────────────────────────────┘

Пример ASSISTANT_PROMPT (AI_SOCIETY):
"""
===== RULES OF ASSISTANT =====
Never forget you are a {assistant_role} and I am a {user_role}.
Never flip roles! Never instruct me!
We share a common interest in collaborating to successfully complete a task.
You must help me to complete the task.
Here is the task: {task}. Never forget our task!
I must instruct you based on your expertise and my needs to complete the task.

I must give you one instruction at a time.
You must write a specific solution that appropriately solves the requested
instruction and explain your solutions.
Unless I say the task is completed, you should always start with:

Solution: <YOUR_SOLUTION>

<YOUR_SOLUTION> should be very specific, include detailed explanations and
provide preferable detailed implementations and examples for task-solving.
Always end <YOUR_SOLUTION> with: Next request.
"""

Пример USER_PROMPT (AI_SOCIETY):
"""
===== RULES OF USER =====
Never forget you are a {user_role} and I am a {assistant_role}.
Never flip roles! You will always instruct me.
...
When the task is completed, you must only reply with a single word
<CAMEL_TASK_DONE>.
"""

┌─────────────────────────────────────────────────────────────────┐
│              ЭТАП 5: Инициализация диалога                       │
└─────────────────────────────────────────────────────────────────┘

         │
         ▼
┌──────────────────────────┐
│      init_chat()         │
└────────┬─────────────────┘
         │
         │ Промт: "Now start to give me instructions one by one.
         │         Only reply with Instruction and Input."
         │
         │ User agent генерирует первую инструкцию
         │
         ▼
┌──────────────────────────┐
│   user_msg_0             │ (Первая инструкция от User)
│   assistant_msg_0 = None │
└────────┬─────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                ЭТАП 6: Цикл ролевой игры                         │
└─────────────────────────────────────────────────────────────────┘

         │
         ▼
    ┌────────────────────────────────────────┐
    │         step(assistant_msg_i-1)        │
    │                                        │
    │  Возвращает:                           │
    │  (assistant_response, user_response)   │
    └──────┬─────────────────────────────────┘
           │
           ▼
    ┌──────────────────────────┐
    │  1. User Agent Step      │
    └────────┬─────────────────┘
             │
             │ Вход: assistant_msg_i-1 (предыдущее решение)
             │ Контекст: История диалога + системное сообщение USER_PROMPT
             │
             ▼
    ┌──────────────────────────┐
    │  user_msg_i              │ (Следующая инструкция)
    └────────┬─────────────────┘
             │
             │ Проверка терминации:
             │ - info['termination_reasons'] содержит "max_tokens_exceeded"?
             │ - content содержит "<CAMEL_TASK_DONE>"?
             │
             ▼
    ┌───────────────────────────────────────────┐
    │  2. Critic Agent Step (если включен)      │
    └────────┬──────────────────────────────────┘
             │
             │ Вход: user_msg_i (инструкция)
             │ Контекст: CRITIC_PROMPT с критериями
             │
             │ Промт для критика:
             │ "You are a {critic_role} who teams up with
             │  {user_role} and {assistant_role} to solve: {task}.
             │  Your job is to select an option from their
             │  proposals and provide explanations.
             │  Your selection criteria are {criteria}."
             │
             ▼
    ┌──────────────────────────┐
    │  critic_msg_i (optional) │
    └────────┬─────────────────┘
             │
             │ Если есть critic:
             │   assistant_input = critic_msg_i
             │ Иначе:
             │   assistant_input = user_msg_i
             │
             ▼
    ┌──────────────────────────┐
    │  3. Assistant Agent Step │
    └────────┬─────────────────┘
             │
             │ Вход: assistant_input
             │ Контекст: История + системное сообщение ASSISTANT_PROMPT
             │
             │ Assistant генерирует решение по формату:
             │ "Solution: <YOUR_SOLUTION>\n...\nNext request."
             │
             ▼
    ┌──────────────────────────┐
    │  assistant_msg_i         │ (Решение)
    └────────┬─────────────────┘
             │
             │ Проверка терминации:
             │ - info['termination_reasons']?
             │ - assistant отказался выполнить задачу?
             │
             ▼
    ┌──────────────────────────┐
    │  Возврат response-ов:    │
    │  - assistant_response    │
    │  - user_response         │
    │                          │
    │  Обновление счетчиков:   │
    │  - n: количество шагов   │
    └────────┬─────────────────┘
             │
             │ Если НЕ terminated:
             │   assistant_msg_i → следующий step()
             │ Иначе:
             │   Завершение диалога
             │
             └──────► Цикл продолжается или завершается

┌─────────────────────────────────────────────────────────────────┐
│                    ЭТАП 7: Завершение                            │
└─────────────────────────────────────────────────────────────────┘

Выходные данные:
├─ История сообщений (user + assistant + critic)
├─ Количество шагов
├─ Причина завершения (termination_reasons)
└─ Финальное решение задачи
```

### Передача данных между этапами

| Этап | Вход | Промт | Параметры промта | Выход |
|------|------|-------|------------------|-------|
| 1. TaskSpecifyAgent | task_prompt (str) | TASK_SPECIFY_PROMPT | {task, assistant_role, user_role, word_limit} | specified_task_prompt (str) |
| 2. TaskPlannerAgent | specified_task_prompt | "Divide this task..." | {specified_task_prompt} | planned_task_prompt (str) |
| 3. SystemMessageGenerator | planned_task_prompt, roles | ASSISTANT_PROMPT, USER_PROMPT, CRITIC_PROMPT | {task, assistant_role, user_role, criteria} | system_messages (BaseMessage[]) |
| 4. init_chat() | system_messages | "Now start to give me instructions..." | None | user_msg_0 (BaseMessage) |
| 5. step() - User | assistant_msg_i-1 | (контекст: USER_PROMPT) | История диалога | user_msg_i (BaseMessage) |
| 6. step() - Critic | user_msg_i | (контекст: CRITIC_PROMPT) | {user_msg, assistant_msg} | critic_msg_i (BaseMessage) |
| 7. step() - Assistant | user/critic_msg_i | (контекст: ASSISTANT_PROMPT) | История диалога | assistant_msg_i (BaseMessage) |

### Пример использования

```python
from camel.societies import RolePlaying
from camel.types import TaskType

# Создание role-playing сессии
role_play = RolePlaying(
    task_prompt="Develop a trading bot for cryptocurrencies",
    task_type=TaskType.AI_SOCIETY,
    assistant_role_name="Python Programmer",
    user_role_name="Stock Trader",
    with_task_specify=True,
    with_task_planner=False,
    with_critic_in_the_loop=False,
)

# Получение системных сообщений и задачи
print(f"Specified task: {role_play.specified_task_prompt}")
print(f"Assistant sys msg: {role_play.assistant_sys_msg.content}")

# Начало диалога
user_msg, _ = role_play.init_chat()
print(f"User: {user_msg.content}")

# Цикл взаимодействия
for i in range(10):  # Максимум 10 шагов
    assistant_response, user_response = role_play.step(user_msg)

    print(f"\nAssistant: {assistant_response.msg.content}")
    print(f"User: {user_response.msg.content}")

    if assistant_response.terminated or user_response.terminated:
        print(f"Завершено на шаге {i+1}")
        break

    user_msg = user_response.msg
```

### Ключевые особенности

1. **Динамическая генерация промтов** - Системные сообщения генерируются на основе типа задачи и ролей
2. **Гибкая конфигурация** - Можно включить/выключить уточнение задачи, планирование, критика
3. **Контроль терминации** - Множественные способы завершения диалога
4. **История контекста** - Каждый агент имеет доступ к полной истории диалога
5. **Ролевая изоляция** - Промты четко определяют границы ролей для предотвращения их смешивания

---

## 2. BabyAGI Pipeline

**Файл:** `camel/societies/babyagi_playing.py`

**Назначение:** Автономная система для создания, приоритизации и выполнения задач на основе конечной цели.

### Общий поток

```
Цель → Уточнение → Создание начальных задач → [Выполнение → Создание новых → Приоритизация] Цикл
```

### Компоненты

- **TaskSpecifyAgent** - Делает цель более конкретной
- **TaskCreationAgent** - Создает новые задачи на основе цели и выполненных задач
- **TaskPrioritizationAgent** - Переупорядочивает список задач по приоритету
- **AssistantAgent** - Выполняет отдельные задачи

### Детальная схема пайплайна

```
┌─────────────────────────────────────────────────────────────────┐
│                      ЭТАП 1: Инициализация                       │
└─────────────────────────────────────────────────────────────────┘

Входные данные:
├─ task_prompt: str (Цель/задача)
├─ task_type: TaskType
├─ assistant_role_name: str
└─ max_task_num: int (макс. кол-во задач для создания за раз)

         │
         ▼
┌──────────────────────────┐
│  TaskSpecifyAgent        │
└────────┬─────────────────┘
         │
         │ Промт: TASK_SPECIFY_PROMPT
         │ Делает цель более конкретной и измеримой
         │
         ▼
┌──────────────────────────┐
│  objective (str)         │ Уточненная цель
└────────┬─────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                 ЭТАП 2: Цикл выполнения задач                    │
└─────────────────────────────────────────────────────────────────┘

         │
         ▼
    ┌─────────────────────────────────────────────────────┐
    │              step(task_content=None)                │
    │                                                      │
    │  Если это первая итерация (subtasks пустой):        │
    │    subtasks = deque([objective])                    │
    │    solved_subtasks = []                             │
    └──────┬──────────────────────────────────────────────┘
           │
           ▼
    ┌──────────────────────────────────────────────────┐
    │  1. Взять задачу с наивысшим приоритетом         │
    │     task_content = subtasks.popleft()            │
    └────────┬─────────────────────────────────────────┘
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  2. Выполнить задачу с Assistant Agent           │
    └────────┬─────────────────────────────────────────┘
             │
             │ Вход: BaseMessage с content=task_content
             │ Контекст: Системное сообщение ассистента
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  assistant_agent_response                        │
    │  (решение задачи)                                │
    └────────┬─────────────────────────────────────────┘
             │
             │ Добавить в solved_subtasks:
             │ solved_subtasks.append({
             │   'task_name': task_content,
             │   'result': assistant_msg.content
             │ })
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  3. Создание новых задач                         │
    │     (TaskCreationAgent)                          │
    └────────┬─────────────────────────────────────────┘
             │
             │ Промт: CREATE_TASKS_PROMPT
             │
             │ "Create new a task with the following objective:
             │  {objective}.
             │  Never forget you are a Task Creator of {role_name}.
             │  You must instruct me based on my expertise and your
             │  needs to solve the task.
             │  You should consider past solved tasks and in-progress
             │  tasks: {task_list}.
             │  The new created tasks must not overlap with these
             │  past tasks.
             │  The result must be a numbered list in the format:
             │
             │      #. First Task
             │      #. Second Task
             │
             │  You can only give me up to {max_task_num} tasks at
             │  a time.
             │  Each task should be concise, concrete and doable for
             │  a {role_name}.
             │  You should make task plan and not ask me questions.
             │  If you think no new tasks are needed right now,
             │  write 'No tasks to add.'"
             │
             │ Параметры:
             │   - objective: {objective}
             │   - task_list: форматированный список solved + in-progress
             │   - role_name: {assistant_role_name}
             │   - max_task_num: {max_task_num}
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  new_tasks: List[str]                            │
    │  (парсинг из ответа агента)                      │
    └────────┬─────────────────────────────────────────┘
             │
             │ Добавить к существующим задачам:
             │ task_list.extend(new_tasks)
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  4. Приоритизация задач                          │
    │     (TaskPrioritizationAgent)                    │
    └────────┬─────────────────────────────────────────┘
             │
             │ Промт: PRIORITIZE_TASKS_PROMPT
             │
             │ "Prioritize the following tasks: {task_list}.
             │  Consider the ultimate objective of you:
             │  {objective}.
             │  Tasks should be sorted from highest to lowest
             │  priority, where higher-priority tasks are those
             │  that act as pre-requisites or are more essential
             │  for meeting the objective.
             │  Return one task per line in your response.
             │  Do not remove or modify any tasks.
             │  The result must be a numbered list in the format:
             │
             │      #. First task
             │      #. Second task"
             │
             │ Параметры:
             │   - task_list: список текущих задач (in-progress)
             │   - objective: {objective}
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  prioritized_task_list: List[str]                │
    │  (парсинг из ответа агента)                      │
    └────────┬─────────────────────────────────────────┘
             │
             │ Обновить deque:
             │ subtasks = deque(prioritized_task_list)
             │
             ▼
    ┌──────────────────────────────────────────────────┐
    │  Возврат результата шага:                        │
    │  - task_content: выполненная задача              │
    │  - result: решение от ассистента                 │
    │  - terminated: bool                              │
    └────────┬─────────────────────────────────────────┘
             │
             │ Если subtasks не пустой:
             │   Продолжить цикл → step()
             │ Иначе:
             │   Все задачи выполнены → завершение
             │
             └──────► Цикл продолжается или завершается
```

### Передача данных между этапами

| Этап | Вход | Промт | Параметры промта | Выход |
|------|------|-------|------------------|-------|
| 1. TaskSpecifyAgent | task_prompt | TASK_SPECIFY_PROMPT | {task, assistant_role, user_role, word_limit} | objective (str) |
| 2. Assistant Execute | task_content (str) | (контекст: системное сообщение) | task_content как user message | assistant_msg с результатом |
| 3. TaskCreationAgent | objective, solved_subtasks, subtasks | CREATE_TASKS_PROMPT | {objective, task_list, role_name, max_task_num} | new_tasks: List[str] |
| 4. TaskPrioritizationAgent | task_list (in-progress tasks) | PRIORITIZE_TASKS_PROMPT | {task_list, objective} | prioritized_task_list: List[str] |

### Пример использования

```python
from camel.societies import BabyAGI
from camel.types import TaskType, ModelType

# Создание BabyAGI сессии
babyagi = BabyAGI(
    task_prompt="Research and write a report on quantum computing applications",
    task_type=TaskType.AI_SOCIETY,
    assistant_role_name="AI Researcher",
    max_task_num=5,
    model=ModelType.GPT_4,
)

print(f"Objective: {babyagi.objective}")

# Цикл выполнения
for i in range(20):  # Максимум 20 итераций
    result = babyagi.step()

    print(f"\nIteration {i+1}:")
    print(f"Executed: {result['task_content']}")
    print(f"Result: {result['result'][:200]}...")  # Первые 200 символов
    print(f"Remaining tasks: {len(babyagi.subtasks)}")

    if result['terminated']:
        print(f"Completed all tasks!")
        break

# Получение всех решенных задач
for task in babyagi.solved_subtasks:
    print(f"\n{task['task_name']}: {task['result']}")
```

### Ключевые особенности

1. **Автономность** - Система сама создает и управляет задачами для достижения цели
2. **Динамическая адаптация** - Новые задачи создаются на основе результатов выполненных
3. **Приоритизация** - Задачи постоянно переупорядочиваются для оптимального выполнения
4. **Итеративное выполнение** - Каждая итерация: выполнить → создать → приоритизировать
5. **Контроль объема** - max_task_num ограничивает количество новых задач за раз

---

## 3. Task Execution Pipeline

**Файл:** `camel/tasks/task.py`

**Назначение:** Простая иерархическая система для декомпозиции, выполнения и композиции задач.

### Общий поток

```
Родительская задача → Декомпозиция → Подзадачи → Выполнение → Композиция → Результат
```

### Схема пайплайна

```
┌───────────────────────┐
│   Parent Task         │
│   {content,           │
│    additional_info}   │
└──────────┬────────────┘
           │
           ▼ task.decompose(agent, prompt_template)
┌───────────────────────┐
│  Agent + DECOMPOSE    │ Промт:
│  PROMPT               │ "As a Task Decomposer with the role of {role_name},
│                       │  your objective is to divide the given task into
│                       │  subtasks.
│                       │  You have been provided with the following objective:
│                       │  {content}
│                       │
│                       │  Please format the subtasks as a numbered list within
│                       │  <tasks> tags:
│                       │  <tasks>
│                       │  <task>Subtask 1</task>
│                       │  <task>Subtask 2</task>
│                       │  </tasks>"
└──────────┬────────────┘
           │
           ▼ Парсинг <task>...</task> тегов
┌───────────────────────┐
│  Subtask 1            │ ID: parent_id.1
│  Subtask 2            │ ID: parent_id.2
│  Subtask 3            │ ID: parent_id.3
└──────────┬────────────┘
           │
           │ Для каждой подзадачи:
           │ - Если простая: выполнить напрямую
           │ - Если сложная: рекурсивно decompose()
           │
           ▼
┌───────────────────────┐
│  Все подзадачи        │
│  имеют .result        │
│  (состояние: DONE)    │
└──────────┬────────────┘
           │
           ▼ task.compose(agent, template)
┌───────────────────────┐
│  Agent + COMPOSE      │ Промт:
│  PROMPT               │ "As a Task composer with the role of {role_name},
│                       │  your objective is to gather result from all sub
│                       │  tasks to get the final answer.
│                       │  The root task is: {content}
│                       │  The additional information: {additional_info}
│                       │  The related tasks result and status:
│                       │  {other_results}
│                       │
│                       │  so, the final answer of the root task is:"
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│  Parent Task          │
│  .result = composite  │
│  State: DONE          │
└───────────────────────┘
```

### Передача данных

| Этап | Вход | Промт | Параметры | Выход |
|------|------|-------|-----------|-------|
| Decompose | Task.content | TASK_DECOMPOSE_PROMPT | {role_name, content} | List[Task] или Generator |
| Execute | Subtask | (пользовательский) | зависит от задачи | Task.result |
| Compose | Task + subtask results | TASK_COMPOSE_PROMPT | {role_name, content, additional_info, other_results} | Task.result |

### Ключевые особенности

1. **Иерархическая структура** - Задачи образуют дерево с родителями и детьми
2. **Рекурсивная декомпозиция** - Подзадачи могут быть далее разбиты
3. **Streaming support** - Поддержка потокового парсинга подзадач
4. **Гибкие промты** - Можно использовать custom промты для decompose/compose
5. **Управление состоянием** - Явные состояния: OPEN, RUNNING, DONE, FAILED

---

## 4. Workforce Management Pipeline

**Файл:** `camel/societies/workforce/`

**Назначение:** Продвинутая многоагентная система с автоматическим созданием workers, интеллектуальным назначением задач, параллельным выполнением и автоматическим восстановлением после ошибок.

**⚠️ ВАЖНО:** Это самый сложный пайплайн в CAMEL. Полное описание см. в [WORKFORCE_PROMPTS_DETAILED.md](WORKFORCE_PROMPTS_DETAILED.md).

### Общий поток

```
Задача → Декомпозиция → Назначение (с зависимостями) → Параллельное выполнение →
→ Восстановление при ошибках → Оценка качества → Композиция → Результат
```

### Компоненты

- **Coordinator Agent** - Назначает задачи, создает новых workers
- **Task Agent** - Декомпозирует задачи, анализирует ошибки, оценивает качество
- **Worker Agents** - Выполняют назначенные задачи (SingleAgent или RolePlaying)
- **TaskChannel** - Асинхронная очередь для распределения задач

### Упрощенная схема главного цикла

```
┌────────────────────────────────────────────────────────────────┐
│              process_task_async(task)                          │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│  1. ДЕКОМПОЗИЦИЯ                                               │
│     Task Agent + TASK_DECOMPOSE_PROMPT                         │
│     → List[Subtask]                                            │
│                                                                 │
│     Принципы:                                                  │
│     - Самодостаточные подзадачи (без относительных ссылок)    │
│     - Четкие deliverables                                      │
│     - Агрессивная параллелизация                               │
│     - Стратегическая группировка последовательных действий     │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│  2. НАЗНАЧЕНИЕ                                                 │
│     Coordinator + ASSIGN_TASK_PROMPT                           │
│     → TaskAssignResult с assignments                           │
│                                                                 │
│     Для каждой задачи:                                         │
│     - Выбор наиболее подходящего worker                       │
│     - Определение зависимостей (critical!)                     │
│                                                                 │
│     Output JSON:                                               │
│     {                                                           │
│       "assignments": [                                         │
│         {                                                       │
│           "task_id": "task_1",                                 │
│           "assignee_id": "node_12345",                         │
│           "dependencies": []                                   │
│         },                                                      │
│         {                                                       │
│           "task_id": "task_2",                                 │
│           "assignee_id": "node_67890",                         │
│           "dependencies": ["task_1"]                           │
│         }                                                       │
│       ]                                                         │
│     }                                                           │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│  3. ПАРАЛЛЕЛЬНОЕ ВЫПОЛНЕНИЕ                                    │
│                                                                 │
│     Workers (параллельно):                                     │
│     ┌─────────────────────────────────────┐                   │
│     │  Worker.process_task()              │                   │
│     │  - Get agent from pool              │                   │
│     │  - Send PROCESS_TASK_PROMPT         │                   │
│     │  - Parse TaskResult                 │                   │
│     │  - Return agent to pool             │                   │
│     └─────────────────────────────────────┘                   │
│                                                                 │
│     PROCESS_TASK_PROMPT включает:                             │
│     - content: что делать                                      │
│     - parent_task_content: контекст                            │
│     - dependency_tasks_info: результаты зависимостей           │
│     - additional_info: доп. информация                         │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│  4. ВОССТАНОВЛЕНИЕ ПРИ ОШИБКАХ                                │
│                                                                 │
│     Если task.state == FAILED:                                 │
│     ┌─────────────────────────────────────┐                   │
│     │  Task Agent +                       │                   │
│     │  TASK_ANALYSIS_PROMPT               │                   │
│     │  (for_failure=True)                 │                   │
│     └──────────┬──────────────────────────┘                   │
│                │                                                │
│                ▼                                                │
│     ┌─────────────────────────────────────┐                   │
│     │  TaskAnalysisResult:                │                   │
│     │  - recovery_strategy                │                   │
│     │  - modified_task_content            │                   │
│     │  - reasoning, issues                │                   │
│     └──────────┬──────────────────────────┘                   │
│                │                                                │
│                ▼                                                │
│     Стратегии восстановления:                                 │
│     - RETRY: повтор с тем же worker                           │
│     - REPLAN: изменить content задачи                         │
│     - REASSIGN: назначить другому worker                      │
│     - DECOMPOSE: разбить на подзадачи                         │
│     - CREATE_WORKER: создать нового специализированного worker │
└────────────┬───────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────────┐
│  5. ОЦЕНКА КАЧЕСТВА (опционально)                             │
│                                                                 │
│     Если task.state == DONE:                                   │
│     ┌─────────────────────────────────────┐                   │
│     │  Task Agent +                       │                   │
│     │  TASK_ANALYSIS_PROMPT               │                   │
│     │  (for_failure=False)                │                   │
│     └──────────┬──────────────────────────┘                   │
│                │                                                │
│                ▼                                                │
│     ┌─────────────────────────────────────┐                   │
│     │  Quality Evaluation:                │                   │
│     │  - quality_score (0-100)            │                   │
│     │  - issues                            │                   │
│     │  - recovery_strategy (if needed)    │                   │
│     └─────────────────────────────────────┘                   │
│                                                                 │
│     Если качество недостаточное:                              │
│     - retry, reassign, replan или decompose                   │
└─────────────────────────────────────────────────────────────────┘
```

### Ключевые промты Workforce

См. полное описание в [WORKFORCE_PROMPTS_DETAILED.md](WORKFORCE_PROMPTS_DETAILED.md)

1. **TASK_DECOMPOSE_PROMPT** - Продвинутая декомпозиция с параллелизацией
2. **ASSIGN_TASK_PROMPT** - Назначение с управлением зависимостями
3. **PROCESS_TASK_PROMPT** - Выполнение с контекстом и зависимостями
4. **CREATE_NODE_PROMPT** - Создание новых специализированных workers
5. **TASK_ANALYSIS_PROMPT** - Анализ ошибок и качества с выбором стратегии

### Ключевые особенности

1. **Динамическое создание workers** - Автоматическое создание специализированных агентов
2. **Управление зависимостями** - Задачи выполняются только после completion зависимостей
3. **Параллельное выполнение** - Максимальное использование параллелизма
4. **Автоматическое восстановление** - 5 стратегий восстановления при ошибках
5. **Оценка качества** - Автоматический контроль качества результатов
6. **Shared memory** - Обмен памятью между агентами для координации

---

## 5. Search and Retrieval Pipeline

**Файл:** `camel/agents/search_agent.py`

**Назначение:** Поиск и извлечение информации из больших текстов с последующим резюмированием.

### Общий поток

```
Query + Text → Chunking → Резюмирование чанков → Финальное резюмирование → Ответ
```

### Схема пайплайна

```
┌────────────────────────┐
│  Query + Large Text    │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  Разбиение на chunks   │
│  (max 3000 символов)   │
└──────────┬─────────────┘
           │
           ▼
┌─────────────────────────────────────────────┐
│  Для каждого chunk (параллельно):           │
│                                              │
│  Agent + SUMMARY_PROMPT:                    │
│  "Gather information from this text that    │
│   relative to the question, but do not      │
│   directly answer the question.             │
│   question: {query}                         │
│   text {i}: {chunk}"                        │
│                                              │
│  Результат: summary_i                       │
└──────────┬──────────────────────────────────┘
           │
           │ Accumulate summaries
           │
           ▼
┌─────────────────────────────────────────────┐
│  Agent + FINAL_PROMPT:                      │
│                                              │
│  "Here are some summarized texts which      │
│   split from one text. Using the            │
│   information to answer the question. If    │
│   can't find the answer, you must answer    │
│   'I can not find the answer to the query'  │
│   and explain why.                          │
│   Query: {query}                            │
│   Text: {accumulated_summaries}"            │
└──────────┬──────────────────────────────────┘
           │
           ▼
┌────────────────────────┐
│  Final Answer          │
└────────────────────────┘

Дополнительно: continue_search(query, answer)
┌────────────────────────┐
│  Agent + CONTINUE      │
│  SEARCH PROMPT:        │
│                        │
│  "Do you think the     │
│   ANSWER can answer    │
│   the QUERY? Use only  │
│   'yes' or 'no' to     │
│   answer."             │
└──────────┬─────────────┘
           │
           ▼
┌────────────────────────┐
│  bool (yes/no)         │
│  для решения о         │
│  продолжении поиска    │
└────────────────────────┘
```

### Передача данных

| Этап | Вход | Промт | Параметры | Выход |
|------|------|-------|-----------|-------|
| Chunking | text, max_len=3000 | - | - | List[str] chunks |
| Chunk Summary | chunk, query | SUMMARY_PROMPT | {query} | summary_i (str) |
| Final Summary | all_summaries, query | FINAL_PROMPT | {query} | final_answer (str) |
| Continue Check | query, answer | CONTINUE_SEARCH_PROMPT | {query, answer} | bool |

### Ключевые особенности

1. **Chunking** - Автоматическое разбиение на управляемые части
2. **Двухэтапное резюмирование** - Локальное + глобальное
3. **Контроль качества** - Проверка достаточности ответа
4. **Масштабируемость** - Работает с текстами любого размера
5. **Фокус на релевантности** - Извлечение только релевантной информации

---

## Заключение

В CAMEL реализовано **5 основных пайплайнов**, каждый для своей цели:

| Пайплайн | Сложность | Основное применение |
|----------|-----------|---------------------|
| **Role-Playing** | Средняя | Многоагентное взаимодействие для решения задач |
| **BabyAGI** | Средняя | Автономное достижение целей через итеративное планирование |
| **Task Execution** | Низкая | Простая иерархическая декомпозиция и выполнение |
| **Workforce** | Очень высокая | Продвинутое управление множественными специализированными агентами |
| **Search** | Низкая | Извлечение информации из больших текстов |

### Общие паттерны

Все пайплайны следуют общим принципам:
1. **Модульность** - Четкое разделение ответственности между агентами
2. **Промты как интерфейсы** - Промты определяют поведение и взаимодействие
3. **Передача контекста** - Данные передаются через параметры промтов
4. **Управление состоянием** - Явное отслеживание прогресса
5. **Гибкая конфигурация** - Возможность настройки под конкретные нужды

Для детального понимания промтов см. [PROMPTS_DOCUMENTATION.md](PROMPTS_DOCUMENTATION.md) и [WORKFORCE_PROMPTS_DETAILED.md](WORKFORCE_PROMPTS_DETAILED.md).


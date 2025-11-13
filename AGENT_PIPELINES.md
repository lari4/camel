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


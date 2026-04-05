k# Описание назначений коллекций, типов данных и оценка памяти полей
---

## 1. Robots

Коллекция хранит текущее состояние роботов, их принадлежность к группе, позицию и миссии.
- **_id**: ObjectId (12 bytes)
- **name**: string (~128 bytes)
- **status**: string enum
  (`idle`, `moving`, `charging`, `error`, `offline`) (~32 bytes)
- **batteryLevel**: int32 (4 bytes)
- **groupId**: ObjectId (12 bytes)
- **groupName**: string (~128 bytes)
- **model**: string (~128 bytes)
-  **lastKnownPosition**
    - x: int (4 bytes) 
    - y: int (4 bytes)  
- **currentTaskId**: ObjectId | null (12 bytes)
- **currentTaskType**: string (128 bytes)
- **comments**: string (512 bytes)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

###### Итого: Robot ≈ 1120 bytes

### Индексы

- `(lastKnownPosition.x ASC, lastKnownPosition.y ASC)`

---

## 2. Groups

Коллекция групп роботов (логическая сегментация и управление приоритетами).

### Поля

- **_id**: ObjectId (12 bytes)
- **name**: string (~128 bytes)
- **description**: string (~512 bytes)
- **status**: string enum 
  (`active`, `inactive`, `paused`, `error`) (~32 bytes)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

###### Итого: Group ≈ 700 bytes 
---

## 3. Tracks

Коллекция треков движения роботов (история перемещений).

### Поля

- **_id**: ObjectId (12 bytes)
- **robotId**: ObjectId (12 bytes)
- **taskId**: ObjectId | null (12 bytes)
- **point**: текущая точка
  - **x**: int (4 bytes)
  - **y**: int (4 bytes)
- **speed**: double (8 bytes)
- **target**:  - точка назначения
    - **x**: int (4 bytes)
    - **y**: int (4 bytes)
- **timestamp**: date (8 bytes)

###### Итого: Track ≈ 68 bytes

### Индексы
- `point.x ASC, point.y ASC`,
- `(robotId ASC, timestamp DESC)`

---

## 4. Events

Коллекция событий, генерируемых роботами (телеметрия, ошибки, статусы, уведомления).

### Поля
* **_id**: ObjectId (12 bytes)
* **robotId**: ObjectId (12 bytes)
* **taskId**: ObjectId | null (12 bytes)
* **type**: string enum (~32 bytes)
  (`battery_low`, `battery_critical`, `obstacle_detected`, `task_start`, `task_complete`, `task_failed`, `error`, `warning`, `info`, `position_update`, `status_change`)
* **priority**: int (4 bytes)
* **message**: string (~256 bytes)
* **position**
  * x: int (4 bytes)
  * y: int (4 bytes)
* **timestamp**: date (8 bytes)

###### Итого: Events ≈ 336 bytes

### Индексы
  * `(position.x ASC, position.y ASC)`
  * `(robotId ASC, timestamp DESC)`

---

## 5. Tasks

Коллекция задач, назначаемых группам и роботам.

### Поля
* **_id**: ObjectId (12 bytes)
* **name**: string (~128 bytes)
* **groupId**: ObjectId (12 bytes)
* **groupName**: string (128 bytes)
* **executionRobots**: array of objects (~variable)

  Каждый элемент:

  * robotId: ObjectId (12 bytes)
  * assignedAt: date (8 bytes)
  * removedAt: date | null (8 bytes)
  * status: string enum (~32 bytes)
    (`assigned`, `working`, `completed`, `removed`)

* **type**: string enum (~32 bytes)
  (`patrol`, `inspection`, `transport`, `custom`)

* **taskStatus**: string enum (~32 bytes)
  `active`, `paused`, `completed`, `cancelled`, `failed`)

* **plannedRoute**

  * points: array of [int, int] (8 bytes per point)

* **startTime**: date (8 bytes)

* **endTime**: date | null (8 bytes)

* **createdAt**: date (8 bytes)

* **updatedAt**: date (8 bytes)
###### Итого: Task  ≈ 248 + 60*10 + 8 * 250 = 2848 (пусть 10 роботов на миссию, маршрут из 250 точек)


### Индексы

* compound index:
  * `(groupId ASC, taskStatus ASC)`

---

## 6. Obstacles

Коллекция препятствий (зоны, полигоны, bounding boxes).

### Поля
* **_id**: ObjectId (12 bytes)
* **points**: array of [int, int] (8 bytes per point)

* **minX**: int (4 bytes)
* **maxX**: int (4 bytes)
* **minY**: int (4 bytes)
* **maxY**: int (4 bytes)

* **name**: string (~128 bytes)
* **active**: bool (~1 byte)

* **createdAt**: date (8 bytes)

* **updatedAt**: date (8 bytes)
###### Итого: Obstacle ≈ 205 + 160 = 365 bytes (Пусть средний полигон = 20 вершин)
### Индексы
  * `(minX ASC, maxX ASC, minY ASC, maxY ASC)`


---

### 7. Visual Logs

Коллекция визуальных логов (ссылки на GridFS + координаты наблюдения).

### Поля
* **_id**: ObjectId (12 bytes)
* **robotId**: ObjectId (12 bytes)
* **taskId**: ObjectId | null (12 bytes)
* **gridFsFileId**: ObjectId (12 bytes)
* **timestamp**: date (8 bytes)
* **position**
  * x: int (4 bytes)
  * y: int (4 bytes)
* **description**: string (~256 bytes)
* **createdAt**: date (8 bytes)
###### Итого: Metadata ≈ 349 bytes

### Индексы

* `(robotId ASC)`
* `(timestamp DESC)`
* `(position.x ASC, position.y ASC)`
* `(gridFsFileId ASC)`

---

## 8. GridFS (файлы)

Используется для хранения бинарных данных (изображений).

### Структура

MongoDB создаёт две коллекции:

* `fs.files`
* `fs.chunks`

### Метаданные файла (`fs.files`)

* **length**: int64 (8 bytes)
* **chunkSize**: int32 (4 bytes)
* **uploadDate**: date (8 bytes)
* **filename**: string (~128 bytes)
* **metadata**: object (variable)

###### Итого: ≈ 1MB

### chunks

* **files_id**: ObjectId (12 bytes)
* **n**: int32 (4 bytes)
* **data**: binary (chunkSize, обычно 255KB)

---

# Оценка объема информации, хранимой в модели

## Описание пункта:
Оценка объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить все виды объектов; как общий объем зависит от количества объектов - нужно выразить через переменную (количество одного из видов объектов вашей БД)). У вас должна получится формула - зависимость объема от одной переменной(с числовыми коэффициентами).

---

- Robot ≈ 1120 bytes
- Group ≈ 700 bytes
- Track ≈ 68 bytes
- Events ≈ 336 bytes
- Task  ≈ 248 + 60*10 + 8 * 250 = 2848 (пусть 10 роботов на миссию, маршрут из 250 точек)
- Obstacle ≈ 205 + 160 = 365 bytes (Пусть средний полигон = 20 вершин)
- Visual logs:
  - Metadata ≈ 349 bytes ≈ 0.31 KB
  - само фото: 1 MB

### Теперь оценим объём данных

- **T** — число трек-точек  
- **M** — число миссий  
- **R** — число роботов  
- **G** — число групп  
- **O** — число препятствий (фиксировано: 100)  
- **E** — число событий  
- **F** — число фотографий  

\[
S = 1120R + 700G + 365O + 68T + 336E + 2848M + 349F + 1{,}048{,}576F
\]

**Пусть**:

- 1 миссия = 250 трек-точек  
- 1 группа на миссию  
- 10 роботов на группу  
- 50 событий на миссию  
- 10 фотографий на миссию  

\[
M = \frac{T}{250}, \quad
G = M, \quad
R = 10G = \frac{T}{25}, \quad
E = 50M = \frac{T}{5}, \quad
F = 10M = \frac{T}{25}, \quad
\]

---
**Подставим**:

\[
S = 1120\frac{T}{25} + 700\frac{T}{250} + 365 \cdot 100 + 68T + 336\frac{T}{5} + 2848\frac{T}{250} + 349\frac{T}{5} + 1{,}048{,}576\frac{T}{25}
\]

\[
S = 1120\frac{T}{25} + 700\frac{T}{250} + 36{,}500 + 68T + 336\frac{T}{5} + 2848\frac{T}{250} + 349\frac{T}{5} + 1{,}048{,}576\frac{T}{25}
\]

\[
S = 44.8T + 2.8T + 36{,}500 + 68T + 67.2T + 11.392T + 69.8T + 41943T = 42206T + 36500
\]

---
**Итого**:
\[
S = 263T + 41943T + 36500 =  42206T + 36500
\]
Где само фото = 41943T, а всё остальное = 263T

Но нам необходимо также учесть размер индексов. Будем считать, что индексы увеличивают документ в 2 раза. Тогда S = 42 469T + 36500

---

# Избыточность модели данных

Избыточность модели (отношение между фактическим объемом модели и «чистым» объемом данных).. У вас должна получится формула - зависимость избыточности от одной переменной (с числовыми коэффициентами).

---

Удалим поля:

Robots: 256R

* groupName → 128 bytes
* currentTaskType → 128 bytes

Tracks: 16T

* target → 8 bytes
* speed → 8 bytes

Events: 20E 

* position → 8 bytes
* taskId → 12 bytes

Tasks: 2528M

* executionRobots → ~400 bytes (10 роботов)
* plannedRoute.points → 2000 bytes (250 точек)
* name → 128 bytes

Obstacles: 16O
* bounding box → 16 bytes

Visual Logs: 284F
* description → 256 bytes
* position → 8 bytes
* taskId → 12 bytes
* createdAt → 8 bytes

## Считаем избыточность

Robots:
\[256R = 256 \cdot \frac{T}{25} = 10.24T\]
 
Tracks:
\[
16T
\]
Events:
\[
276E = 20 \cdot \frac{T}{5} = 4T
\]

Tasks:
\[
2528M = 2528 \cdot \frac{T}{250} = 10.112T
\]

Obstacles:
\[
16O = 1600
\]

Visual logs:
\[
284F = 284 \cdot \frac{T}{25} = 11.36T
\]

## Итоговый избыточный объём

Складываем:

\[
R_{\text{extra}}(T) =
10.24T + 16T + 4T + 10.112T + 11.36T + 1600
\]


\[
R_{\text{extra}}(T) = 51.712 + 1600
\]

## Итоговая избыточность модели

Будем рассчитывать без учёта объёма фотографий: 
\[
R(T) = \frac{263T}{(263-51.7)T} = 1,24
\]

# Примеры запросов к БД
Вот твой файл, унифицированный и аккуратно приведённый к одному формату везде 👇


# Примеры запросов к БД

## Список и фильтрация роботов

```python
db.robots.find({
  status: "idle",
  groupId: ObjectId("...")
}).sort({ updatedAt: -1 }).limit(50)
```

* Запросов: 1
* Сложность: O(log N)
* Коллекции: robots

---

## Детали робота

```python
db.robots.findOne({ _id: ObjectId("...") })
db.visual_logs.find({ robotId: ObjectId("...") }).limit(20)
```

* Запросов: 2
* Сложность: O(log N)
* Коллекции: robots, visual_logs

---

## Добавление робота

```python
db.robots.insertOne({
  name: "Robot A",
  status: "idle",
  batteryLevel: 100,
  groupId: ObjectId("GROUP_ID"),
  groupName: "Alpha",
  model: "X1",
  createdAt: new Date(),
  updatedAt: new Date()
})
```

* Запросов: 1
* Сложность: O(1)
* Коллекции: robots

---

## Назначение задачи роботам

```python
# 1. создаём задачу для группы
db.tasks.insertOne({
  name: "New Mission",
  groupId: ObjectId("GROUP_ID"),
  type: "patrol",
  taskStatus: "active",
  executionRobots: [],
  plannedRoute: {
    points: [[0, 0], [10, 10]]
  },
  createdAt: new Date(),
  updatedAt: new Date()
})

# 2. получаем роботов группы
db.robots.find({ groupId: ObjectId("GROUP_ID") })

# 3. назначаем задачу всем роботам группы
db.robots.updateMany(
  { groupId: ObjectId("GROUP_ID") },
  {
    $set: {
      currentTaskId: ObjectId("TASK_ID"),
      currentTaskType: "patrol"
    }
  }
)

# 4. добавляем роботов в задачу
db.tasks.updateOne(
  { _id: ObjectId("TASK_ID") },
  {
    $push: {
      executionRobots: {
        $each: []  // сюда логически подставляются роботы группы
      }
    }
  }
)
```

* Запросов: 4
* Сложность: O(N) (N роботов в группе)
* Коллекции: tasks, robots, groups

---

## Сохранение фото робота

```python
file_id = fs.put(open("image.jpg", "rb"), filename="image.jpg")

db.visual_logs.insertOne({
  robotId: ObjectId("ROBOT_ID"),
  taskId: ObjectId("TASK_ID"),
  gridFsFileId: file_id,
  timestamp: new Date(),
  position: { x: 10, y: 20 },
  description: "Obstacle detected",
  createdAt: new Date()
})
```

* Запросов: 2
* Сложность: O(1)
* Коллекции: visual_logs, GridFS

---

## Поиск фотографий робота

```python
db.visual_logs.find({
  robotId: ObjectId("ROBOT_ID")
}).sort({ timestamp: -1 })
```

* Запросов: 1
* Сложность: O(log N)
* Коллекции: visual_logs

```

# Реляционная модель

---

# 2. SQL схема (DDL) + оценка размера таблиц

---

## 2.1 Groups

CREATE TABLE groups (
    id UUID PRIMARY KEY,        -- 16 B
    name VARCHAR(128),          -- ~128 B
    description TEXT,           -- ~512 B
    status VARCHAR(16),         -- ~16 B
    created_at TIMESTAMP,       -- 8 B
    updated_at TIMESTAMP        -- 8 B
);

Итого: ≈ 688 B

---

## 2.2 Robots

CREATE TABLE robots (
    id UUID PRIMARY KEY,                     -- 16 B
    name VARCHAR(128),                       -- ~128 B
    status VARCHAR(16),                      -- ~16 B
    battery_level INT,                       -- 4 B
    group_id UUID REFERENCES groups(id),     -- 16 B
    model VARCHAR(128),                      -- ~128 B
    pos_x INT,                               -- 4 B
    pos_y INT,                               -- 4 B
    current_task_id UUID REFERENCES tasks(id), -- 16 B
    comments VARCHAR(512),                   -- 512 B
    created_at TIMESTAMP,                    -- 8 B
    updated_at TIMESTAMP                     -- 8 B
);

Итого: ≈ 860 B

---

## 2.3 Tracks

CREATE TABLE tracks (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),    -- 16 B
    x INT,                            -- 4 B
    y INT,                            -- 4 B
    speed DOUBLE PRECISION,           -- 8 B
    target_x INT,                     -- 4 B
    target_y INT,                     -- 4 B
    timestamp TIMESTAMP               -- 8 B
);
Итого: ≈ 80 B

---

## 2.4 Events

CREATE TABLE events (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),    -- 16 B
    type VARCHAR(32),                 -- ~32 B
    priority INT,                     -- 4 B
    message VARCHAR(256),             -- ~256 B
    pos_x INT,                        -- 4 B
    pos_y INT,                        -- 4 B
    timestamp TIMESTAMP               -- 8 B
);

Итого: ≈ 356 B

---

## 2.5 Tasks

CREATE TABLE tasks (
    id UUID PRIMARY KEY,              -- 16 B
    name VARCHAR(128),                -- ~128 B
    group_id UUID REFERENCES groups(id), -- 16 B
    type VARCHAR(32),                 -- ~32 B
    status VARCHAR(32),               -- ~32 B
    start_time TIMESTAMP,             -- 8 B
    end_time TIMESTAMP,               -- 8 B
    created_at TIMESTAMP,             -- 8 B
    updated_at TIMESTAMP              -- 8 B
);

Итого: ≈ 288 B

---

## 2.6 Task_Robots

CREATE TABLE task_robots (
    task_id UUID REFERENCES tasks(id),   -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    status VARCHAR(16),                 -- ~16 B
    assigned_at TIMESTAMP,              -- 8 B
    removed_at TIMESTAMP,               -- 8 B
    PRIMARY KEY (task_id, robot_id)
);
Итого: ≈ 64 B

---

## 2.7 Task_Routes

CREATE TABLE task_routes (
    task_id UUID REFERENCES tasks(id), -- 16 B
    point_order INT,                   -- 4 B
    x INT,                             -- 4 B
    y INT,                             -- 4 B
    PRIMARY KEY (task_id, point_order)
);

Итого: ≈ 28 B

---

## 2.8 Obstacles

CREATE TABLE obstacles (
    id UUID PRIMARY KEY,      -- 16 B
    name VARCHAR(128),        -- ~128 B
    min_x INT,               -- 4 B
    max_x INT,               -- 4 B
    min_y INT,               -- 4 B
    max_y INT,               -- 4 B
    active BOOLEAN,          -- 1 B
    created_at TIMESTAMP     -- 8 B
);

Итого: ≈ 169 B

---

## 2.9 Obstacle Points

CREATE TABLE obstacle_points (
    obstacle_id UUID REFERENCES obstacles(id), -- 16 B
    point_order INT,                          -- 4 B
    x INT,                                    -- 4 B
    y INT,                                    -- 4 B
    PRIMARY KEY (obstacle_id, point_order)
);

Итого: ≈ 28 B

---

## 2.10 Visual Logs

CREATE TABLE visual_logs (
    id UUID PRIMARY KEY,               -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),   -- 16 B
    x INT,                             -- 4 B
    y INT,                             -- 4 B
    description VARCHAR(256),          -- ~256 B
    created_at TIMESTAMP               -- 8 B
);

Итого: ≈ 320 B

---

## 2.11 Photos

CREATE TABLE photos (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),   -- 16 B
    image BYTEA,                      -- ~1,048,576 B
    description VARCHAR(256),        -- ~256 B
    created_at TIMESTAMP             -- 8 B
);

Итого: ≈ 1,048,888 B

---



# 3. Оценка объема данных


## Обозначения

- **T** — количество track-точек (ключевая переменная)
- **M** — количество задач (missions)
- **R** — количество роботов
- **G** — количество групп
- **E** — количество событий
- **P** — количество фотографий
- **L** — количество visual_logs
- **TR** — количество записей в task_robots
- **TP** — количество точек маршрутов (task_routes)
- **OP** — количество точек препятствий (obstacle_points)
- **O** — количество препятствий (фиксировано: 100)

---

## Размер одной записи

| Таблица | Размер |
|--------|--------|
| robots | 860 B |
| groups | 688 B |
| tracks | 80 B |
| events | 356 B |
| tasks | 288 B |
| task_robots | 64 B |
| task_routes | 28 B |
| obstacles | 169 B |
| obstacle_points | 28 B |
| visual_logs | 320 B |
| photos (с изображением) | 1,048,888 B |

---

## Связи и зависимости

Допущения (аналогично нереляционной модели):

- 1 миссия = **250 track-точек**
- 1 миссия = **1 группа**
- 1 группа = **10 роботов**
- 1 миссия = **50 событий**
- 1 миссия = **10 фото**
- 1 миссия = **10 visual_logs**
- 1 миссия = **10 записей task_robots**
- 1 миссия = **250 точек маршрута**
- 1 препятствие = **20 точек**


### Выражаем через T

\[
M = \frac{T}{250}
\]

\[
G = M = \frac{T}{250}
\]

\[
R = 10G = \frac{T}{25}
\]

\[
E = 50M = \frac{T}{5}
\]

\[
P = 10M = \frac{T}{25}
\]

\[
L = 10M = \frac{T}{25}
\]

\[
TR = 10M = \frac{T}{25}
\]

\[
TP = 250M = T
\]

\[
OP = 20O = 2000 \quad (константа)
\]

---

## Общая формула объема

\[
S =
860R +
688G +
80T +
356E +
288M +
64TR +
28TP +
169O +
28OP +
320L +
1{,}048{,}888P
\]

**Подставим зависимости**

\[
S =
860\frac{T}{25} + 688\frac{T}{250} + 80T + 356\frac{T}{5} + 288\frac{T}{250} + 64\frac{T}{25} + 28T + 169 \cdot 100 + 28 \cdot 2000 + 320\frac{T}{25} + 1{,}048{,}888\frac{T}{25}
\]

**Упростим коэффициенты**


- \(860 / 25 = 34.4\)
- \(688 / 250 = 2.752\)
- \(356 / 5 = 71.2\)
- \(288 / 250 = 1.152\)
- \(64 / 25 = 2.56\)
- \(320 / 25 = 12.8\)
- \(1{,}048{,}888 / 25 = 41{,}955.52\)

**Константа**

\(169 \cdot 100 = 16{,}900\)
\(28 \cdot 2000 = 56{,}000\)

\[
\text{Итого константа} = 72{,}900
\]


**Итоговая формула**

\[
S(T) =
(34.4 + 2.752 + 80 + 71.2 + 1.152 + 2.56 + 28 + 12.8 + 41955)T + 72{,}900
\]


\[
S(T) = 42278.328T + 72{,}900
\]

**Где**:
**Фото** = 41955T
**Остальные данные** = 232.868T

---
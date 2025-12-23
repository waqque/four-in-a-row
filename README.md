# four-in-a-row

## 1. Общая архитектура программы

Программа реализует полную игровую логику **Connect Four** (6×7 доска) с ИИ на основе **минимиакс-алгоритма с альфа-бета отсечением**. 

```python
ROWS = 6
COLS = 7
# Игрок 1 = крестики (человек), Игрок 2 = нолики (компьютер)
```

**Основной поток выполнения:**
```
create_board() → play_game() → [игрок | alpha_beta()] → check_win()
```

***

## 2. Базовые игровые функции

### 2.1. Инициализация и валидация ходов

```python
def create_board():
    return np.zeros((ROWS, COLS), dtype=int)  # 0=пусто, 1=игрок, 2=компьютер

def is_valid_move(board, col):
    return board[0][col] == 0  # Верхняя строка свободна?

def get_next_open_row(board, col):
    for r in range(ROWS-1, -1, -1):  # Снизу вверх
        if board[r][col] == 0:
            return r
    return -1
```

**Логика:** Фишки "падают" вниз по гравитации. Проверяем столбец сверху вниз.

### 2.2. Выполнение хода

```python
def make_move(board, col, player):
    row = get_next_open_row(board, col)
    board[row][col] = player  # Ставим фишку
```

**Копирование доски** происходит в `alpha_beta`:
```python
b_copy = board.copy()  # numpy копия для симуляции
```

***

## 3. Логика определения победы

### 3.1. Проверка четырех в ряд

```python
def check_win(board, player):
    # Горизонталь: все 4 подряд в строке
    for r in range(ROWS):
        for c in range(COLS-3):  # 0,1,2,3 | 1,2,3,4 | 2,3,4,5 | 3,4,5,6
            if all(board[r][c+i] == player for i in range(4)):
                return True
    
    # Вертикаль: все 4 подряд в столбце
    for r in range(ROWS-3):  # Только первые 3 строки
        for c in range(COLS):
            if all(board[r+i][c] == player for i in range(4)):
                return True
```

### 3.2. Диагонали

```python
# Диагональ / (снизу-лево → верх-право)
for r in range(ROWS-3):  # r=0,1,2
    for c in range(COLS-3):  # c=0,1,2,3
        if all(board[r+i][c+i] == player for i in range(4)):
            return True

# Диагональ \ (сверху-лево → низ-право)  
for r in range(3, ROWS):  # r=3,4,5
    for c in range(COLS-3):
        if all(board[r-i][c+i] == player for i in range(4)):
            return True
```

**Визуализация индексов для диагонали `\`:**
```
r=5: [5,0][4,1][3,2][2,3]  i=0,1,2,3
r=4: [4,0][3,1][2,2][1,3]
r=3: [3,0][2,1][1,2][0,3]
```

***

## 4. Эвристическая функция оценки

### 4.1. Оценка "окна" 4 клетки

```python
def evaluate_window(window, player):
    score = 0
    opp_player = 3 - player  # 1↔2
    
    # Собираем 4 в ряд = мгновенная победа
    if window.count(player) == 4:
        score += 100
    
    # 3 своих + 1 пустая = угроза победы
    elif window.count(player) == 3 and window.count(0) == 1:
        score += 5
    
    # 2 своих + 2 пустые = потенциал
    elif window.count(player) == 2 and window.count(0) == 2:
        score += 2
    
    # 3 противника + 1 пустая = нужно блокировать!
    if window.count(opp_player) == 3 and window.count(0) == 1:
        score -= 4  # Приоритет блокировки выше атаки
    
    return score
```

### 4.2. Полная оценка позиции

```python
def score_position(board, player):
    score = 0
    
    # Бонус за центр (COLS//2 = 3) - больше вариантов атак
    center_array = [int(board[r][COLS//2]) for r in range(ROWS)]
    score += center_array.count(player) * 3
    
    # Анализируем ВСЕ возможные окна 4 клетки
    # Горизонтальные, вертикальные, обе диагонали

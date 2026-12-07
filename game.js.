
// Получаем игровые элементы
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

const scoreElement = document.getElementById("score");
const bestElement = document.getElementById("best");
const levelElement = document.getElementById("level");

const overlay = document.getElementById("overlay");
const message = document.getElementById("message");
const messageText = document.getElementById("message-text");
const startBtn = document.getElementById("start-btn");

// Размер игрового поля
const COLS = 10;
const ROWS = 20;
const SIZE = 30;

// Цвета фигур
const colors = [
    null,
    "#00E5FF",
    "#4169E1",
    "#FF9800",
    "#FFEB3B",
    "#4CAF50",
    "#9C27B0",
    "#F44336"
];

// Формы фигур
const shapes = [
    [],
    [[1, 1, 1, 1]],
    [[2, 0, 0], [2, 2, 2]],
    [[0, 0, 3], [3, 3, 3]],
    [[4, 4], [4, 4]],
    [[0, 5, 5], [5, 5, 0]],
    [[0, 6, 0], [6, 6, 6]],
    [[7, 7, 0], [0, 7, 7]]
];

let board;
let piece;
let score = 0;
let level = 1;
let best = Number(localStorage.getItem("tetrisBest")) || 0;

let running = false;
let gameOver = false;
let paused = false;

let dropCounter = 0;
let lastTime = 0;
let animationId = null;

// Показываем рекорд
bestElement.textContent = best;

// Создаём пустое поле
function createBoard() {
    return Array.from(
        { length: ROWS },
        () => Array(COLS).fill(0)
    );
}

// Создаём новую фигуру
function createPiece() {
    const id = Math.floor(Math.random() * 7) + 1;
    const shape = shapes[id].map(row => [...row]);

    return {
        matrix: shape,
        x: Math.floor((COLS - shape[0].length) / 2),
        y: 0
    };
}

// Рисуем одну клетку
function drawCell(x, y, color) {
    ctx.fillStyle = color;
    ctx.fillRect(x * SIZE, y * SIZE, SIZE - 1, SIZE - 1);

    ctx.strokeStyle = "rgba(255,255,255,0.18)";
    ctx.strokeRect(x * SIZE, y * SIZE, SIZE - 1, SIZE - 1);
}

// Рисуем игровое поле
function draw() {
    ctx.fillStyle = "#080d1c";
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    for (let y = 0; y < ROWS; y++) {
        for (let x = 0; x < COLS; x++) {
            if (board[y][x]) {
                drawCell(x, y, colors[board[y][x]]);
            } else {
                ctx.strokeStyle = "#182139";
                ctx.strokeRect(
                    x * SIZE,
                    y * SIZE,
                    SIZE,
                    SIZE
                );
            }
        }
    }

    if (piece) {
        piece.matrix.forEach((row, y) => {
            row.forEach((value, x) => {
                if (value) {
                    drawCell(
                        piece.x + x,
                        piece.y + y,
                        colors[value]
                    );
                }
            });
        });
    }
}

// Проверяем столкновение фигуры
function collide() {
    for (let y = 0; y < piece.matrix.length; y++) {
        for (let x = 0; x < piece.matrix[y].length; x++) {
            if (!piece.matrix[y][x]) continue;

            const newX = piece.x + x;
            const newY = piece.y + y;

            if (
                newX < 0 ||
                newX >= COLS ||
                newY >= ROWS ||
                (newY >= 0 && board[newY][newX])
            ) {
                return true;
            }
        }
    }

    return false;
}

// Переносим фигуру на игровое поле
function merge() {
    piece.matrix.forEach((row, y) => {
        row.forEach((value, x) => {
            if (value) {
                const boardY = piece.y + y;

                if (boardY >= 0) {
                    board[boardY][piece.x + x] = value;
                }
            }
        });
    });
}

// Проверяем заполненные линии
function clearLines() {
    let cleared = 0;

    for (let y = ROWS - 1; y >= 0; y--) {
        if (board[y].every(cell => cell !== 0)) {
            board.splice(y, 1);
            board.unshift(Array(COLS).fill(0));
            cleared++;
            y++;
        }
    }

    const points = [0, 100, 300, 500, 800];
    score += points[cleared] * level;

    level = Math.floor(score / 1000) + 1;

    scoreElement.textContent = score;
    levelElement.textContent = level;

    // Сохраняем рекорд
    if (score > best) {
        best = score;
        localStorage.setItem("tetrisBest", best);
        bestElement.textContent = best;
    }
}

// Двигаем фигуру вниз
function drop() {
    piece.y++;

    if (collide()) {
        piece.y--;
        merge();
        clearLines();

        piece = createPiece();

        if (collide()) {
            endGame();
        }
    }

    dropCounter = 0;
}

// Движение в стороны
function move(direction) {
    if (!running || paused || gameOver) return;

    piece.x += direction;

    if (collide()) {
        piece.x -= direction;
    }

    draw();
}

// Поворачиваем фигуру
function rotate() {
    if (!running || paused || gameOver) return;

    const matrix = piece.matrix;

    const rotated = matrix[0].map((_, i) =>
        matrix.map(row => row[i]).reverse()
    );

    const oldMatrix = piece.matrix;
    piece.matrix = rotated;

    if (collide()) {
        piece.matrix = oldMatrix;
    }

    draw();
}

// Ускоряем падение
function softDrop() {
    if (!running || paused || gameOver) return;

    drop();
    score += 1;
    scoreElement.textContent = score;
    draw();
}

// Мгновенное падение
function hardDrop() {
    if (!running || paused || gameOver) return;

    while (!collide()) {
        piece.y++;
    }

    piece.y--;
    drop();
    draw();
}

// Главный игровой цикл
function update(time = 0) {
    if (!running || paused || gameOver) return;

    const delta = time - lastTime;
    lastTime = time;

    dropCounter += delta;

    const speed = Math.max(100, 800 - (level - 1) * 65);

    if (dropCounter > speed) {
        drop();
    }

    draw();

    if (running && !paused && !gameOver) {
        animationId = requestAnimationFrame(update);
    }
}

// Начинаем новую игру
function startGame() {
    if (animationId) {
        cancelAnimationFrame(animationId);
    }

    board = createBoard();
    piece = createPiece();

    score = 0;
    level = 1;

    running = true;
    gameOver = false;
    paused = false;

    dropCounter = 0;
    lastTime = 0;

    scoreElement.textContent = score;
    levelElement.textContent = level;

    overlay.classList.add("hidden");

    draw();

    animationId = requestAnimationFrame(update);
}

// Завершение игры
function endGame() {
    running = false;
    gameOver = true;

    if (animationId) {
        cancelAnimationFrame(animationId);
    }

    message.textContent = "ИГРА ОКОНЧЕНА";
    messageText.textContent = "Твой результат: " + score;
    startBtn.textContent = "Играть снова";

    overlay.classList.remove("hidden");
}

// Пауза
function togglePause() {
    if (!running || gameOver) return;

    paused = !paused;

    if (paused) {
        if (animationId) {
            cancelAnimationFrame(animationId);
        }

        message.textContent = "ПАУЗА";
        messageText.textContent = "Игра остановлена";
        startBtn.textContent = "Продолжить";

        overlay.classList.remove("hidden");
    } else {
        overlay.classList.add("hidden");
        lastTime = 0;
        animationId = requestAnimationFrame(update);
    }
}

// Управление клавиатурой
document.addEventListener("keydown", event => {
    if (event.key === "ArrowLeft") {
        event.preventDefault();
        move(-1);
    }

    if (event.key === "ArrowRight") {
        event.preventDefault();
        move(1);
    }

    if (event.key === "ArrowDown") {
        event.preventDefault();
        softDrop();
    }

    if (event.key === "ArrowUp") {
        event.preventDefault();
        rotate();
    }

    if (event.code === "Space") {
        event.preventDefault();
        togglePause();
    }
});

// Сенсорные кнопки
document.getElementById("left").addEventListener(
    "click", () => move(-1)
);

document.getElementById("right").addEventListener(
    "click", () => move(1)
);

document.getElementById("rotate").addEventListener(
    "click", rotate
);

document.getElementById("down").addEventListener(
    "click", softDrop
);

// Управление свайпами
let touchStartX = 0;
let touchStartY = 0;

canvas.addEventListener("touchstart", event => {
    const touch = event.touches[0];

    touchStartX = touch.clientX;
    touchStartY = touch.clientY;
}, { passive: true });

canvas.addEventListener("touchend", event => {
    if (!running || paused || gameOver) return;

    const touch = event.changedTouches[0];

    const dx = touch.clientX - touchStartX;
    const dy = touch.clientY - touchStartY;

    if (Math.abs(dx) > Math.abs(dy)) {
        if (Math.abs(dx) > 20) {
            move(dx > 0 ? 1 : -1);
        }
    } else if (dy > 25) {
        softDrop();
    } else if (dy < -25) {
        rotate();
    }
}, { passive: true });

// Кнопки запуска и перезапуска
startBtn.addEventListener("click", () => {
    if (paused && !gameOver) {
        togglePause();
    } else {
        startGame();
    }
});

document.getElementById("restart").addEventListener(
    "click",
    startGame
);

// Первоначальный экран
board = createBoard();
piece = null;
draw();

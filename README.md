<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Мини-CS</title>
<style>
  body { margin: 0; overflow: hidden; background: #222; color: white; }
  #gameCanvas { display: block; margin: 0 auto; background: #333; }
  #info { position: absolute; top: 10px; left: 10px; font-family: sans-serif; }
</style>
</head>
<body>
<div id="info">Убийства: <span id="score">0</span></div>
<canvas id="gameCanvas" width="400" height="600"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

let player = { x: 200, y: 550, w: 20, h: 20, speed: 5 };
let bullets = [];
let enemies = [];
let score = 0;

// Создаём врагов
for(let i=0;i<5;i++){
    enemies.push({ x: Math.random()*380, y: Math.random()*200, w:20, h:20 });
}

// Управление
let keys = {};
document.addEventListener('keydown', e=>keys[e.key]=true);
document.addEventListener('keyup', e=>keys[e.key]=false);
canvas.addEventListener('click', shoot);

function shoot(){
    bullets.push({ x: player.x+player.w/2, y: player.y, w:5, h:10 });
}

// Игровой цикл
function gameLoop(){
    // Движение игрока
    if(keys['a'] || keys['ArrowLeft']) player.x -= player.speed;
    if(keys['d'] || keys['ArrowRight']) player.x += player.speed;
    if(player.x<0) player.x=0;
    if(player.x>canvas.width-player.w) player.x = canvas.width-player.w;

    // Движение пуль
    bullets.forEach((b,i)=>{
        b.y -= 7;
        // Проверка на попадание
        enemies.forEach((e,j)=>{
            if(b.x < e.x+e.w && b.x+b.w > e.x && b.y < e.y+e.h && b.y+b.h > e.y){
                bullets.splice(i,1);
                enemies.splice(j,1);
                score++;
                document.getElementById("score").innerText = score;
            }
        });
        if(b.y<0) bullets.splice(i,1);
    });

    // Рендер
    ctx.fillStyle="#333"; ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle="blue"; ctx.fillRect(player.x, player.y, player.w, player.h);
    ctx.fillStyle="red";
    enemies.forEach(e=>ctx.fillRect(e.x, e.y, e.w, e.h));
    ctx.fillStyle="yellow";
    bullets.forEach(b=>ctx.fillRect(b.x, b.y, b.w, b.h));

    requestAnimationFrame(gameLoop);
}

gameLoop();
</script>
</body>
</html>

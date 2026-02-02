# Raj
Game for friends
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Human Jumping Game</title>
<style>
  body {
    margin: 0;
    background: white;
    text-align: center;
    font-family: Arial;
  }
  canvas {
    border: 2px solid black;
    margin-top: 10px;
  }
  button {
    font-size: 20px;
    padding: 10px 20px;
    margin: 10px;
  }
</style>
</head>
<body>

<h2>Human Jumping Game</h2>
<canvas id="game" width="1000" height="500"></canvas><br>
<button onclick="jump()">JUMP</button>
<button onmousedown="duck=true" onmouseup="duck=false">DOWN</button>
<button onclick="restart()">RESTART</button>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let ground = 420;
let human = { x: 150, y: ground-120, vy: 0, w: 40, h: 120 };
let rock = { x: 1000, y: ground-60, w: 60, h: 60 };
let gravity = 1;
let jumping = false;
let duck = false;
let score = 0;
let gameOver = false;

function drawHuman() {
  ctx.fillStyle = "black";
  if (duck) {
    ctx.beginPath();
    ctx.arc(human.x+20, human.y+30, 15, 0, Math.PI*2);
    ctx.fill();
    ctx.fillRect(human.x+10, human.y+45, 20, 40);
  } else {
    ctx.beginPath();
    ctx.arc(human.x+20, human.y+20, 15, 0, Math.PI*2);
    ctx.fill();
    ctx.fillRect(human.x+10, human.y+40, 20, 50);
    ctx.fillRect(human.x, human.y+90, 8, 30);
    ctx.fillRect(human.x+32, human.y+90, 8, 30);
  }
}

function drawRock() {
  ctx.fillRect(rock.x, rock.y, rock.w, rock.h);
}

function jump() {
  if (!jumping) {
    human.vy = -20;
    jumping = true;
  }
}

function restart() {
  rock.x = 1000;
  score = 0;
  gameOver = false;
}

function update() {
  if (gameOver) return;

  human.vy += gravity;
  human.y += human.vy;

  if (human.y >= ground-120) {
    human.y = ground-120;
    human.vy = 0;
    jumping = false;
  }

  rock.x -= 7;
  if (rock.x < -60) {
    rock.x = 1000;
    score++;
  }

  let hr = {
    x: human.x,
    y: duck ? human.y+40 : human.y,
    w: 40,
    h: duck ? 60 : 120
  };

  if (hr.x < rock.x+rock.w &&
      hr.x+hr.w > rock.x &&
      hr.y < rock.y+rock.h &&
      hr.y+hr.h > rock.y) {
    gameOver = true;
  }
}

function draw() {
  ctx.clearRect(0,0,1000,500);
  ctx.fillStyle = "black";
  ctx.fillRect(0, ground, 1000, 3);
  drawHuman();
  drawRock();
  ctx.fillText("Score: "+score, 850, 30);
  if (gameOver) ctx.fillText("GAME OVER", 450, 200);
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Human Jumping Game</title>
<style>
  body {
    margin: 0;
    background: white;
    text-align: center;
    font-family: Arial;
  }
  canvas {
    border: 2px solid black;
    margin-top: 10px;
  }
  button {
    font-size: 20px;
    padding: 10px 20px;
    margin: 10px;
  }
</style>
</head>
<body>

<h2>Human Jumping Game</h2>
<canvas id="game" width="1000" height="500"></canvas><br>
<button onclick="jump()">JUMP</button>
<button onmousedown="duck=true" onmouseup="duck=false">DOWN</button>
<button onclick="restart()">RESTART</button>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let ground = 420;
let human = { x: 150, y: ground-120, vy: 0, w: 40, h: 120 };
let rock = { x: 1000, y: ground-60, w: 60, h: 60 };
let gravity = 1;
let jumping = false;
let duck = false;
let score = 0;
let gameOver = false;

function drawHuman() {
  ctx.fillStyle = "black";
  if (duck) {
    ctx.beginPath();
    ctx.arc(human.x+20, human.y+30, 15, 0, Math.PI*2);
    ctx.fill();
    ctx.fillRect(human.x+10, human.y+45, 20, 40);
  } else {
    ctx.beginPath();
    ctx.arc(human.x+20, human.y+20, 15, 0, Math.PI*2);
    ctx.fill();
    ctx.fillRect(human.x+10, human.y+40, 20, 50);
    ctx.fillRect(human.x, human.y+90, 8, 30);
    ctx.fillRect(human.x+32, human.y+90, 8, 30);
  }
}

function drawRock() {
  ctx.fillRect(rock.x, rock.y, rock.w, rock.h);
}

function jump() {
  if (!jumping) {
    human.vy = -20;
    jumping = true;
  }
}

function restart() {
  rock.x = 1000;
  score = 0;
  gameOver = false;
}

function update() {
  if (gameOver) return;

  human.vy += gravity;
  human.y += human.vy;

  if (human.y >= ground-120) {
    human.y = ground-120;
    human.vy = 0;
    jumping = false;
  }

  rock.x -= 7;
  if (rock.x < -60) {
    rock.x = 1000;
    score++;
  }

  let hr = {
    x: human.x,
    y: duck ? human.y+40 : human.y,
    w: 40,
    h: duck ? 60 : 120
  };

  if (hr.x < rock.x+rock.w &&
      hr.x+hr.w > rock.x &&
      hr.y < rock.y+rock.h &&
      hr.y+hr.h > rock.y) {
    gameOver = true;
  }
}

function draw() {
  ctx.clearRect(0,0,1000,500);
  ctx.fillStyle = "black";
  ctx.fillRect(0, ground, 1000, 3);
  drawHuman();
  drawRock();
  ctx.fillText("Score: "+score, 850, 30);
  if (gameOver) ctx.fillText("GAME OVER", 450, 200);
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>

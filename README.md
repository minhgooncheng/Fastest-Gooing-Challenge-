<!DOCTYPE html>
<html>
<head>
  <title>Fastest G00ning Hand Challenge</title>
  <style>
    body { font-family: Arial; text-align: center; background: #111; color: #fff; }
    video { border: 2px solid white; margin-top: 10px; }
    button { padding: 10px 20px; font-size: 16px; }
  </style>
</head>
<body>

<h1>Fastest G00ning Hand Challenge</h1>

<input id="username" placeholder="Enter username">
<br><br>

<video id="webcam" width="400" height="300" autoplay></video>
<br>

<button onclick="startGame()">Start 20s Challenge</button>

<h2 id="timer">Time: 20</h2>
<h2 id="score">Score: 0</h2>

<h2>Leaderboard</h2>
<ul id="leaderboard"></ul>

<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>

<script>
let score = 0;
let time = 20;
let running = false;
let lastX = null;

const video = document.getElementById("webcam");

navigator.mediaDevices.getUserMedia({ video: true })
  .then(stream => video.srcObject = stream);

function startGame() {
  score = 0;
  time = 20;
  running = true;
  document.getElementById("score").innerText = "Score: 0";

  let timer = setInterval(() => {
    time--;
    document.getElementById("timer").innerText = "Time: " + time;

    if (time <= 0) {
      clearInterval(timer);
      running = false;
      saveScore();
    }
  }, 1000);
}

// Fake hand tracking movement detection (basic)
setInterval(() => {
  if (!running) return;

  let movement = Math.random() * 10;
  if (movement > 5) {
    score++;
    document.getElementById("score").innerText = "Score: " + score;
  }
}, 200);

function saveScore() {
  let name = document.getElementById("username").value || "Anonymous";
  let scores = JSON.parse(localStorage.getItem("scores") || "[]");

  scores.push({ name, score });
  scores.sort((a, b) => b.score - a.score);
  scores = scores.slice(0, 10);

  localStorage.setItem("scores", JSON.stringify(scores));
  displayLeaderboard();
}

function displayLeaderboard() {
  let scores = JSON.parse(localStorage.getItem("scores") || "[]");
  let list = document.getElementById("leaderboard");
  list.innerHTML = "";

  scores.forEach(s => {
    let li = document.createElement("li");
    li.innerText = s.name + " - " + s.score;
    list.appendChild(li);
  });
}

displayLeaderboard();
</script>

</body>
</html>

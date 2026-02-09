<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Chúc Tết</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #c70039;
  color: white;
  height: 100vh;
  overflow: hidden;
}

.page {
  display: none;
  height: 100vh;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  position: relative;
}

.page.active {
  display: flex;
}

button {
  margin-top: 25px;
  padding: 12px 30px;
  font-size: 16px;
  border: none;
  border-radius: 25px;
  cursor: pointer;
}

#countdown {
  font-size: 100px;
  font-weight: bold;
  z-index: 2;
}

/* ===== PHÁO HOA EMOJI ===== */
.fire {
  position: absolute;
  font-size: 20px;
  animation: fireUp 2s linear forwards;
  pointer-events: none;
}

@keyframes fireUp {
  from {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
  to {
    transform: translateY(-200px) scale(1.5);
    opacity: 0;
  }
}

/* ===== HEART ===== */
.heart {
  position: absolute;
  font-size: 24px;
  color: pink;
  animation: spin 4s linear infinite;
}

@keyframes spin {
  from {
    transform: rotate(0deg) translateX(120px) rotate(0deg);
  }
  to {
    transform: rotate(360deg) translateX(120px) rotate(-360deg);
  }
}
</style>
</head>

<body>

<!-- PAGE 1 -->
<div class="page active">
  <h1>🎆 Chúc Mừng Năm Mới 🎆</h1>
  <p>
    Năm mới đến rồi,<br>
    chúc mày thật nhiều niềm vui nha 🌸
  </p>
  <button onclick="next()">Tiếp 👉</button>
</div>

<!-- PAGE 2 -->
<div class="page" id="countPage">
  <h1>⏳ Chuẩn bị nha ⏳</h1>
  <div id="countdown">5</div>
</div>

<!-- PAGE 3 -->
<div class="page" id="heartPage">
  <h1>💖 Love Love 💖</h1>
  <p>Trái tim xoay vòng tùm lum tá lã nè 😆</p>
</div>

<!-- PAGE 4 -->
<div class="page">
  <h1>🎉 Chúc Tết 🎉</h1>
  <p>
    Chúc mày năm mới<br>
    Khỏe mạnh – Vui vẻ – Gặp nhiều điều tốt đẹp 😄
  </p>
  <p>👋 Bye bye nha</p>
</div>

<script>
let index = 0;
const pages = document.querySelectorAll('.page');

function show(i) {
  pages.forEach(p => p.classList.remove('active'));
  pages[i].classList.add('active');
  index = i;
}

function next() {
  show(index + 1);
  if (index === 1) startCountdown();
}

/* ===== COUNTDOWN + FIREWORK ===== */
function startCountdown() {
  let n = 5;
  const cd = document.getElementById('countdown');
  const page = document.getElementById('countPage');
  cd.textContent = n;

  const fireInterval = setInterval(() => {
    const fire = document.createElement('div');
    fire.className = 'fire';
    fire.textContent = '✨';
    fire.style.left = Math.random() * window.innerWidth + 'px';
    fire.style.bottom = '50px';
    page.appendChild(fire);
    setTimeout(() => fire.remove(), 2000);
  }, 300);

  const timer = setInterval(() => {
    n--;
    cd.textContent = n;
    if (n === 0) {
      clearInterval(timer);
      clearInterval(fireInterval);
      show(2);
      startHearts();
      setTimeout(() => show(3), 5000);
    }
  }, 1000);
}

/* ===== HEART ===== */
function startHearts() {
  const page = document.getElementById('heartPage');
  page.querySelectorAll('.heart').forEach(h => h.remove());

  for (let i = 0; i < 25; i++) {
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.textContent = '💖';
    heart.style.left = Math.random() * window.innerWidth + 'px';
    heart.style.top = Math.random() * window.innerHeight + 'px';
    heart.style.animationDuration = 2 + Math.random() * 4 + 's';
    page.appendChild(heart);
  }
}
</script>

</body>
</html>

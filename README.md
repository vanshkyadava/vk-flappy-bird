<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VK Flappy Bird</title>
<link rel="manifest" href="manifest.json">
<style>
  body { margin:0; background:#70c5ce; display:flex; justify-content:center; align-items:center; height:100vh; font-family: Arial, sans-serif;}
  canvas { border:2px solid #000; background:#70c5ce; }
  #scoreboard { position:absolute; top:20px; left:50%; transform:translateX(-50%); color:#fff; font-size:24px; font-weight:bold; }
  #installBtn { position:absolute; top:70px; left:50%; transform:translateX(-50%); padding:8px 16px; font-size:16px; display:none; }
</style>
</head>
<body>
<div id="scoreboard">Score: 0 | Best: 0</div>
<button id="installBtn">Install PWA</button>
<canvas id="gameCanvas" width="320" height="480"></canvas>
<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
const scoreboard = document.getElementById('scoreboard');
const installBtn = document.getElementById('installBtn');let bird = { x:50, y:240, w:30, h:30, dy:0 }; let gravity = 0.6; let jump = -10; let pipes = []; let frame = 0; let score = 0; let best = parseInt(localStorage.getItem('flappy_best')) || 0;

function resetGame(){ bird.y = 240; bird.dy=0; pipes=[]; frame=0; score=0; }

function drawBird(){ ctx.fillStyle='yellow'; ctx.fillRect(bird.x, bird.y, bird.w, bird.h); } function drawPipe(pipe){ ctx.fillStyle='green'; ctx.fillRect(pipe.x,0,pipe.w,pipe.top); ctx.fillRect(pipe.x,pipe.bottom,pipe.w,canvas.height-pipe.bottom); } function drawScore(){ scoreboard.textContent = Score: ${score} | Best: ${best}; }

function update(){ frame++; // Bird bird.dy += gravity; bird.y += bird.dy; if(bird.y+bird.h >= canvas.height || bird.y <=0){ resetGame(); }

// Pipes spawn if(frame%90==0){ let top = Math.random()*200+50; pipes.push({x:canvas.width, w:50, top:top, bottom:top+120}); }

// Pipes move & collision for(let i=pipes.length-1;i>=0;i--){ let p=pipes[i]; p.x-=2; if(bird.x < p.x+p.w && bird.x+bird.w > p.x && (bird.y < p.top || bird.y+bird.h > p.bottom)){ resetGame(); } if(p.x+p.w < bird.x && !p.scored){ score++; p.scored=true; if(score>best){ best=score; localStorage.setItem('flappy_best',best); } } if(p.x+p.w<0){ pipes.splice(i,1); } }

// Draw ctx.clearRect(0,0,canvas.width,canvas.height); drawBird(); pipes.forEach(drawPipe); drawScore(); requestAnimationFrame(update); }

canvas.addEventListener('click', ()=>{ bird.dy=jump; }); window.addEventListener('keydown',(e)=>{ if(e.code==='Space'){ bird.dy=jump; }}); update();

// PWA install let deferredPrompt; window.addEventListener('beforeinstallprompt',(e)=>{ e.preventDefault(); deferredPrompt=e; installBtn.style.display='block'; }); installBtn.addEventListener('click',async()=>{ if(deferredPrompt){ deferredPrompt.prompt(); const {outcome}=await deferredPrompt.userChoice; deferredPrompt=null; installBtn.style.display='none'; } }); </script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROCK PAPER SCISSORS</title>
<link href="https://fonts.googleapis.com/css2?family=Bangers&family=Nunito:wght@700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --orange: #FF6B00;
    --orange-light: #FF8C00;
    --orange-dark: #CC5500;
    --gold: #FFD700;
    --blue-dark: #0A1628;
    --blue-mid: #0D2347;
    --blue-light: #1A4A8A;
    --cream: #FFF8E7;
    --white: #FFFFFF;
    --green: #00C853;
    --red: #FF1744;
    --shadow: rgba(0,0,0,0.4);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    min-height: 100vh;
    background: radial-gradient(ellipse at 50% 35%, #1e6fd9 0%, #0e3a8a 35%, #071d4a 70%, #03102e 100%);
    font-family: 'Nunito', sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    position: relative;
  }

  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background: 
      radial-gradient(ellipse at 50% 20%, rgba(255,200,50,0.08) 0%, transparent 60%),
      repeating-linear-gradient(0deg, transparent, transparent 60px, rgba(255,255,255,0.015) 60px, rgba(255,255,255,0.015) 61px),
      repeating-linear-gradient(90deg, transparent, transparent 60px, rgba(255,255,255,0.015) 60px, rgba(255,255,255,0.015) 61px);
    pointer-events: none;
  }

  .stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    overflow: hidden;
  }
  .star {
    position: absolute;
    background: white;
    border-radius: 50%;
    animation: twinkle var(--d, 3s) var(--delay, 0s) infinite ease-in-out;
  }
  @keyframes twinkle {
    0%, 100% { opacity: 0.2; transform: scale(1); }
    50% { opacity: 0.9; transform: scale(1.5); }
  }

  .header-bar {
    position: fixed;
    top: 0; left: 0; right: 0;
    height: 52px;
    background: rgba(255,255,255,0.1);
    backdrop-filter: blur(8px);
    border-bottom: 2px solid rgba(255,255,255,0.15);
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 20px;
    z-index: 100;
  }
  .header-icon {
    width: 36px; height: 36px;
    border-radius: 8px;
    background: rgba(255,255,255,0.15);
    border: 2px solid rgba(255,255,255,0.25);
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
    font-size: 18px;
    transition: all 0.2s;
  }
  .header-icon:hover { background: rgba(255,255,255,0.25); transform: scale(1.05); }
  .header-icons-right { display: flex; gap: 8px; }
  .game-title-small {
    font-family: 'Bangers', cursive;
    color: var(--gold);
    font-size: 22px;
    letter-spacing: 2px;
    text-shadow: 2px 2px 0 rgba(0,0,0,0.5);
  }

  .game-container {
    width: min(480px, 96vw);
    background: var(--cream);
    border-radius: 28px;
    box-shadow: 0 0 0 4px rgba(255,255,255,0.2), 0 30px 80px rgba(0,0,0,0.6), inset 0 1px 0 rgba(255,255,255,0.8);
    padding: 24px 20px 24px;
    margin-top: 60px;
    position: relative;
    z-index: 10;
  }

  .title-section {
    text-align: center;
    margin-bottom: 16px;
  }
  .title-main {
    font-family: 'Bangers', cursive;
    font-size: clamp(32px, 8vw, 48px);
    letter-spacing: 4px;
    line-height: 1;
    color: var(--blue-dark);
    text-shadow: 3px 3px 0 rgba(255,107,0,0.5);
  }
  .title-sub {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 3px;
    color: var(--orange);
    text-transform: uppercase;
    margin-top: 2px;
  }

  .scoreboard {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    background: linear-gradient(135deg, var(--blue-dark), var(--blue-mid));
    border-radius: 16px;
    padding: 12px 20px;
    margin-bottom: 16px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.3), inset 0 1px 0 rgba(255,255,255,0.1);
    border: 2px solid rgba(255,255,255,0.1);
  }
  .score-side {
    text-align: center;
    flex: 1;
  }
  .score-label {
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 2px;
    color: rgba(255,255,255,0.6);
    text-transform: uppercase;
  }
  .score-value {
    font-family: 'Bangers', cursive;
    font-size: 36px;
    letter-spacing: 2px;
    line-height: 1;
    color: var(--white);
    text-shadow: 0 0 20px rgba(255,255,255,0.4);
  }
  .score-value.winning { color: var(--gold); text-shadow: 0 0 20px rgba(255,215,0,0.6); }
  .score-divider {
    font-family: 'Bangers', cursive;
    font-size: 32px;
    color: rgba(255,255,255,0.3);
    padding: 0 8px;
  }
  .score-dots {
    display: flex;
    gap: 5px;
    justify-content: center;
    margin-top: 4px;
  }
  .score-dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    background: rgba(255,255,255,0.2);
    border: 2px solid rgba(255,255,255,0.3);
    transition: all 0.3s;
  }
  .score-dot.filled { background: var(--gold); border-color: var(--gold); box-shadow: 0 0 8px var(--gold); }
  .score-dot.filled.red { background: var(--red); border-color: var(--red); box-shadow: 0 0 8px var(--red); }

  .battle-arena {
    display: flex;
    justify-content: space-around;
    align-items: flex-end;
    background: linear-gradient(180deg, #1a3a6e 0%, #0d2040 100%);
    border-radius: 20px;
    padding: 20px 10px 10px;
    margin-bottom: 16px;
    min-height: 160px;
    position: relative;
    overflow: hidden;
    box-shadow: inset 0 0 40px rgba(0,0,0,0.4);
    border: 2px solid rgba(255,255,255,0.08);
  }
  .battle-arena::before {
    content: '';
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 40px;
    background: linear-gradient(0deg, rgba(0,0,0,0.3), transparent);
  }
  .arena-glow {
    position: absolute;
    width: 200px; height: 200px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(30,111,217,0.3) 0%, transparent 70%);
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
  }

  .hand-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    z-index: 2;
    width: 130px;
  }
  .hand-label {
    font-size: 10px;
    font-weight: 900;
    letter-spacing: 2px;
    color: rgba(255,255,255,0.5);
    text-transform: uppercase;
  }
  .hand-emoji {
    font-size: 72px;
    line-height: 1;
    filter: drop-shadow(0 8px 16px rgba(0,0,0,0.5));
    transition: all 0.3s cubic-bezier(0.34,1.56,0.64,1);
    user-select: none;
    transform-origin: bottom center;
  }
  .hand-emoji.player-hand { transform: scaleX(-1); }
  .hand-emoji.shaking {
    animation: shake 0.4s ease-in-out infinite;
  }
  .hand-emoji.player-hand.shaking {
    animation: shake-player 0.4s ease-in-out infinite;
  }
  .hand-emoji.reveal {
    animation: revealHand 0.5s cubic-bezier(0.34,1.56,0.64,1);
  }
  @keyframes shake {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    25% { transform: translateY(-12px) rotate(-5deg); }
    75% { transform: translateY(-8px) rotate(5deg); }
  }
  @keyframes shake-player {
    0%, 100% { transform: scaleX(-1) translateY(0) rotate(0deg); }
    25% { transform: scaleX(-1) translateY(-12px) rotate(5deg); }
    75% { transform: scaleX(-1) translateY(-8px) rotate(-5deg); }
  }
  @keyframes revealHand {
    0% { transform: scaleX(-1) scale(0.5) translateY(20px); opacity: 0; }
    100% { transform: scaleX(-1) scale(1) translateY(0); opacity: 1; }
  }
  @keyframes revealHandRight {
    0% { transform: scale(0.5) translateY(20px); opacity: 0; }
    100% { transform: scale(1) translateY(0); opacity: 1; }
  }
  .hand-emoji.reveal-right {
    animation: revealHandRight 0.5s cubic-bezier(0.34,1.56,0.64,1);
  }

  .vs-area {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 3;
    min-width: 60px;
  }
  .vs-text {
    font-family: 'Bangers', cursive;
    font-size: 28px;
    color: rgba(255,255,255,0.4);
    letter-spacing: 2px;
  }
  .countdown-number {
    font-family: 'Bangers', cursive;
    font-size: 64px;
    color: var(--gold);
    text-shadow: 0 0 30px rgba(255,215,0,0.8), 3px 3px 0 rgba(0,0,0,0.5);
    line-height: 1;
    display: none;
    animation: countPop 0.5s cubic-bezier(0.34,1.56,0.64,1);
  }
  @keyframes countPop {
    0% { transform: scale(2); opacity: 0; }
    100% { transform: scale(1); opacity: 1; }
  }

  .round-result {
    text-align: center;
    min-height: 36px;
    margin-bottom: 12px;
  }
  .result-badge {
    display: inline-block;
    font-family: 'Bangers', cursive;
    font-size: 24px;
    letter-spacing: 3px;
    padding: 4px 20px;
    border-radius: 50px;
    opacity: 0;
    transform: scale(0.8);
    transition: all 0.4s cubic-bezier(0.34,1.56,0.64,1);
  }
  .result-badge.show { opacity: 1; transform: scale(1); }
  .result-badge.win { background: var(--green); color: white; box-shadow: 0 4px 20px rgba(0,200,83,0.5); }
  .result-badge.lose { background: var(--red); color: white; box-shadow: 0 4px 20px rgba(255,23,68,0.5); }
  .result-badge.tie { background: var(--gold); color: var(--blue-dark); box-shadow: 0 4px 20px rgba(255,215,0,0.5); }

  .choices {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin-bottom: 10px;
  }
  .choice-btn {
    flex: 1;
    max-width: 130px;
    aspect-ratio: 1;
    border: none;
    border-radius: 20px;
    background: linear-gradient(145deg, var(--orange-light), var(--orange-dark));
    box-shadow: 0 6px 0 #8B3A00, 0 8px 20px rgba(255,107,0,0.4), inset 0 1px 0 rgba(255,255,255,0.3);
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 4px;
    transition: all 0.15s;
    position: relative;
    overflow: hidden;
  }
  .choice-btn::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 50%;
    background: rgba(255,255,255,0.15);
    border-radius: 20px 20px 60% 60%;
    pointer-events: none;
  }
  .choice-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 9px 0 #8B3A00, 0 12px 25px rgba(255,107,0,0.5), inset 0 1px 0 rgba(255,255,255,0.3);
  }
  .choice-btn:active {
    transform: translateY(3px);
    box-shadow: 0 3px 0 #8B3A00, 0 5px 15px rgba(255,107,0,0.3), inset 0 1px 0 rgba(255,255,255,0.2);
  }
  .choice-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
    transform: none;
  }
  .choice-btn-emoji { font-size: 44px; line-height: 1; }
  .choice-btn-label {
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 1.5px;
    color: white;
    text-shadow: 1px 1px 0 rgba(0,0,0,0.4);
    text-transform: uppercase;
  }

  .game-over {
    display: none;
    position: absolute;
    inset: 0;
    background: rgba(7,29,74,0.95);
    border-radius: 28px;
    z-index: 50;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
    text-align: center;
    padding: 30px;
  }
  .game-over.show { display: flex; animation: fadeIn 0.4s ease; }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
  .gameover-emoji { font-size: 80px; animation: bounceIn 0.6s cubic-bezier(0.34,1.56,0.64,1); }
  @keyframes bounceIn {
    0% { transform: scale(0); } 100% { transform: scale(1); }
  }
  .gameover-title {
    font-family: 'Bangers', cursive;
    font-size: 48px;
    letter-spacing: 4px;
    line-height: 1;
  }
  .gameover-title.win { color: var(--gold); text-shadow: 0 0 30px rgba(255,215,0,0.7), 3px 3px 0 rgba(0,0,0,0.5); }
  .gameover-title.lose { color: var(--red); text-shadow: 0 0 30px rgba(255,23,68,0.5), 3px 3px 0 rgba(0,0,0,0.5); }
  .gameover-subtitle {
    font-size: 14px;
    font-weight: 700;
    color: rgba(255,255,255,0.7);
    letter-spacing: 1px;
  }
  .final-score {
    font-family: 'Bangers', cursive;
    font-size: 56px;
    color: white;
    text-shadow: 3px 3px 0 rgba(0,0,0,0.5);
  }
  .play-again-btn {
    background: linear-gradient(145deg, #FFD700, #FFA500);
    border: none;
    border-radius: 50px;
    padding: 14px 40px;
    font-family: 'Bangers', cursive;
    font-size: 26px;
    letter-spacing: 3px;
    color: var(--blue-dark);
    cursor: pointer;
    box-shadow: 0 6px 0 #B8860B, 0 8px 20px rgba(255,215,0,0.4);
    transition: all 0.15s;
  }
  .play-again-btn:hover { transform: translateY(-2px); box-shadow: 0 8px 0 #B8860B, 0 12px 25px rgba(255,215,0,0.5); }
  .play-again-btn:active { transform: translateY(3px); box-shadow: 0 3px 0 #B8860B; }

  .round-indicator {
    text-align: center;
    font-size: 11px;
    font-weight: 900;
    letter-spacing: 2px;
    color: rgba(100,100,150,0.7);
    text-transform: uppercase;
    margin-bottom: 6px;
  }

  .sound-on::after { content: '🔊'; }
  .sound-off::after { content: '🔇'; }
</style>
</head>
<body>

<div class="stars" id="stars"></div>

<div class="header-bar">
  <div class="header-icon" title="Language">🇺🇸</div>
  <span class="game-title-small">RPS BATTLE</span>
  <div class="header-icons-right">
    <div class="header-icon sound-on" id="soundToggle" title="Sound" onclick="toggleSound()"></div>
    <div class="header-icon" title="Menu" onclick="showMenu()">⏸️</div>
  </div>
</div>

<div class="game-container" id="gameContainer">

  <div class="title-section">
    <div class="title-main">ROCK PAPER SCISSORS</div>
    <div class="title-sub">Best of 3 · Choose your weapon</div>
  </div>

  <div class="scoreboard">
    <div class="score-side">
      <div class="score-label">You</div>
      <div class="score-value" id="playerScore">0</div>
      <div class="score-dots">
        <div class="score-dot" id="pd1"></div>
        <div class="score-dot" id="pd2"></div>
        <div class="score-dot" id="pd3"></div>
      </div>
    </div>
    <div class="score-divider">/</div>
    <div class="score-side">
      <div class="score-label">CPU</div>
      <div class="score-value" id="cpuScore">0</div>
      <div class="score-dots">
        <div class="score-dot" id="cd1"></div>
        <div class="score-dot" id="cd2"></div>
        <div class="score-dot" id="cd3"></div>
      </div>
    </div>
  </div>

  <div class="battle-arena">
    <div class="arena-glow"></div>
    <div class="hand-container">
      <div class="hand-label">You</div>
      <div class="hand-emoji player-hand" id="playerHand">✊</div>
    </div>
    <div class="vs-area">
      <div class="vs-text" id="vsText">VS</div>
      <div class="countdown-number" id="countdown">3</div>
    </div>
    <div class="hand-container">
      <div class="hand-label">CPU</div>
      <div class="hand-emoji" id="cpuHand">✊</div>
    </div>
  </div>

  <div class="round-result">
    <div class="result-badge" id="resultBadge">-</div>
  </div>

  <div class="round-indicator" id="roundIndicator">Pick your move!</div>

  <div class="choices">
    <button class="choice-btn" onclick="play('rock')" id="btnRock">
      <span class="choice-btn-emoji">✊</span>
      <span class="choice-btn-label">Rock</span>
    </button>
    <button class="choice-btn" onclick="play('paper')" id="btnPaper">
      <span class="choice-btn-emoji">✋</span>
      <span class="choice-btn-label">Paper</span>
    </button>
    <button class="choice-btn" onclick="play('scissors')" id="btnScissors">
      <span class="choice-btn-emoji">✌️</span>
      <span class="choice-btn-label">Scissors</span>
    </button>
  </div>

  <div class="game-over" id="gameOver">
    <div class="gameover-emoji" id="gameOverEmoji">🏆</div>
    <div class="gameover-title" id="gameOverTitle">YOU WIN!</div>
    <div class="gameover-subtitle" id="gameOverSubtitle">Champion of this match!</div>
    <div class="final-score" id="finalScore">3 - 0</div>
    <button class="play-again-btn" onclick="resetGame()">PLAY AGAIN</button>
  </div>

</div>

<script>
  const starsContainer = document.getElementById('stars');
  for (let i = 0; i < 60; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    const size = Math.random() * 3 + 1;
    s.style.cssText = `width:${size}px;height:${size}px;left:${Math.random()*100}%;top:${Math.random()*100}%;--d:${2+Math.random()*4}s;--delay:${Math.random()*4}s;`;
    starsContainer.appendChild(s);
  }

  const CHOICES = ['rock','paper','scissors'];
  const EMOJIS = { rock:'✊', paper:'✋', scissors:'✌️' };
  const WINS = { rock:'scissors', paper:'rock', scissors:'paper' };

  let playerScore = 0, cpuScore = 0, round = 1, playing = false, soundEnabled = true;
  let audioCtx;

  function getAudioCtx() {
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    return audioCtx;
  }
  function playTone(freq, dur, type='sine', vol=0.3) {
    if (!soundEnabled) return;
    try {
      const ctx = getAudioCtx();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain); gain.connect(ctx.destination);
      osc.type = type;
      osc.frequency.setValueAtTime(freq, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(freq*0.8, ctx.currentTime+dur);
      gain.gain.setValueAtTime(vol, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime+dur);
      osc.start(); osc.stop(ctx.currentTime+dur);
    } catch(e){}
  }
  function playSoundWin() { playTone(523,0.15); setTimeout(()=>playTone(659,0.15),150); setTimeout(()=>playTone(784,0.3),300); }
  function playSoundLose() { playTone(330,0.2,'sawtooth'); setTimeout(()=>playTone(220,0.3,'sawtooth'),200); }
  function playSoundTie() { playTone(440,0.2,'square',0.2); setTimeout(()=>playTone(440,0.2,'square',0.2),250); }
  function playSoundClick() { playTone(800,0.1,'sine',0.2); }
  function playSoundCount() { playTone(600,0.15,'sine',0.25); }

  function toggleSound() {
    soundEnabled = !soundEnabled;
    document.getElementById('soundToggle').className = 'header-icon ' + (soundEnabled ? 'sound-on' : 'sound-off');
  }
  function showMenu() { alert('Game paused! Click OK to resume.'); }

  function setButtonsDisabled(val) {
    ['btnRock','btnPaper','btnScissors'].forEach(id => document.getElementById(id).disabled = val);
  }

  function updateDots(who, score) {
    for (let i = 1; i <= 3; i++) {
      const dot = document.getElementById((who==='player'?'pd':'cd')+i);
      dot.className = 'score-dot' + (i <= score ? ' filled' + (who==='cpu'?' red':'') : '');
    }
  }

  async function play(choice) {
    if (playing) return;
    playing = true;
    playSoundClick();
    setButtonsDisabled(true);

    const cpuChoice = CHOICES[Math.floor(Math.random()*3)];
    const playerHand = document.getElementById('playerHand');
    const cpuHand = document.getElementById('cpuHand');
    const vsText = document.getElementById('vsText');
    const countdown = document.getElementById('countdown');
    const roundIndicator = document.getElementById('roundIndicator');

    playerHand.textContent = '✊';
    cpuHand.textContent = '✊';
    playerHand.classList.add('shaking');
    cpuHand.classList.add('shaking');
    vsText.style.display = 'none';
    countdown.style.display = 'block';
    roundIndicator.textContent = 'Get ready...';

    for (let n = 3; n >= 1; n--) {
      countdown.textContent = n;
      countdown.style.animation = 'none';
      void countdown.offsetWidth;
      countdown.style.animation = 'countPop 0.5s cubic-bezier(0.34,1.56,0.64,1)';
      playSoundCount();
      await sleep(700);
    }

    countdown.textContent = '🥊';
    countdown.style.animation = 'none';
    void countdown.offsetWidth;
    countdown.style.animation = 'countPop 0.3s ease';
    await sleep(300);

    playerHand.classList.remove('shaking');
    cpuHand.classList.remove('shaking');
    countdown.style.display = 'none';
    vsText.style.display = 'block';

    playerHand.textContent = EMOJIS[choice];
    cpuHand.textContent = EMOJIS[cpuChoice];
    playerHand.className = 'hand-emoji player-hand reveal';
    cpuHand.className = 'hand-emoji reveal-right';

    await sleep(600);

    const resultBadge = document.getElementById('resultBadge');
    let resultClass, text;

    if (choice === cpuChoice) {
      resultClass = 'tie'; text = "TIE! 🤝";
      playSoundTie();
    } else if (WINS[choice] === cpuChoice) {
      resultClass = 'win'; text = "YOU WIN! 🎉";
      playerScore++;
      document.getElementById('playerScore').textContent = playerScore;
      if (playerScore > 1) document.getElementById('playerScore').classList.add('winning');
      updateDots('player', playerScore);
      playSoundWin();
    } else {
      resultClass = 'lose'; text = "CPU WINS! 💀";
      cpuScore++;
      document.getElementById('cpuScore').textContent = cpuScore;
      if (cpuScore > 1) document.getElementById('cpuScore').classList.add('winning');
      updateDots('cpu', cpuScore);
      playSoundLose();
    }

    resultBadge.textContent = text;
    resultBadge.className = `result-badge ${resultClass} show`;
    roundIndicator.textContent = `Round ${round}: ${capitalize(choice)} vs ${capitalize(cpuChoice)}`;
    round++;

    await sleep(1000);

    if (playerScore >= 3 || cpuScore >= 3) {
      await sleep(500);
      showGameOver(playerScore >= 3);
    } else {
      playing = false;
      setButtonsDisabled(false);
    }
  }

  function showGameOver(playerWon) {
    const gameOver = document.getElementById('gameOver');
    document.getElementById('gameOverEmoji').textContent = playerWon ? '🏆' : '💥';
    document.getElementById('gameOverTitle').textContent = playerWon ? 'YOU WIN!' : 'CPU WINS!';
    document.getElementById('gameOverTitle').className = 'gameover-title ' + (playerWon ? 'win' : 'lose');
    document.getElementById('gameOverSubtitle').textContent = playerWon ? 'Unmatched! Champion of this match!' : 'The CPU reigns supreme!';
    document.getElementById('finalScore').textContent = `${playerScore} — ${cpuScore}`;
    gameOver.classList.add('show');
  }

  function resetGame() {
    playerScore = 0; cpuScore = 0; round = 1; playing = false;
    document.getElementById('playerScore').textContent = '0';
    document.getElementById('cpuScore').textContent = '0';
    document.getElementById('playerScore').classList.remove('winning');
    document.getElementById('cpuScore').classList.remove('winning');
    for (let i = 1; i <= 3; i++) {
      document.getElementById('pd'+i).className = 'score-dot';
      document.getElementById('cd'+i).className = 'score-dot';
    }
    document.getElementById('playerHand').textContent = '✊';
    document.getElementById('playerHand').className = 'hand-emoji player-hand';
    document.getElementById('cpuHand').textContent = '✊';
    document.getElementById('cpuHand').className = 'hand-emoji';
    document.getElementById('vsText').style.display = 'block';
    document.getElementById('countdown').style.display = 'none';
    document.getElementById('resultBadge').className = 'result-badge';
    document.getElementById('roundIndicator').textContent = 'Pick your move!';
    document.getElementById('gameOver').classList.remove('show');
    setButtonsDisabled(false);
  }

  function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }
  function capitalize(s) { return s.charAt(0).toUpperCase() + s.slice(1); }
</script>
</body>
</html>

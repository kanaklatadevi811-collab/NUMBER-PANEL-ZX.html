<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Colour Trading Panel</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        background: #0f172a;
        color: white;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
    }

    .panel {
        text-align: center;
    }

    h1 {
        font-size: 40px;
        margin-bottom: 10px;
    }

    #timer {
        font-size: 22px;
        margin-bottom: 10px;
        color: #facc15;
    }

    .box {
        border: 4px solid #22c55e;
        border-radius: 20px;
        padding: 40px;
        font-size: 80px;
        margin: 20px auto;
        width: 200px;
        height: 200px;
        display: flex;
        justify-content: center;
        align-items: center;
        transition: 0.3s;
    }

    .big { color: #22c55e; }
    .small { color: #ef4444; }

    button {
        padding: 15px 30px;
        font-size: 20px;
        border: none;
        border-radius: 10px;
        background: #2563eb;
        color: white;
        cursor: pointer;
    }

    button:disabled {
        background: gray;
        cursor: not-allowed;
    }

    .money {
        position: absolute;
        font-size: 60px;
        animation: fall 3s linear forwards;
    }

    @keyframes fall {
        0% { transform: translateY(-100px) rotate(0deg); opacity: 1; }
        100% { transform: translateY(500px) rotate(360deg); opacity: 0; }
    }

</style>
</head>
<body>

<div class="panel">
    <h1>ZX10R_TX</h1>

    <div id="timer">Next round in: 60s</div>

    <div id="numberBox" class="box">-</div>

    <div id="resultText"></div>

    <br>
    <button id="showBtn" onclick="generateNumber()">SHOW</button>
</div>

<script>
let countdown = 60;
let canClick = true;

function startTimer() {
    const timerDisplay = document.getElementById('timer');

    setInterval(() => {
        countdown--;
        timerDisplay.innerText = "Next round in: " + countdown + "s";

        if (countdown <= 0) {
            countdown = 60;
            canClick = true;
            document.getElementById('showBtn').disabled = false;
        }
    }, 1000);
}

function generateNumber() {
    if (!canClick) return;

    canClick = false;
    document.getElementById('showBtn').disabled = true;

    const num = Math.floor(Math.random() * 10);
    const box = document.getElementById('numberBox');
    const resultText = document.getElementById('resultText');

    box.innerText = num;

    if (num >= 5) {
        resultText.innerText = "BIG";
        box.classList.add('big');
        box.classList.remove('small');
    } else {
        resultText.innerText = "SMALL";
        box.classList.add('small');
        box.classList.remove('big');
    }

    createMoneyAnimation();
}

function createMoneyAnimation() {
    for (let i = 0; i < 20; i++) {
        const money = document.createElement('div');
        money.classList.add('money');
        money.innerText = '💸';
        money.style.left = Math.random() * window.innerWidth + 'px';
        money.style.top = '0px';
        document.body.appendChild(money);

        setTimeout(() => {
            money.remove();
        }, 3000);
    }
}

startTimer();
</script>

</body>
</html>

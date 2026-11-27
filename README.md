from pathlib import Path

html = r"""
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Gift of Roses</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    overflow: hidden;
    background: radial-gradient(circle, #321525, #100810);
    color: white;
    font-family: Georgia, serif;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.container {
    padding: 20px;
    z-index: 2;
}

h1 {
    font-size: 35px;
    color: #ffd6df;
    margin-bottom: 15px;
    text-shadow: 0 0 15px pink;
}

.message {
    font-size: 18px;
    color: #ffe8ed;
    margin-bottom: 35px;
    line-height: 1.7;
}

.garden {
    display: flex;
    justify-content: center;
    align-items: flex-end;
    gap: 18px;
    height: 250px;
}

.rose {
    font-size: 70px;
    display: inline-block;
    animation: bloom 2s ease-in-out infinite alternate;
    filter: drop-shadow(0 0 15px #ff477e);
}

.rose:nth-child(2) {
    font-size: 100px;
    animation-delay: 0.5s;
}

.rose:nth-child(3) {
    animation-delay: 1s;
}

@keyframes bloom {
    from {
        transform: scale(0.75) translateY(20px);
        opacity: 0.7;
    }
    to {
        transform: scale(1.1) translateY(-10px);
        opacity: 1;
    }
}

.petal {
    position: absolute;
    top: -30px;
    font-size: 22px;
    animation: fall linear infinite;
    opacity: 0.8;
}

@keyframes fall {
    from {
        transform: translateY(-10vh) rotate(0deg);
    }
    to {
        transform: translateY(110vh) rotate(360deg);
    }
}

button {
    margin-top: 20px;
    padding: 12px 25px;
    border: 1px solid pink;
    border-radius: 30px;
    background: #9b2855;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #d64175;
}

#extra {
    margin-top: 20px;
    color: #ffd3e0;
    font-size: 18px;
    display: none;
}
</style>
</head>

<body>

<div class="container">
    <h1>A Little Gift for You 🌹</h1>

    <p class="message">
        Some flowers don't need a special occasion.<br>
        These roses are simply a little reminder<br>
        that someone thought of you today.
    </p>

    <div class="garden">
        <span class="rose">🌹</span>
        <span class="rose">🌹</span>
        <span class="rose">🌹</span>
    </div>

    <button onclick="showMessage()">Open your little surprise 💌</button>

    <div id="extra">
        I couldn't send real roses,<br>
        so I made these little ones for you. 🌷
    </div>
</div>

<script>
function showMessage() {
    document.getElementById("extra").style.display = "block";
}

for (let i = 0; i < 25; i++) {
    let petal = document.createElement("div");
    petal.className = "petal";
    petal.innerHTML = "🌸";
    petal.style.left = Math.random() * 100 + "vw";
    petal.style.animationDuration = (5 + Math.random() * 8) + "s";
    petal.style.animationDelay = Math.random() * 5 + "s";
    document.body.appendChild(petal);
}
</script>

</body>
</html>
"""

Path("rose.html").write_text(html, encoding="utf-8")

print("Your rose webpage is ready! 🌹")
print("File created: rose.html")

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Love Airlines - Boarding Pass</title>

<style>
body {
    margin: 0;
    height: 100vh;
    overflow: hidden;
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(to bottom, #0b0f2a, #1a1f4b);
}

/* 🌙 Stars */
.star {
    position: absolute;
    width: 2px;
    height: 2px;
    background: white;
    border-radius: 50%;
    animation: twinkle 2s infinite alternate;
}

@keyframes twinkle {
    from {opacity: 0.2;}
    to {opacity: 1;}
}

/* ☁️ Clouds */
.cloud {
    position: absolute;
    top: 20%;
    width: 120px;
    height: 60px;
    background: white;
    border-radius: 50px;
    opacity: 0.3;
    animation: moveClouds 20s linear infinite;
}

.cloud::before,
.cloud::after {
    content: "";
    position: absolute;
    background: white;
    border-radius: 50%;
}

.cloud::before {
    width: 60px;
    height: 60px;
    top: -20px;
    left: 10px;
}

.cloud::after {
    width: 70px;
    height: 70px;
    top: -30px;
    left: 40px;
}

@keyframes moveClouds {
    from {left: -200px;}
    to {left: 110%;}
}

/* ✈️ Plane */
.plane {
    position: absolute;
    top: 30px;
    left: -100px;
    font-size: 40px;
    animation: fly 10s linear infinite;
    z-index: 5;
}

@keyframes fly {
    0% { left: -100px; transform: rotate(0deg);}
    50% { transform: rotate(5deg);}
    100% { left: 110%; transform: rotate(0deg);}
}

/* 💌 Boarding pass */
.pass {
    width: 360px;
    background: white;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 10px 25px rgba(0,0,0,0.5);
    animation: fadeIn 2s ease-in-out;
    z-index: 10;
}

.header {
    background: #ff4d6d;
    color: white;
    text-align: center;
    padding: 20px;
    font-size: 20px;
    font-weight: bold;
}

.photo {
    text-align: center;
    padding: 15px;
}

.photo img {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #ff4d6d;
}

.section {
    padding: 15px;
    border-bottom: 1px dashed #ddd;
}

.label {
    font-size: 12px;
    color: gray;
}

.value {
    font-size: 16px;
    font-weight: bold;
}

.barcode {
    text-align: center;
    padding: 20px;
    font-size: 18px;
    letter-spacing: 5px;
}

button {
    width: 100%;
    padding: 15px;
    border: none;
    background: #ff4d6d;
    color: white;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background: #e6004c;
}

@keyframes fadeIn {
    from {opacity: 0; transform: translateY(30px);}
    to {opacity: 1; transform: translateY(0);}
}
</style>
</head>

<body>

<!-- ✨ Stars -->
<script>
for (let i = 0; i < 80; i++) {
    let star = document.createElement("div");
    star.className = "star";
    star.style.top = Math.random() * 100 + "vh";
    star.style.left = Math.random() * 100 + "vw";
    star.style.animationDuration = (Math.random() * 3 + 1) + "s";
    document.body.appendChild(star);
}
</script>

<!-- ☁️ Clouds -->
<div class="cloud" style="top:20%; animation-duration:25s;"></div>
<div class="cloud" style="top:40%; animation-duration:30s;"></div>
<div class="cloud" style="top:60%; animation-duration:35s;"></div>

<!-- ✈️ Plane -->
<div class="plane">✈️</div>

<audio autoplay loop>
    <source src="love-music.mp3" type="audio/mpeg">
</audio>

<div class="pass">
    <div class="header">
        ✈️ LOVE AIRLINES ✈️<br>
        Boarding Pass
    </div>

    <div class="photo">
        <img src="her.jpg" alt="Hilmana Barbara">
    </div>

    <div class="section">
        <div class="label">Passenger</div>
        <div class="value">Hilmana Barbara ❤️</div>
    </div>

    <div class="section">
        <div class="label">From</div>
        <div class="value">Clinton Abanke</div>
    </div>

    <div class="section">
        <div class="label">To</div>
        <div class="value">Forever With You</div>
    </div>

    <div class="section">
        <div class="label">Flight</div>
        <div class="value">LOVE 143</div>
    </div>

    <div class="barcode">
        █ ▓ █ ▓ █ ▓ █ ▓
    </div>

    <button onclick="openLove()">
        Confirm Love Flight ❤️
    </button>
</div>

<script>
function openLove() {
    alert("Will you stay with me forever? ❤️");
}
</script>

</body>
</html>

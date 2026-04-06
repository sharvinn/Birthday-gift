![Sketch](Attachments/58DF222E-47BA-4317-8613-BD3D4AE90855.png)  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Happy Birthday 🎉</title>  
  
<style>  
    body {  
        margin: 0;  
        font-family: 'Segoe UI', sans-serif;  
        text-align: center;  
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);  
        overflow: hidden;  
        color: white;  
    }  
  
    .container {  
        position: relative;  
        top: 50%;  
        transform: translateY(-50%);  
        padding: 20px;  
    }  
  
    h1 {  
        font-size: 2.5rem;  
    }  
  
    p {  
        font-size: 1.2rem;  
    }  
  
    button {  
        padding: 12px 20px;  
        font-size: 1rem;  
        border: none;  
        border-radius: 25px;  
        background: #fff;  
        color: #ff6b81;  
        cursor: pointer;  
        margin-top: 20px;  
        transition: 0.3s;  
    }  
  
    button:hover {  
        background: #ff6b81;  
        color: white;  
    }  
  
    canvas {  
        position: fixed;  
        top: 0;  
        left: 0;  
        pointer-events: none;  
    }  
  
    @media (max-width: 600px) {  
        h1 {  
            font-size: 1.8rem;  
        }  
  
        p {  
            font-size: 1rem;  
        }  
    }  
</style>  
</head>  
  
<body>  
  
<canvas id="confetti"></canvas>  
  
<div class="container">  
    <h1>🎂 Happy Birthday! 🎉</h1>  
    <p>Wishing you a day filled with love, joy, and happiness!</p>  
    <button onclick="startConfetti()">Celebrate 🎊</button>  
</div>  
  
<script>  
const canvas = document.getElementById("confetti");  
const ctx = canvas.getContext("2d");  
  
canvas.width = window.innerWidth;  
canvas.height = window.innerHeight;  
  
let confetti = [];  
  
function randomColor() {  
    const colors = ["#ff0a54", "#ff477e", "#ff7096", "#ff85a1", "#fbb1bd", "#f9bec7"];  
    return colors[Math.floor(Math.random() * colors.length)];  
}  
  
function createConfetti() {  
    for (let i = 0; i < 150; i++) {  
        confetti.push({  
            x: Math.random() * canvas.width,  
            y: Math.random() * canvas.height - canvas.height,  
            r: Math.random() * 6 + 2,  
            d: Math.random() * 50,  
            color: randomColor(),  
            tilt: Math.floor(Math.random() * 10) - 10  
        });  
    }  
}  
  
function drawConfetti() {  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
    confetti.forEach((c, i) => {  
        ctx.beginPath();  
        ctx.fillStyle = c.color;  
        ctx.fillRect(c.x, c.y, c.r, c.r);  
    });  
  
    updateConfetti();  
}  
  
function updateConfetti() {  
    confetti.forEach((c) => {  
        c.y += Math.cos(c.d) + 2;  
        c.x += Math.sin(c.d);  
  
        if (c.y > canvas.height) {  
            c.y = -10;  
        }  
    });  
}  
  
function startConfetti() {  
    createConfetti();  
    setInterval(drawConfetti, 20);  
}  
  
window.addEventListener("resize", () => {  
    canvas.width = window.innerWidth;  
    canvas.height = window.innerHeight;  
});  
</script>  
  
</body>  
</html>  

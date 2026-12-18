EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Canvas Drawing App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="app">
    <h1>Canvas Drawing Studio</h1>
    <div class="toolbar">
      <button class="tool active" data-tool="brush">Brush</button>
      <button class="tool" data-tool="line">Line</button>
      <button class="tool" data-tool="circle">Circle</button>
      <button class="tool" data-tool="rectangle">Rectangle</button>
      <button class="tool" data-tool="eraser">Eraser</button>
      <label>Color <input id="color" type="color" value="#2563eb"></label>
      <label>Width <input id="width" type="range" min="1" max="30" value="4"></label>
      <button id="clear">Clear Canvas</button>
    </div>
    <canvas id="canvas" width="850" height="480"></canvas>
  </div>
  <script src="script.js"></script>
</body>
</html>

```
```
body {
  font-family: Arial, sans-serif;
  background: #eef2ff;
  display: flex;
  justify-content: center;
  padding: 20px;
  margin: 0;
}
.app { text-align: center; max-width: 880px; width: 100%; }
h1 { margin: 0 0 12px; color: #1e293b; }
.toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 8px;
  background: #fff;
  padding: 10px;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  margin-bottom: 12px;
}
button {
  padding: 7px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  background: #f8fafc;
  cursor: pointer;
  font-weight: 600;
}
button.active { background: #2563eb; color: #fff; border-color: #2563eb; }
#clear { background: #fee2e2; color: #b91c1c; border-color: #fecaca; }
label { font-size: 14px; font-weight: 600; display: flex; align-items: center; gap: 4px; }
canvas {
  width: 100%;
  background: #fff;
  border: 2px solid #cbd5e1;
  border-radius: 10px;
  cursor: crosshair;
  touch-action: none;
}
```
```
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");
const color = document.getElementById("color");
const width = document.getElementById("width");
let tool = "brush", drawing = false, startX = 0, startY = 0, snap = null;

function clearCanvas() {
  ctx.fillStyle = "#fff";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
}
clearCanvas();

function pos(e) {
  const r = canvas.getBoundingClientRect();
  return [(e.clientX - r.left) * (canvas.width / r.width), (e.clientY - r.top) * (canvas.height / r.height)];
}

document.querySelectorAll(".tool").forEach((btn) => {
  btn.onclick = () => {
    document.querySelector(".tool.active").classList.remove("active");
    btn.classList.add("active");
    tool = btn.dataset.tool;
  };
});

document.getElementById("clear").onclick = clearCanvas;

canvas.onpointerdown = (e) => {
  drawing = true;
  [startX, startY] = pos(e);
  ctx.lineWidth = width.value;
  ctx.lineCap = "round";
  ctx.strokeStyle = tool === "eraser" ? "#fff" : color.value;
  if (tool === "brush" || tool === "eraser") {
    ctx.beginPath();
    ctx.moveTo(startX, startY);
  } else snap = ctx.getImageData(0, 0, canvas.width, canvas.height);
};

canvas.onpointermove = (e) => {
  if (!drawing) return;
  const [x, y] = pos(e);
  if (tool === "brush" || tool === "eraser") {
    ctx.lineTo(x, y);
    ctx.stroke();
    return;
  }
  ctx.putImageData(snap, 0, 0);
  ctx.beginPath();
  if (tool === "line") { ctx.moveTo(startX, startY); ctx.lineTo(x, y); }
  else if (tool === "rectangle") ctx.rect(startX, startY, x - startX, y - startY);
  else if (tool === "circle") ctx.arc(startX, startY, Math.hypot(x - startX, y - startY), 0, Math.PI * 2);
  ctx.stroke();
};

canvas.onpointerup = canvas.onpointerleave = () => { drawing = false; };
```


OUTPUT
<img width="1024" height="640" alt="735625295-8a82d17c-25d6-4a38-b149-d27382c8916e" src="https://github.com/user-attachments/assets/87d12ed7-5c07-484e-9112-149bf114ba82" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.

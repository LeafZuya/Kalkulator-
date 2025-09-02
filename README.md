# Kalkulator-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Kalkulator LeafZuya</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      background: linear-gradient(135deg, #00994d, #0077b6); /* hijau tebal + biru laut */
      overflow: hidden;
      position: relative;
    }

    .calculator {
      background: rgba(255, 255, 255, 0.95);
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
      text-align: center;
      z-index: 10;
    }

    .calculator h1 {
      margin-bottom: 15px;
      font-size: 24px;
      color: #005f3f;
      text-shadow: 1px 1px 3px #00ffaa;
    }

    input[type="text"] {
      width: 240px;
      height: 50px;
      font-size: 20px;
      text-align: right;
      margin-bottom: 15px;
      border: 2px solid #00796b;
      border-radius: 10px;
      padding: 5px;
      background: #eafff5;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 60px);
      gap: 10px;
      justify-content: center;
    }

    button {
      height: 50px;
      font-size: 20px;
      border: none;
      border-radius: 10px;
      background: linear-gradient(135deg, #00cc66, #0096c7);
      color: white;
      cursor: pointer;
      transition: transform 0.1s, box-shadow 0.2s;
    }

    button:hover {
      transform: scale(1.1);
      box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    }

    /* Emoji melayang */
    .floating {
      position: absolute;
      font-size: 40px;
      opacity: 0.7;
      animation: float 10s linear infinite;
      z-index: 1;
    }

    @keyframes float {
      from { transform: translateY(100vh) rotate(0deg); opacity: 0; }
      25% { opacity: 0.7; }
      to { transform: translateY(-120vh) rotate(360deg); opacity: 0; }
    }
  </style>
</head>
<body>
  <!-- Kalkulator -->
  <div class="calculator">
    <h1>🧮 Kalkulator LeafZuya 🌱❄️</h1>
    <input type="text" id="display" disabled>
    <div class="buttons">
      <button onclick="clearDisplay()">C</button>
      <button onclick="append('/')">÷</button>
      <button onclick="append('*')">×</button>
      <button onclick="del()">⌫</button>
      
      <button onclick="append('7')">7</button>
      <button onclick="append('8')">8</button>
      <button onclick="append('9')">9</button>
      <button onclick="append('-')">−</button>
      
      <button onclick="append('4')">4</button>
      <button onclick="append('5')">5</button>
      <button onclick="append('6')">6</button>
      <button onclick="append('+')">+</button>
      
      <button onclick="append('1')">1</button>
      <button onclick="append('2')">2</button>
      <button onclick="append('3')">3</button>
      <button onclick="calculate()">=</button>
      
      <button onclick="append('0')" style="grid-column: span 2;">0</button>
      <button onclick="append('.')">.</button>
    </div>
  </div>

  <!-- Emoji melayang di background -->
  <div class="floating" style="left:10%;">🌱</div>
  <div class="floating" style="left:25%; animation-delay:2s;">❄️</div>
  <div class="floating" style="left:40%; animation-delay:4s;">7️⃣</div>
  <div class="floating" style="left:60%; animation-delay:6s;">🍃</div>
  <div class="floating" style="left:75%; animation-delay:8s;">🔢</div>
  <div class="floating" style="left:85%; animation-delay:10s;">❄️</div>

  <script>
    const display = document.getElementById("display");

    function append(value) {
      display.value += value;
    }

    function clearDisplay() {
      display.value = "";
    }

    function del() {
      display.value = display.value.slice(0, -1);
    }

    function calculate() {
      try {
        display.value = eval(display.value);
      } catch {
        display.value = "Error";
      }
    }
  </script>
</body>
</html>

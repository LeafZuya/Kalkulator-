
body>
</html><!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LeafZuya Kalkulator Scientific</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #00b09b, #96c93d);
            color: white;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            width: 100%;
            max-width: 500px;
        }
        
        .header {
            text-align: center;
            margin-bottom: 20px;
        }
        
        .title {
            font-size: 2.5rem;
            font-weight: bold;
            background: linear-gradient(45deg, #00ff88, #00ccff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 5px;
        }
        
        .subtitle {
            font-size: 1rem;
            color: #e0f7fa;
            margin-bottom: 15px;
        }
        
        .calculator {
            background: rgba(0, 20, 40, 0.9);
            border-radius: 20px;
            padding: 20px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
            border: 2px solid rgba(0, 255, 255, 0.3);
        }
        
        .display {
            background: rgba(0, 40, 60, 0.9);
            border-radius: 15px;
            padding: 15px;
            margin-bottom: 15px;
            text-align: right;
            border: 2px solid rgba(0, 255, 255, 0.3);
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.5);
        }
        
        .previous-operand {
            font-size: 1rem;
            color: #80deea;
            min-height: 1.2rem;
            margin-bottom: 5px;
            opacity: 0.8;
        }
        
        .current-operand {
            font-size: 2rem;
            color: #00e676;
            font-weight: bold;
            min-height: 2.5rem;
            word-wrap: break-word;
            overflow-wrap: break-word;
        }
        
        .mode-toggle {
            display: flex;
            justify-content: center;
            margin-bottom: 15px;
            gap: 10px;
        }
        
        .mode-btn {
            background: rgba(0, 100, 150, 0.5);
            border: 1px solid rgba(0, 255, 255, 0.3);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.2s ease;
        }
        
        .mode-btn.active {
            background: linear-gradient(145deg, #0277bd, #01579b);
            border-color: #00e5ff;
        }
        
        .buttons-container {
            display: flex;
            gap: 10px;
        }
        
        .basic-buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 8px;
            flex: 2;
        }
        
        .scientific-buttons {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
            flex: 1;
        }
        
        button {
            background: linear-gradient(145deg, #00695c, #004d40);
            border: none;
            border-radius: 10px;
            color: white;
            font-size: 1rem;
            font-weight: bold;
            padding: 12px 5px;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3);
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.4);
            background: linear-gradient(145deg, #00897b, #00695c);
        }
        
        button:active {
            transform: translateY(1px);
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
        }
        
        .operator {
            background: linear-gradient(145deg, #0277bd, #01579b);
        }
        
        .operator:hover {
            background: linear-gradient(145deg, #0288d1, #0277bd);
        }
        
        .scientific {
            background: linear-gradient(145deg, #7b1fa2, #4a148c);
            font-size: 0.85rem;
        }
        
        .scientific:hover {
            background: linear-gradient(145deg, #8e24aa, #6a1b9a);
        }
        
        .equals {
            background: linear-gradient(145deg, #00c853, #00e676);
        }
        
        .equals:hover {
            background: linear-gradient(145deg, #00e676, #00c853);
        }
        
        .clear {
            background: linear-gradient(145deg, #d32f2f, #b71c1c);
        }
        
        .clear:hover {
            background: linear-gradient(145deg, #f44336, #d32f2f);
        }
        
        .zero {
            grid-column: span 2;
        }
        
        .decoration {
            text-align: center;
            margin: 15px 0;
            font-size: 1.5rem;
            opacity: 0.8;
        }
        
        .footer {
            text-align: center;
            margin-top: 20px;
            color: #80deea;
            font-size: 0.8rem;
            opacity: 0.8;
        }
        
        .scientific-panel {
            display: none;
        }
        
        .scientific-panel.active {
            display: flex;
        }
        
        @media (max-width: 480px) {
            .title {
                font-size: 2rem;
            }
            
            .buttons-container {
                flex-direction: column;
            }
            
            .basic-buttons {
                grid-template-columns: repeat(4, 1fr);
            }
            
            .scientific-buttons {
                grid-template-columns: repeat(4, 1fr);
            }
            
            button {
                padding: 10px 5px;
                font-size: 0.9rem;
            }
            
            .current-operand {
                font-size: 1.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="title">LeafZuya Kalkulator</h1>
            <p class="subtitle">Kalkulator Scientific Modern</p>
        </div>
        
        <div class="decoration">
            🌿 💧 √ x² π 🌊
        </div>
        
        <div class="calculator">
            <div class="mode-toggle">
                <button class="mode-btn active" data-mode="basic">Basic</button>
                <button class="mode-btn" data-mode="scientific">Scientific</button>
            </div>
            
            <div class="display">
                <div class="previous-operand" id="previous-operand"></div>
                <div class="current-operand" id="current-operand">0</div>
            </div>
            
            <!-- Panel Basic -->
            <div class="buttons-container basic-panel active">
                <div class="basic-buttons">
                    <button class="clear" data-action="clear">C</button>
                    <button class="operator" data-action="delete">DEL</button>
                    <button class="operator" data-operation="÷">÷</button>
                    <button class="operator" data-operation="×">×</button>
                    
                    <button data-number="7">7</button>
                    <button data-number="8">8</button>
                    <button data-number="9">9</button>
                    <button class="operator" data-operation="-">-</button>
                    
                    <button data-number="4">4</button>
                    <button data-number="5">5</button>
                    <button data-number="6">6</button>
                    <button class="operator" data-operation="+">+</button>
                    
                    <button data-number="1">1</button>
                    <button data-number="2">2</button>
                    <button data-number="3">3</button>
                    <button class="equals" data-action="calculate">=</button>
                    
                    <button class="zero" data-number="0">0</button>
                    <button data-number=".">.</button>
                    <button class="scientific" data-operation="%">%</button>
                </div>
                
                <div class="scientific-buttons">
                    <button class="scientific" data-operation="√">√</button>
                    <button class="scientific" data-operation="x²">x²</button>
                    <button class="scientific" data-operation="x³">x³</button>
                    <button class="scientific" data-operation="1/x">1/x</button>
                    <button class="scientific" data-operation="±">±</button>
                </div>
            </div>
            
            <!-- Panel Scientific -->
            <div class="buttons-container scientific-panel">
                <div class="basic-buttons">
                    <button class="clear" data-action="clear">C</button>
                    <button class="operator" data-action="delete">DEL</button>
                    <button class="operator" data-operation="÷">÷</button>
                    <button class="operator" data-operation="×">×</button>
                    
                    <button data-number="7">7</button>
                    <button data-number="8">8</button>
                    <button data-number="9">9</button>
                    <button class="operator" data-operation="-">-</button>
                    
                    <button data-number="4">4</button>
                    <button data-number="5">5</button>
                    <button data-number="6">6</button>
                    <button class="operator" data-operation="+">+</button>
                    
                    <button data-number="1">1</button>
                    <button data-number="2">2</button>
                    <button data-number="3">3</button>
                    <button class="equals" data-action="calculate">=</button>
                    
                    <button class="zero" data-number="0">0</button>
                    <button data-number=".">.</button>
                    <button class="scientific" data-operation="%">%</button>
                </div>
                
                <div class="scientific-buttons">
                    <button class="scientific" data-operation="√">√</button>
                    <button class="scientific" data-operation="x²">x²</button>
                    <button class="scientific" data-operation="x³">x³</button>
                    <button class="scientific" data-operation="1/x">1/x</button>
                    <button class="scientific" data-operation="±">±</button>
                    
                    <button class="scientific" data-operation="sin">sin</button>
                    <button class="scientific" data-operation="cos">cos</button>
                    <button class="scientific" data-operation="tan">tan</button>
                    <button class="scientific" data-operation="log">log</button>
                    <button class="scientific" data-operation="ln">ln</button>
                    
                    <button class="scientific" data-operation="π">π</button>
                    <button class="scientific" data-operation="e">e</button>
                    <button class="scientific" data-operation="x!">x!</button>
                    <button class="scientific" data-operation="x^y">x^y</button>
                    <button class="scientific" data-operation="10^x">10^x</button>
                </div>
            </div>
        </div>
        
        <div class="footer">
            © 2024 LeafZuya Kalkulator Scientific | Layout Terorganisir
        </div>
    </div>

    <script>
        class ScientificCalculator {
            constructor(previousOperandElement, currentOperandElement) {
                this.previousOperandElement = previousOperandElement;
                this.currentOperandElement = currentOperandElement;
                this.clear();
                this.memory = 0;
            }
            
            clear() {
                this.currentOperand = '0';
                this.previousOperand = '';
                this.operation = undefined;
                this.shouldResetScreen = false;
                this.waitingForSecondOperand = false;
            }
            
            delete() {
                if (this.currentOperand === '0') return;
                if (this.currentOperand.length === 1) {
                    this.currentOperand = '0';
                } else {
                    this.currentOperand = this.currentOperand.slice(0, -1);
                }
            }
            
            appendNumber(number) {
                if (this.shouldResetScreen) {
                    this.currentOperand = '0';
                    this.shouldResetScreen = false;
                }
                
                if (number === '.' && this.currentOperand.includes('.')) return;
                if (this.currentOperand === '0' && number !== '.') {
                    this.currentOperand = number;
                } else {
                    this.currentOperand += number;
                }
                this.waitingForSecondOperand = false;
            }
            
            chooseOperation(operation) {
                if (this.currentOperand === '0' && !this.isScientificOperation(operation)) return;
                
                // Handle scientific operations (single operand)
                if (this.isScientificOperation(operation)) {
                    this.performScientificOperation(operation);
                    return;
                }
                
                // Handle basic binary operations
                if (this.previousOperand !== '' && !this.waitingForSecondOperand) {
                    this.calculate();
                }
                
                this.operation = operation;
                this.previousOperand = this.currentOperand;
                this.currentOperand = '0';
                this.waitingForSecondOperand = true;
            }
            
            isScientificOperation(operation) {
                const scientificOps = ['√', 'x²', 'x³', '1/x', '%', '±', 'sin', 'cos', 'tan', 'log', 'ln', 'π', 'e', 'x!', 'x^y', '10^x'];
                return scientificOps.includes(operation);
            }
            
            performScientificOperation(operation) {
                const current = parseFloat(this.currentOperand);
                
                if (isNaN(current) && !['π', 'e'].includes(operation)) return;
                
                let result;
                
                switch (operation) {
                    case '√':
                        if (current < 0) {
                            alert("Tidak bisa menghitung akar bilangan negatif!");
                            return;
                        }
                        result = Math.sqrt(current);
                        break;
                    case 'x²':
                        result = Math.pow(current, 2);
                        break;
                    case 'x³':
                        result = Math.pow(current, 3);
                        break;
                    case '1/x':
                        if (current === 0) {
                            alert("Tidak bisa membagi dengan nol!");
                            return;
                        }
                        result = 1 / current;
                        break;
                    case '%':
                        result = current / 100;
                        break;
                    case '±':
                        result = -current;
                        break;
                    case 'sin':
                        result = Math.sin(current * Math.PI / 180);
                        break;
                    case 'cos':
                        result = Math.cos(current * Math.PI / 180);
                        break;
                    case 'tan':
                        result = Math.tan(current * Math.PI / 180);
                        break;
                    case 'log':
                        if (current <= 0) {
                            alert("Logaritma hanya untuk bilangan positif!");
                            return;
                        }
                        result = Math.log10(current);
                        break;
                    case 'ln':
                        if (current <= 0) {
                            alert("Logaritma natural hanya untuk bilangan positif!");
                            return;
                        }
                        result = Math.log(current);
                        break;
                    case 'π':
                        result = Math.PI;
                        break;
                    case 'e':
                        result = Math.E;
                        break;
                    case 'x!':
                        if (current < 0 || !Number.isInteger(current)) {
                            alert("Faktorial hanya untuk bilangan bulat positif!");
                            return;
                        }
                        result = this.factorial(current);
                        break;
                    case 'x^y':
                        this.operation = '^';
                        this.previousOperand = this.currentOperand;
                        this.currentOperand = '0';
                        this.waitingForSecondOperand = true;
                        return;
                    case '10^x':
                        result = Math.pow(10, current);
                        break;
                    default:
                        return;
                }
                
                this.currentOperand = this.formatResult(result);
                this.previousOperand = `${operation}(${this.getDisplayNumber(current)})`;
                this.shouldResetScreen = true;
            }
            
            factorial(n) {
                if (n === 0 || n === 1) return 1;
                let result = 1;
                for (let i = 2; i <= n; i++) {
                    result *= i;
                }
                return result;
            }
            
            formatResult(result) {
                // Handle very small numbers
                if (Math.abs(result) < 0.000001 && result !== 0) {
                    return result.toExponential(6);
                }
                // Handle very large numbers
                if (Math.abs(result) > 999999999) {
                    return result.toExponential(6);
                }
                // Round to avoid floating point precision issues
                return Math.round(result * 100000000) / 100000000;
            }
            
            calculate() {
                let computation;
                const prev = parseFloat(this.previousOperand);
                const current = parseFloat(this.currentOperand);
                
                if (isNaN(prev) || isNaN(current)) return;
                
                switch (this.operation) {
                    case '+':
                        computation = prev + current;
                        break;
                    case '-':
                        computation = prev - current;
                        break;
                    case '×':
                        computation = prev * current;
                        break;
                    case '÷':
                        if (current === 0) {
                            alert("Tidak bisa membagi dengan nol!");
                            return;
                        }
                        computation = prev / current;
                        break;
                    case '^':
                        computation = Math.pow(prev, current);
                        break;
                    default:
                        return;
                }
                
                this.currentOperand = this.formatResult(computation);
                this.operation = undefined;
                this.previousOperand = '';
                this.shouldResetScreen = true;
                this.waitingForSecondOperand = false;
            }
            
            getDisplayNumber(number) {
                if (typeof number === 'string' && number.includes('e')) {
                    return number;
                }
                
                const num = parseFloat(number);
                if (isNaN(num)) return number;
                
                const stringNumber = num.toString();
                const integerDigits = parseFloat(stringNumber.split('.')[0]);
                const decimalDigits = stringNumber.split('.')[1];
                
                let integerDisplay;
                
                if (isNaN(integerDigits)) {
                    integerDisplay = '';
                } else {
                    integerDisplay = integerDigits.toLocaleString('id', {
                        maximumFractionDigits: 0
                    });
                }
                
                if (decimalDigits != null) {
                    return `${integerDisplay}.${decimalDigits}`;
                } else {
                    return integerDisplay;
                }
            }
            
            updateDisplay() {
                this.currentOperandElement.innerText = this.getDisplayNumber(this.currentOperand.toString());
                
                if (this.operation != null && this.waitingForSecondOperand) {
                    this.previousOperandElement.innerText = 
                        `${this.getDisplayNumber(this.previousOperand)} ${this.operation}`;
                } else {
                    this.previousOperandElement.innerText = this.previousOperand;
                }
            }
        }
        
        // Inisialisasi kalkulator
        const previousOperandElement = document.getElementById('previous-operand');
        const currentOperandElement = document.getElementById('current-operand');
        const calculator = new ScientificCalculator(previousOperandElement, currentOperandElement);
        
        // Mode toggle
        const modeButtons = document.querySelectorAll('.mode-btn');
        const basicPanel = document.querySelector('.basic-panel');
        const scientificPanel = document.querySelector('.scientific-panel');
        
        modeButtons.forEach(button => {
            button.addEventListener('click', () => {
                const mode = button.getAttribute('data-mode');
                
                modeButtons.forEach(btn => btn.classList.remove('active'));
                button.classList.add('active');
                
                if (mode === 'basic') {
                    basicPanel.classList.add('active');
                    scientificPanel.classList.remove('active');
                } else {
                    basicPanel.classList.remove('active');
                    scientificPanel.classList.add('active');
                }
            });
        });
        
        // Event listeners untuk tombol
        document.querySelectorAll('[data-number]').forEach(button => {
            button.addEventListener('click', () => {
                calculator.appendNumber(button.getAttribute('data-number'));
                calculator.updateDisplay();
            });
        });
        
        document.querySelectorAll('[data-operation]').forEach(button => {
            button.addEventListener('click', () => {
                calculator.chooseOperation(button.getAttribute('data-operation'));
                calculator.updateDisplay();
            });
        });
        
        document.querySelector('[data-action="calculate"]').addEventListener('click', () => {
            calculator.calculate();
            calculator.updateDisplay();
        });
        
        document.querySelector('[data-action="clear"]').addEventListener('click', () => {
            calculator.clear();
            calculator.updateDisplay();
        });
        
        document.querySelector('[data-action="delete"]').addEventListener('click', () => {
            calculator.delete();
            calculator.updateDisplay();
        });
        
        // Support keyboard
        document.addEventListener('keydown', (event) => {
            if (event.key >= '0' && event.key <= '9') {
                calculator.appendNumber(event.key);
                calculator.updateDisplay();
            }
            if (event.key === '.') {
                calculator.appendNumber('.');
                calculator.updateDisplay();
            }
            if (event.key === '+' || event.key === '-' || event.key === '*' || event.key === '/') {
                let operation;
                switch (event.key) {
                    case '+': operation = '+'; break;
                    case '-': operation = '-'; break;
                    case '*': operation = '×'; break;
                    case '/': operation = '÷'; break;
                }
                calculator.chooseOperation(operation);
                calculator.updateDisplay();
            }
            if (event.key === 'Enter' || event.key === '=') {
                calculator.calculate();
                calculator.updateDisplay();
            }
            if (event.key === 'Escape') {
                calculator.clear();
                calculator.updateDisplay();
            }
            if (event.key === 'Backspace') {
                calculator.delete();
                calculator.updateDisplay();
            }
        });
        
        // Update display awal
        calculator.updateDisplay();
    </script>
</body>
</html>

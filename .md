# Web-calculator
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Calculator</title>
  <style>
    :root {
      --bg: #f4f4f9;
      --panel: #333;
      --btn: #e0e0e0;
      --operator: #ff9500;
      --clear: #ff3b30;
      --equal: #34c759;
      --text: #000;
    }

    html,body { height:100%; margin:0; }
    body {
      display:flex;
      align-items:center;
      justify-content:center;
      height:100vh;
      background:var(--bg);
      font-family:Arial, Helvetica, sans-serif;
    }

    .calculator {
      background:var(--panel);
      padding:20px;
      border-radius:10px;
      box-shadow:0 4px 10px rgba(0,0,0,0.3);
      width:320px;
    }

    #display {
      width:100%;
      height:60px;
      background:#fff;
      color:var(--text);
      font-size:28px;
      text-align:right;
      padding:10px;
      box-sizing:border-box;
      border:none;
      border-radius:5px;
      margin-bottom:15px;
      outline:none;
    }

    .buttons {
      display:grid;
      grid-template-columns:repeat(4,1fr);
      gap:10px;
    }

    button {
      padding:18px;
      font-size:20px;
      cursor:pointer;
      border:none;
      border-radius:5px;
      background:var(--btn);
      transition:background .08s;
      color:#000;
    }

    button:focus { box-shadow:0 0 0 3px rgba(50,115,220,0.25); outline:none; }
    button:hover { background:#d4d4d4; }

    button.operator { background:var(--operator); color:#fff; }
    button.operator:hover { background:#e08500; }

    button.clear { background:var(--clear); color:#fff; }
    button.clear:hover { background:#d32f2f; }

    button.equal { background:var(--equal); color:#fff; }
    button.equal:hover { background:#28a745; }

    .wide { grid-column: span 2; }

    .sr-only {
      position:absolute !important;
      height:1px; width:1px;
      overflow:hidden; clip:rect(1px,1px,1px,1px);
      white-space:nowrap; border:0; padding:0; margin:-1px;
    }

    #status {
      margin-top:10px;
      color:#fff;
      font-size:13px;
      min-height:18px;
    }
  </style>
</head>
<body>
  <div class="calculator" role="application" aria-labelledby="calc-title">
    <h2 id="calc-title" class="sr-only">Calculator</h2>

    <!-- Display -->
    <input id="display" type="text" readonly aria-label="Calculator display" value="" maxlength="80" />

    <!-- Buttons -->
    <div class="buttons" role="group" aria-label="Calculator buttons">
      <button class="clear" onclick="clearDisplay()" aria-label="Clear (Escape)">C</button>
      <button onclick="appendValue('(')" class="operator" aria-label="Left parenthesis">(</button>
      <button onclick="appendValue(')')" class="operator" aria-label="Right parenthesis">)</button>
      <button onclick="appendValue('/')" class="operator" aria-label="Divide">/</button>

      <button onclick="appendValue('7')" aria-label="Seven">7</button>
      <button onclick="appendValue('8')" aria-label="Eight">8</button>
      <button onclick="appendValue('9')" aria-label="Nine">9</button>
      <button onclick="appendValue('*')" class="operator" aria-label="Multiply">*</button>

      <button onclick="appendValue('4')" aria-label="Four">4</button>
      <button onclick="appendValue('5')" aria-label="Five">5</button>
      <button onclick="appendValue('6')" aria-label="Six">6</button>
      <button onclick="appendValue('-')" class="operator" aria-label="Subtract">-</button>

      <button onclick="appendValue('1')" aria-label="One">1</button>
      <button onclick="appendValue('2')" aria-label="Two">2</button>
      <button onclick="appendValue('3')" aria-label="Three">3</button>
      <button onclick="appendValue('+')" class="operator" aria-label="Add">+</button>

      <button onclick="appendValue('0')" class="wide" aria-label="Zero">0</button>
      <button onclick="appendValue('.')" aria-label="Decimal point">.</button>
      <button onclick="calculate()" class="equal" aria-label="Equals (Enter)">=</button>
    </div>

    <div id="status" role="status" aria-live="polite"></div>
  </div>

  <script>
    const display = document.getElementById('display');
    const status = document.getElementById('status');
    const MAX_LENGTH = 80;

    function setStatus(msg) {
      status.textContent = msg || '';
    }

    /* Append value with some simple validation to avoid illegal char sequences */
    function appendValue(val) {
      if (display.value.length >= MAX_LENGTH) {
        setStatus('Maximum length reached');
        return;
      }
      // Prevent two operators in a row (except for '(' or ')' and unary minus handled in eval)
      const last = display.value.slice(-1);
      const operators = '+-*/';
      if (operators.includes(last) && operators.includes(val)) {
        // allow '-' after operator only as unary during evaluation, but avoid duplicate operators here
        if (!(val === '-' && last !== '-')) {
          setStatus('Invalid operator sequence');
          return;
        }
      }
      setStatus('');
      display.value += val;
    }

    function clearDisplay() {
      display.value = '';
      setStatus('');
    }

    function backspace() {
      display.value = display.value.slice(0, -1);
      setStatus('');
    }

    function calculate() {
      const expr = display.value.trim();
      if (!expr) {
        setStatus('');
        return;
      }
      try {
        const result = safeEvaluate(expr);
        // Format large or floating results nicely
        display.value = String(result);
        setStatus('');
      } catch (err) {
        display.value = 'Error';
        setStatus(err.message || 'Invalid expression');
      }
    }

    /* ======= SAFE EVALUATOR =======
       - Tokenize numbers, operators, parentheses
       - Convert to RPN with Shunting-Yard, handling unary minus
       - Evaluate RPN
    */
    function safeEvaluate(input) {
      // allow digits, decimals, operators, parentheses and spaces only
      if (!/^[0-9+\-*/().\s]+$/.test(input)) throw new Error('Invalid characters in expression');

      const tokens = tokenize(input);
      const rpn = toRPN(tokens);
      const value = evalRPN(rpn);
      if (!isFinite(value)) throw new Error('Math error');
      // Round to reasonable precision for floating point
      return Math.round((value + Number.EPSILON) * 1e12) / 1e12;
    }

    function tokenize(str) {
      const tokens = [];
      const re = /\s*([0-9]*\.?[0-9]+|\+|\-|\*|\/|\(|\))\s*/g;
      let m;
      while ((m = re.exec(str)) !== null) {
        tokens.push(m[1]);
      }
      // ensure some tokens were found and joined tokens length equals input length ignoring spaces
      if (tokens.length === 0) throw new Error('Empty or invalid expression');
      return tokens;
    }

    function toRPN(tokens) {
      const output = [];
      const ops = [];
      const precedence = { '+':2, '-':2, '*':3, '/':3, 'u-':4 }; // u- is unary minus
      const assoc = { '+':'L', '-':'L', '*':'L', '/':'L', 'u-':'R' };

      let prevToken = null;
      for (let token of tokens) {
        if (/^[0-9]*\.?[0-9]+$/.test(token)) {
          output.push(token);
        } else if (token === '(') {
          ops.push(token);
        } else if (token === ')') {
          while (ops.length && ops[ops.length - 1] !== '(') {
            output.push(ops.pop());
          }
          if (ops.length === 0) throw new Error('Mismatched parentheses');
          ops.pop(); // pop '('
        } else if (['+','-','*','/'].includes(token)) {
          // determine if unary minus
          if (token === '-' && (prevToken === null || (prevToken === '(') || ['+','-','*','/'].includes(prevToken))) {
            token = 'u-';
          }
          while (ops.length) {
            const top = ops[ops.length - 1];
            if (top === '(') break;
            const topPrec = precedence[top];
            const tokPrec = precedence[token];
            if (topPrec > tokPrec || (topPrec === tokPrec && assoc[token] === 'L')) {
              output.push(ops.pop());
            } else break;
          }
          ops.push(token);
        } else {
          throw new Error('Invalid token: ' + token);
        }
        prevToken = token;
      }

      while (ops.length) {
        const op = ops.pop();
        if (op === '(' || op === ')') throw new Error('Mismatched parentheses');
        output.push(op);
      }
      return output;
    }

    function evalRPN(rpn) {
      const stack = [];
      for (let token of rpn) {
        if (/^[0-9]*\.?[0-9]+$/.test(token)) {
          stack.push(parseFloat(token));
        } else if (token === 'u-') {
          if (stack.length < 1) throw new Error('Invalid expression');
          const a = stack.pop();
          stack.push(-a);
        } else if (['+','-','*','/'].includes(token)) {
          if (stack.length < 2) throw new Error('Invalid expression');
          const b = stack.pop();
          const a = stack.pop();
          if (token === '+') stack.push(a + b);
          else if (token === '-') stack.push(a - b);
          else if (token === '*') stack.push(a * b);
          else if (token === '/') stack.push(a / b);
        } else {
          throw new Error('Invalid RPN token: ' + token);
        }
      }
      if (stack.length !== 1) throw new Error('Invalid expression');
      return stack[0];
    }

    /* ======= Keyboard support ======= */
    window.addEventListener('keydown', (e) => {
      // Avoid interfering when user focuses something else (rare since display is readonly)
      const key = e.key;
      if (/^[0-9]$/.test(key)) {
        appendValue(key);
        e.preventDefault();
        return;
      }
      if (key === '.') { appendValue('.'); e.preventDefault(); return; }
      if (['+','-','*','/','(',')'].includes(key)) { appendValue(key); e.preventDefault(); return; }
      if (key === 'Enter') { calculate(); e.preventDefault(); return; }
      if (key === 'Backspace') { backspace(); e.preventDefault(); return; }
      if (key === 'Escape') { clearDisplay(); e.preventDefault(); return; }
    });

    // Allow clicking display to focus first button for keyboard users
    display.addEventListener('click', () => {
      // focus the first button (clear)
      const btn = document.querySelector('.buttons button');
      if (btn) btn.focus();
    });
  </script>
</body>
</html>

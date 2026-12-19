# Ex.No:06 JavaScript Calculator
## Date:19.12.2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Calculator</title>

    <style>
        body {
            background-color: lightblue;
            font-family: Arial;
            text-align: center;
        }

        .calculator {
            width: 300px;
            margin: 50px auto;
            padding: 20px;
            background-color: black;
            border-radius: 15px;
        }

        h2 {
            color: white;
        }

        #display {
            width: 95%;
            height: 45px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 15px;
        }

        button {
            width: 60px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            cursor: pointer;
            border-radius: 8px;
        }

        .operator {
            background-color: orange;
        }

        .clear {
            background-color: red;
            color: white;
        }

        .equal {
            background-color: green;
            color: white;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <h2>Calculator</h2>

        <input type="text" id="display" readonly>

        <br>

        <button class="clear" onclick="clearDisplay()">C</button>
        <button onclick="deleteLast()">DEL</button>
        <button class="operator" onclick="addValue('/')">/</button>
        <button class="operator" onclick="addValue('*')">*</button>

        <br>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('-')">-</button>

        <br>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <br>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button class="equal" onclick="calculate()">=</button>

        <br>

        <button onclick="addValue('0')">0</button>
        <button onclick="addValue('.')">.</button>

    </div>

    <script>

        function addValue(value) {
            document.getElementById("display").value += value;
        }

        function clearDisplay() {
            document.getElementById("display").value = "";
        }

        function deleteLast() {
            let x = document.getElementById("display");
            x.value = x.value.slice(0, -1);
        }

        function calculate() {
            let x = document.getElementById("display");

            try {
                if (!/^[0-9+\-*/. ]+$/.test(x.value)) {
                    throw new Error("Invalid");
                }

                if (x.value === "" || /[+\-*/.]$/.test(x.value)) {
                    throw new Error("Invalid");
                }

                let result = Function('"use strict"; return (' + x.value + ')')();

                if (!Number.isFinite(result)) {
                    throw new Error("Invalid");
                }

                x.value = result;

            } catch {
                x.value = "Error";
            }
        }

    </script>

</body>
</html>
~~~


## OUTPUT


<img width="465" height="610" alt="Screenshot 2026-12-19 185842" src="https://github.com/user-attachments/assets/804e7ec0-9fb2-4620-b3d7-82311439c3ba" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

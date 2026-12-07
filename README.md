# Ex.No:06 JavaScript Calculator
## Date:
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
```
<html>
<head>
    <title>Calculator</title>
    <script>
        function Append(x) {
            document.getElementById("display").value += x;
        }

        function equal() {
            document.getElementById("display").value =
                eval(document.getElementById("display").value);
        }

        function AC() {
            document.getElementById("display").value = "";
        }
    </script>
</head>
<body>
    <input type="text" id="display" readonly>
    <br><br>
    <button onclick="Append('7')">7</button>
    <button onclick="Append('8')">8</button>
    <button onclick="Append('9')">9</button>
    <button onclick="Append('+')">+</button>
    <br><br>
    <button onclick="Append('4')">4</button>
    <button onclick="Append('5')">5</button>
    <button onclick="Append('6')">6</button>
    <button onclick="Append('-')">-</button>
    <br><br>
    <button onclick="Append('1')">1</button>
    <button onclick="Append('2')">2</button>
    <button onclick="Append('3')">3</button>
    <button onclick="Append('*')">*</button>
    <br><br>
    <button onclick="Append('0')">0</button>
    <button onclick="Append('/')">/</button>
    <button onclick="equal()">=</button>
    <button onclick="AC()">AC</button>
</body>
</html>
```


## OUTPUT
![alt text](<Screenshot 2026-12-07 213840.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

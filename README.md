# Ex.06 Design of a Standard Calculator
## Date:

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            background-color: yellow;
            text-align: center;
        }

        .calculator {
            width: 300px;
            margin: 50px auto ;
            padding: 20px;
            background-color: black;
        }

        #screen {
            width: 100%;
            height: 50px;
            font-size: 25px;
            text-align: right;
            margin-bottom: 2px;
        }

        button {
            width: 55px;
            height: 50px;
            margin: 3px;
            font-size: 20px;
            border-radius: 10px;
            background-color: lightgray;
        }

    </style>
</head>

<body>

    <h1>JEROFIN RENNET'S Calculator</h1>
    <h2>Register Number: 26014806</h2>


    <div class="calculator">

        <input type="text" id="screen" readonly>

        <br>

        <button onclick="addValue('1')">1</button>
        <button onclick="addValue('2')">2</button>
        <button onclick="addValue('3')">3</button>
        <button class="operator" onclick="addValue('+')">+</button>

        <br>

        <button onclick="addValue('4')">4</button>
        <button onclick="addValue('5')">5</button>
        <button onclick="addValue('6')">6</button>
        <button class="operator" onclick="addValue('-')">-</button>

        <br>

        <button onclick="addValue('7')">7</button>
        <button onclick="addValue('8')">8</button>
        <button onclick="addValue('9')">9</button>
        <button class="operator" onclick="addValue('*')">x</button>

        <br>
        
        <button onclick="addValue('0')">0</button>
        <button onclick="deleteNumber()">DEL</button>
        <button onclick="clearScreen()">AC</button>
        <button class="operator" onclick="addValue('/')">/</button>
        <button class="operator" onclick="calculate()">=</button> 

    </div>

    <script>

        function addValue(value) {
            document.getElementById("screen").value += value;
        }

        function clearScreen() {
            document.getElementById("screen").value = "";
        }

        function deleteNumber() {
            let screen = document.getElementById("screen");
            screen.value = screen.value.slice(0, -1);
        }

        function calculate() {
            let screen = document.getElementById("screen");

            try {
                if (screen.value == "") {
                    return;
                }

                let result = eval(screen.value);

                if (!isFinite(result)) {
                    screen.value = "Cannot divide by zero";
                } else {
                    screen.value = result;
                }
            }
            catch {
                screen.value = "Invalid Input";
            }
        }

    </script>

</body>
</html>
## OUTPUT:
<img width="1920" height="1080" alt="Your paragraph text (1)" src="https://github.com/user-attachments/assets/bb2c9a20-3742-46b8-94cb-a36a09ab4d47" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.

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
```
Calculator html:
<html>
    <head>
        <title> Calculator </title>
        <script src="calculator.js"></script>
        <link href="calculator.css" rel="stylesheet">
    </head>
    <body>
        <div class="taru">
            <input type="text" id="a1" disabled>
            <br></br>
            <button onclick="AC()">AC</button>
            <button onclick="AppendNumber('1')">1</button>
            <button onclick="AppendNumber('2')">2</button>
            <button onclick="AppendOperator('+')">+</button>
            <br></br>
            <button onclick="AppendNumber('3')">3</button>
            <button onclick="AppendNumber('4')">4</button>
            <button onclick="AppendNumber('5')">5</button>
            <button onclick="AppendOperator('-')">-</button>
            <br></br>
            <button onclick="AppendNumber('6')">6</button>
            <button onclick="AppendNumber('7')">7</button>
            <button onclick="AppendNumber('8')">8</button>
            <button onclick="AppendOperator('*')">*</button>
            <br></br>
            <button onclick="AppendNumber('9')">9</button>
            <button onclick="AppendNumber('0')">0</button>
            <button onclick="result()">=</button>
        </div>
    </body>
</html>

Calculator css:
body 
{
  text-align: center;
}
.taru
{ 
    background-color: green; 
    border: 10px solid black; 
    width: 100%; 
    padding: 10px; 
    text-align: center; 
}
.taru button
{
  width: 52px;
  height: 45px;
  margin: 4px;
  font-size: 18px;
  border-radius: 15px;
  
}
.taru
{
  
  width: 300px;
  margin: 200px auto;
  padding: 10px;
  border: 5px solid blue;
  text-align: center;
}

Calculator js:
function AppendNumber(x) {
    document.getElementById('a1').value+=x;
}
function AppendOperator(y){
    document.getElementById('a1').value+=y;
}
function AC(){
    document.getElementById('a1').value="";
}
function result(){
    var expr=document.getElementById('a1').value;
    document.getElementById('a1').value=eval(expr);
}
```
## OUTPUT:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/08a9ee30-6b55-4100-9c95-c99db9b3e50b" />

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.

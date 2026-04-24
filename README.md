<!DOCTYPE html>
<html>
<head>
<title>My Calculator</title>
<style>
body {
  font-family: Arial;
  text-align: center;
  margin-top: 50px;
}
button {
  width: 60px;
  height: 40px;
  font-size: 18px;
  margin: 5px;
}
input {
  width: 250px;
  height: 40px;
  font-size: 20px;
  text-align: right;
}
</style>
</head>
<body>

<h2>Divyanshu Calculator</h2>

<input type="text" id="display" disabled><br>

<button onclick="add('1')">1</button>
<button onclick="add('2')">2</button>
<button onclick="add('3')">3</button>
<button onclick="add('+')">+</button><br>

<button onclick="add('4')">4</button>
<button onclick="add('5')">5</button>
<button onclick="add('6')">6</button>
<button onclick="add('-')">-</button><br>

<button onclick="add('7')">7</button>
<button onclick="add('8')">8</button>
<button onclick="add('9')">9</button>
<button onclick="add('*')">*</button><br>

<button onclick="add('0')">0</button>
<button onclick="calculate()">=</button>
<button onclick="clearDisplay()">C</button>
<button onclick="add('/')">/</button>

<script>
function add(value) {
  document.getElementById("display").value += value;
}

function calculate() {
  document.getElementById("display").value =
    eval(document.getElementById("display").value);
}

function clearDisplay() {
  document.getElementById("display").value = "";
}
</script>

</body>
</html>

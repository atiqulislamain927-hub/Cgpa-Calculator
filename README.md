<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CGPA Calculator Pro</title>

<style>
body{
    font-family:Arial;
    background:#f0f2f5;
    padding:20px;
}

.container{
    max-width:500px;
    margin:auto;
    background:white;
    padding:20px;
    border-radius:15px;
    box-shadow:0 0 15px rgba(0,0,0,0.1);
}

h1{
    text-align:center;
}

input{
    width:100%;
    padding:12px;
    margin:8px 0;
    border:1px solid #ddd;
    border-radius:8px;
    box-sizing:border-box;
}

button{
    width:100%;
    padding:12px;
    background:#28a745;
    color:white;
    border:none;
    border-radius:8px;
    font-size:16px;
}

.result{
    margin-top:20px;
    text-align:center;
    font-size:24px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="container">

<h1>CGPA Calculator</h1>

<input type="number" id="s1" placeholder="Semester 1 GPA">
<input type="number" id="s2" placeholder="Semester 2 GPA">
<input type="number" id="s3" placeholder="Semester 3 GPA">
<input type="number" id="s4" placeholder="Semester 4 GPA">
<input type="number" id="s5" placeholder="Semester 5 GPA">
<input type="number" id="s6" placeholder="Semester 6 GPA">
<input type="number" id="s7" placeholder="Semester 7 GPA">
<input type="number" id="s8" placeholder="Semester 8 GPA">

<button onclick="calculate()">Calculate CGPA</button>

<div class="result" id="result"></div>

</div>

<script>
function calculate(){

let total = 0;
let count = 0;

for(let i=1;i<=8;i++){

let value = parseFloat(document.getElementById("s"+i).value);

if(!isNaN(value)){
total += value;
count++;
}

}

if(count===0){
document.getElementById("result").innerHTML="Enter GPA";
return;
}

let cgpa = total/count;

document.getElementById("result").innerHTML =
"CGPA = " + cgpa.toFixed(2);

}
</script>
<div class="result" id="result"></div>

<script>
  // তোমার JavaScript কোড
</script>
</body>
</html>
</body>

<script>
function calculate() {
  let total = 0;
  let count = 0;

  for(let i=1; i<=8; i++){
    let value = parseFloat(document.getElementById("s"+i).value);

    if(!isNaN(value)){
      total += value;
      count++;
    }
  }

  if(count === 0){
    document.getElementById("result").innerHTML = "Enter GPA";
    return;
  }

  let cgpa = total / count;

  document.getElementById("result").innerHTML =
    "CGPA = " + cgpa.toFixed(2);
}
</script># Cgpa-Calculator

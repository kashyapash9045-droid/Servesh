# Servesh
<!DOCTYPE html>
<html>
<head>
<title>Lab Management System</title>
<style>
body{font-family:Arial;background:#f2f2f2;text-align:center}
h2{color:#333}
input,select,button{padding:8px;margin:5px}
table{border-collapse:collapse;width:90%;margin:auto;background:white}
th,td{border:1px solid #ddd;padding:8px}
th{background:#4CAF50;color:white}
.stats{margin:15px;font-size:18px}
</style>
</head>

<body>

<h2>Lab Management System</h2>

<input type="text" id="name" placeholder="Patient Name">
<input type="text" id="test" placeholder="Test Name">
<input type="number" id="price" placeholder="Price">

<select id="payment">
<option>Paid</option>
<option>Pending</option>
</select>

<input type="date" id="date">

<button onclick="addPatient()">Add Patient</button>

<br><br>

<input type="text" id="search" placeholder="Search Patient" onkeyup="searchPatient()">

<br><br>

<table id="table">
<tr>
<th>Name</th>
<th>Test</th>
<th>Price</th>
<th>Payment</th>
<th>Date</th>
<th>Delete</th>
</tr>
</table>

<div class="stats">
💰 Total Income: <span id="total">0</span> |
⏳ Pending Amount: <span id="pending">0</span>
</div>

<script>

let data = JSON.parse(localStorage.getItem("labdata")) || [];

function saveData(){
localStorage.setItem("labdata", JSON.stringify(data));
}

function render(){
let table=document.getElementById("table");
table.innerHTML=`<tr>
<th>Name</th>
<th>Test</th>
<th>Price</th>
<th>Payment</th>
<th>Date</th>
<th>Delete</th>
</tr>`;

let total=0;
let pending=0;

data.forEach((p,i)=>{
let row=table.insertRow();

row.insertCell(0).innerHTML=p.name;
row.insertCell(1).innerHTML=p.test;
row.insertCell(2).innerHTML=p.price;
row.insertCell(3).innerHTML=p.payment;
row.insertCell(4).innerHTML=p.date;

let del=row.insertCell(5);
del.innerHTML=`<button onclick="del(${i})">X</button>`;

if(p.payment=="Paid") total+=Number(p.price);
else pending+=Number(p.price);
});

document.getElementById("total").innerText=total;
document.getElementById("pending").innerText=pending;
}

function addPatient(){

let p={
name:document.getElementById("name").value,
test:document.getElementById("test").value,
price:document.getElementById("price").value,
payment:document.getElementById("payment").value,
date:document.getElementById("date").value
};

data.push(p);
saveData();
render();
}

function del(i){
data.splice(i,1);
saveData();
render();
}

function searchPatient(){
let input=document.getElementById("search").value.toLowerCase();
let rows=document.querySelectorAll("#table tr");

rows.forEach((r,i)=>{
if(i==0) return;
let name=r.cells[0].innerText.toLowerCase();
r.style.display=name.includes(input)?"":"none";
});
}

render();

</script>

</body>
</html>

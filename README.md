<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Powerpuff Gym</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    margin: 0;
    font-family: Arial;
    background: url("https://images.unsplash.com/photo-1605296867304-46d5465a13f1") no-repeat center/cover;
    color: white;
}
.overlay {
    background: rgba(0,0,0,0.85);
    min-height: 100vh;
}
nav {
    background: black;
    padding: 15px;
    text-align: center;
    color: red;
    font-size: 28px;
    font-weight: bold;
}
.section {
    padding: 50px 20px;
    text-align: center;
}
.card {
    background: rgba(255,255,255,0.1);
    width: 250px;
    padding: 20px;
    margin: 10px auto;
    border-radius: 10px;
    border: 1px solid red;
}
.form-box {
    max-width: 350px;
    margin: auto;
    padding: 20px;
    background: rgba(255,255,255,0.1);
    border-radius: 10px;
}
input, select, button {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
}
button {
    background: red;
    color: white;
    font-weight: bold;
    border: none;
}
table {
    width: 95%;
    margin: auto;
    border-collapse: collapse;
}
th, td {
    border: 1px solid white;
    padding: 8px;
}
th {
    background: red;
}
.admin-btn {
    background: black;
    color: white;
    padding: 8px 15px;
    position: fixed;
    bottom: 10px;
    right: 10px;
}
</style>
</head>

<body>

<div class="overlay">

<nav>POWERPUFF GYM</nav>

<div class="section">
<h2>Our Features</h2>
<div class="card">📶 Free Wi-Fi</div>
<div class="card">❄️ Full AC</div>
<div class="card">📹 CCTV Security</div>
</div>

<!-- ✅ ADMISSION FORM -->
<div class="section" id="admission">
<h2>Online Admission Form</h2>
<div class="form-box">
<form onsubmit="saveData(event)">
<input type="text" id="name" placeholder="Full Name" required>
<input type="number" id="age" placeholder="Age" required>
<input type="tel" id="mobile" placeholder="Mobile" required>
<input type="email" id="email" placeholder="Email" required>

<select id="plan" required>
<option value="">Select Plan</option>
<option>1 Month</option>
<option>3 Months</option>
<option>6 Months</option>
<option>1 Year</option>
</select>

<button type="submit">Submit Admission</button>
</form>
</div>
</div>

<!-- ✅ ADMIN LOGIN -->
<div class="section" id="adminLogin" style="display:none;">
<h2>Admin Login</h2>
<div class="form-box">
<input type="password" id="adminPass" placeholder="Enter Admin Password">
<button onclick="login()">Login</button>
</div>
</div>

<!-- ✅ ADMIN PANEL -->
<div class="section" id="adminPanel" style="display:none;">
<h2>Admin Panel - All Admissions</h2>
<table>
<thead>
<tr>
<th>Name</th>
<th>Age</th>
<th>Mobile</th>
<th>Email</th>
<th>Plan</th>
<th>Delete</th>
</tr>
</thead>
<tbody id="dataTable"></tbody>
</table>
</div>

<button class="admin-btn" onclick="openAdmin()">Admin</button>

</div>

<script>
function saveData(e){
e.preventDefault();

let data = {
name: document.getElementById("name").value,
age: document.getElementById("age").value,
mobile: document.getElementById("mobile").value,
email: document.getElementById("email").value,
plan: document.getElementById("plan").value
};

let records = JSON.parse(localStorage.getItem("admissions")) || [];
records.push(data);
localStorage.setItem("admissions", JSON.stringify(records));

alert("Admission Submitted Successfully!");
document.querySelector("form").reset();
}

function openAdmin(){
document.getElementById("adminLogin").style.display = "block";
}

function login(){
let pass = document.getElementById("adminPass").value;
if(pass === "admin123"){
document.getElementById("adminLogin").style.display = "none";
document.getElementById("adminPanel").style.display = "block";
loadData();
}else{
alert("Wrong Password");
}
}

function loadData(){
let records = JSON.parse(localStorage.getItem("admissions")) || [];
let table = document.getElementById("dataTable");
table.innerHTML="";

records.forEach((item,index)=>{
table.innerHTML += `
<tr>
<td>${item.name}</td>
<td>${item.age}</td>
<td>${item.mobile}</td>
<td>${item.email}</td>
<td>${item.plan}</td>
<td><button onclick="deleteData(${index})">Delete</button></td>
</tr>`;
});
}

function deleteData(index){
let records = JSON.parse(localStorage.getItem("admissions"));
records.splice(index,1);
localStorage.setItem("admissions", JSON.stringify(records));
loadData();
}
</script>

</body>
</html>

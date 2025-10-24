# Aadhaar-verification-system-
# Aadhar-Verification-System

<!DOCTYPE html>

# Aadhar-Verification-System

<html lang="en">

<head>

<meta charset="UTF-8" />

<meta name="viewport" content=" width=device-width, initial-scale=1.0" />

<title>Aadhaar Verification System</title>

<style>

body {

font-family: Arial, sans-serif;

background-color: #e8f5e9;

display: flex; flex-direction: column;

align-items: center; justify-content: center;

height: 100vh;

}

.box {

background: #d0f0d0; padding: 30px; border-radius: 20px;

box-shadow: 0 0 10px #aaa; width: 300 px; text-align: center;

}

input, button {

width: 90%; padding: 10px; margin-top : 10px; border-radius: 10px;

border: 1px solid #ccc;

}

button {

background-color: #4caf50; color: white; border: none;

}

</style>

</head>

<body>

>

<div class="box">

<h2>Aadhaar Verification</h2>

<input type="text" id="aadhaar" placeho 1der="Enter Aadhaar Number" maxlength="12" /

<button onclick="verify()">Verify</button>

<p id="result"></p>

</div>



<script>

function verify() {

const num = document.getElementById(" aadhaar").value;

const result document.getElementById ("result");

if (/^[0-9]{12}$/.test(num)) {

result.textContent = "✓ Aadhaa

r Number is Valid (Demo Verification)"

result.style.color = "green";

} else {

result.textContent

X Invalid Aadhaar Number";

result.style.color = "red";

}

}

</script>
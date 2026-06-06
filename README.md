<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CP Design Hub Premium</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:linear-gradient(135deg,#111,#333);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    color:white;
}

/* BOX */
.box{
    background:white;
    color:black;
    width:340px;
    padding:25px;
    border-radius:20px;
    text-align:center;
    box-shadow:0 10px 30px rgba(0,0,0,0.5);
}

input,textarea{
    width:100%;
    padding:10px;
    margin-top:10px;
    border-radius:8px;
    border:1px solid #ccc;
}

button{
    width:100%;
    padding:12px;
    margin-top:10px;
    border:none;
    border-radius:10px;
    background:black;
    color:white;
    font-weight:bold;
    cursor:pointer;
}

button:hover{background:#333;}

.hidden{display:none;}

.premium{
    background:#25D366;
}

/* LOGO */
.circle{
    width:90px;
    height:90px;
    border-radius:50%;
    background:black;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:35px;
    margin:auto;
    animation:pulse 2s infinite;
}

@keyframes pulse{
    0%{transform:scale(1);}
    50%{transform:scale(1.1);}
    100%{transform:scale(1);}
}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="box" id="loginBox">
    <h2>Login</h2>
    <input type="email" id="email" placeholder="Enter Email">
    <button onclick="login()">Continue</button>
</div>

<!-- PAYMENT -->
<div class="box hidden" id="payBox">
    <h2>Unlock Premium</h2>
    <p>Access CP Design Hub</p>
    <h3>$4 Only</h3>
    <button onclick="pay()">Pay Now</button>
</div>

<!-- HUB -->
<div class="box hidden" id="hubBox">

    <div class="circle">CP</div>

    <h2>CP Design Hub</h2>
    <p>Welcome Premium Member</p>

    <hr>

    <a href="tel:0757997040"><button>📞 Call</button></a>
    <a href="https://wa.me/94757997040" target="_blank"><button class="premium">💬 WhatsApp</button></a>

    <hr>

    <form id="contactForm">
        <input type="text" id="name" placeholder="Name" required>
        <input type="tel" id="phone" placeholder="Phone" required>
        <textarea id="message" placeholder="Message" required></textarea>
        <button type="submit">Send to WhatsApp</button>
    </form>

</div>

<script>

let userEmail = "";

// LOGIN
function login(){
    let email = document.getElementById("email").value;

    if(!email){
        alert("Enter email");
        return;
    }

    userEmail = email;
    localStorage.setItem("user", email);

    document.getElementById("loginBox").classList.add("hidden");
    document.getElementById("payBox").classList.remove("hidden");
}

// PAYMENT
function pay(){

    let stripeLink = "https://buy.stripe.com/test_XXXXXXX"; // replace

    window.location.href = stripeLink;

    // DEMO unlock (remove in real system)
    localStorage.setItem("paid","true");
}

// WHATSAPP FORM
document.getElementById("contactForm").addEventListener("submit", function(e){
    e.preventDefault();

    let name = document.getElementById("name").value;
    let phone = document.getElementById("phone").value;
    let message = document.getElementById("message").value;

    let text = `👤 ${name}\n📞 ${phone}\n💬 ${message}`;

    window.open("https://wa.me/94757997040?text=" + encodeURIComponent(text));
});

// AUTO CHECK
window.onload = function(){

    let user = localStorage.getItem("user");
    let paid = localStorage.getItem("paid");

    if(user){
        document.getElementById("loginBox").classList.add("hidden");
        document.getElementById("payBox").classList.remove("hidden");
    }

    if(paid === "true"){
        document.getElementById("loginBox").classList.add("hidden");
        document.getElementById("payBox").classList.add("hidden");
        document.getElementById("hubBox").classList.remove("hidden");
    }
}

</script>

</body>
</html>

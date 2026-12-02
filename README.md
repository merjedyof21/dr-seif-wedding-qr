
<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dr. Seif Wedding QR System</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
body{font-family:Arial;background:#f4f1f2;margin:0;color:#29202a}
header{background:#641d3b;color:white;padding:24px;text-align:center}
main{max-width:850px;margin:25px auto;padding:15px}
.card{background:white;padding:20px;border-radius:12px;margin-bottom:18px;box-shadow:0 2px 9px #ddd}
input,button{box-sizing:border-box;width:100%;padding:13px;margin:7px 0;border-radius:7px;border:1px solid #ccc;font-size:16px}
button{background:#741f43;color:white;border:0;font-weight:bold}
button:active{opacity:.8}
.guest{border-bottom:1px solid #ddd;padding:12px 0}
#dashboard{display:none}
#qr{margin:15px auto;width:fit-content}
.small{color:#777;font-size:13px}
</style>
</head>
<body>
<header>
<h2>HARUSI YA DR. SEIF J. PELEMBA</h2>
<p>WEDDING QR MANAGEMENT SYSTEM</p>
</header>

<main>
<div class="card" id="login">
<h3>Admin Login</h3>
<p>Ingiza PIN ya msimamizi</p>
<input id="pin" type="password" placeholder="Admin PIN">
<button onclick="login()">INGIA</button>
<p class="small">PIN ya majaribio: 1234</p>
</div>

<div id="dashboard">
<div class="card">
<h3>Usajili wa Mgeni</h3>
<input id="name" placeholder="Jina kamili la mgeni">
<input id="phone" placeholder="Namba ya simu">
<button onclick="addGuest()">SAJILI MGENI NA TENGENEZA QR</button>
<div id="qr"></div>
<div id="qrinfo"></div>
</div>

<div class="card">
<h3>Orodha ya Wageni</h3>
<p id="count">Jumla ya wageni: 0</p>
<div id="guests"></div>
</div>
<button onclick="logout()">TOKA</button>
</div>
</main>

<script>
let guests=JSON.parse(localStorage.getItem("weddingGuests")||"[]");

function login(){
 if(document.getElementById("pin").value==="1234"){
  document.getElementById("login").style.display="none";
  document.getElementById("dashboard").style.display="block";
  showGuests();
 }else{
  alert("PIN si sahihi");
 }
}
function logout(){
 document.getElementById("dashboard").style.display="none";
 document.getElementById("login").style.display="block";
 document.getElementById("pin").value="";
}
function addGuest(){
 let name=document.getElementById("name").value.trim();
 let phone=document.getElementById("phone").value.trim();
 if(!name||!phone){alert("Jaza jina na namba ya simu");return;}
 let token="GUEST-"+Date.now()+"-"+Math.random().toString(36).slice(2,8);
 guests.push({name,phone,token});
 localStorage.setItem("weddingGuests",JSON.stringify(guests));
 document.getElementById("qr").innerHTML="";
 new QRCode(document.getElementById("qr"),{
  text:location.origin+location.pathname+"?guest="+encodeURIComponent(token),
  width:190,height:190
 });
 document.getElementById("qrinfo").innerHTML="<p><b>"+name+"</b></p><button onclick='window.print()'>CHAPISHA QR</button>";
 document.getElementById("name").value="";
 document.getElementById("phone").value="";
 showGuests();
}
function showGuests(){
 document.getElementById("count").innerText="Jumla ya wageni: "+guests.length;
 document.getElementById("guests").innerHTML=guests.map((g,i)=>
 "<div class='guest'><b>"+(i+1)+". "+escapeHTML(g.name)+"</b><br>"+escapeHTML(g.phone)+"</div>"
 ).join("");
}
function escapeHTML(s){
 return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
</script>
</body>
</html>

HTML

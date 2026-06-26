# surat-permintaan-maaf-untuku-sih-manisssku-dea
surat permintaan maaf untuk sih manissku deaa
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Maaf Untuk Dea Anisya ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:linear-gradient(135deg,#ff7eb3,#ff758c,#ffb199);
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    width:90%;
    max-width:800px;
    background:rgba(255,255,255,.2);
    backdrop-filter:blur(10px);
    border-radius:20px;
    padding:30px;
    text-align:center;
    color:white;
    box-shadow:0 0 20px rgba(0,0,0,.2);
    z-index:2;
}

h1{
    margin-bottom:15px;
    font-size:38px;
}

button{
    margin-top:20px;
    padding:15px 30px;
    border:none;
    border-radius:50px;
    background:white;
    color:#ff4f81;
    font-size:18px;
    cursor:pointer;
    transition:.3s;
    font-weight:bold;
}

button:hover{
    transform:scale(1.08);
}

#pesan{
    display:none;
    margin-top:25px;
    line-height:1.8;
    font-size:18px;
    animation:fade .8s;
}

@keyframes fade{
from{opacity:0;transform:translateY(20px);}
to{opacity:1;transform:translateY(0);}
}

.heart{
    position:absolute;
    color:#fff;
    animation:fall linear infinite;
    opacity:.8;
}

@keyframes fall{
0%{
transform:translateY(-100px) rotate(0deg);
}
100%{
transform:translateY(110vh) rotate(360deg);
}
}
</style>
</head>

<body>

<div class="container">
<h1>❤️ Untuk Dea Anisya ❤️</h1>

<p>Aku punya sesuatu yang ingin aku sampaikan...</p>

<button onclick="bukaPesan()">Klik di sini yaa 🤍</button>

<div id="pesan">
<p>
Untukkk manisssskuuu, sayanggggkuuu, cantikkuu Deaaa yang cantikkkknya pake bangettt, yang sering jadi my pemanis, my sugar, my kisah nanti, my fineshyt, and my favorite person. ❤️
<br><br>

Maaf yaaaa udah buat kamu badmood karena kelakuan akuuuu. Aku minta maaf kalau semisal udah buat kamu jadi badmood sama keseharian kamu atau jadi cuek ke aku.
<br><br>

Maaf yaa sayanggg kalau emang aku udah buat kamu badmood karena aku. Aku tau aku salah karena udah ngelakuin hal yang bikin kamu jadi badmood.
<br><br>

Aku nyesel setelah lakuin itu ke kamuuuu, sampai-sampai kamu jadi cuek ke akuuuuu.
<br><br>

Maaf ya sayanggg... udah dong badmoodnya. Ntar aa ganteng ini nangis loh karena dicuekin terus sama my pemanis, my sugar, my kisah nanti, my fineshyt, and my favorite person. 🥺❤️
<br><br>

Udah yaaa badmoodnya. Aku janji deh, gak bakal ngulangin lagi hal-hal yang bikin kamu badmood.
<br><br>

Aku cuma pengen lihat kamu senyum lagi. Makasih udah jadi orang yang paling spesial buat aku.
<br><br>

🤍 I Love You, Dea Anisya 🤍
</p>
</div>

</div>

<script>
function bukaPesan(){
document.getElementById("pesan").style.display="block";
}

function buatHati(){
const hati=document.createElement("div");
hati.classList.add("heart");
hati.innerHTML="❤";
hati.style.left=Math.random()*100+"vw";
hati.style.fontSize=(15+Math.random()*25)+"px";
hati.style.animationDuration=(4+Math.random()*6)+"s";
document.body.appendChild(hati);

setTimeout(()=>{
hati.remove();
},10000);
}

setInterval(buatHati,250);
</script>

</body>
</html>

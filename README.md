<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>UNBANNED FREE</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#000;color:#fff;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:10px}
.hamburger{position:fixed;top:10px;left:10px;z-index:100;cursor:pointer;background:#111;padding:8px;border-radius:5px}
.hamburger div{width:25px;height:3px;background:#fff;margin:4px 0}
.menu{position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:99;display:none;flex-direction:column;justify-content:center;align-items:center}
.menu div{font-size:18px;margin:12px 0;cursor:pointer;padding:8px 15px;border-radius:5px;width:200px;text-align:center}
.menu div:hover{background:#1e90ff}
.modal{display:none;position:fixed;top:0;left:0;width:100%;height:100%;background:#000;z-index:1000;justify-content:center;align-items:center}
.modal-c{background:#1a1a1a;padding:15px;border-radius:8px;width:90%;max-width:400px;position:relative}
.close{position:absolute;top:8px;right:12px;font-size:20px;cursor:pointer}
.container{max-width:400px;width:100%;text-align:center}
.profile{width:120px;height:120px;border-radius:50%;object-fit:cover;border:2px solid #1e90ff;margin:0 auto 10px}
.title{font-size:18px;margin-bottom:15px;color:#1e90ff}
.input-s{background:#1a1a1a;padding:12px;border-radius:5px;margin-bottom:10px}
.input-l{display:block;margin-bottom:5px;text-align:left;color:#ccc}
.input-f,.select-s{width:100%;padding:8px;border:1px solid #333;border-radius:3px;background:#000;color:#fff;font-size:14px;margin-bottom:10px}
.btn{background:#1e90ff;color:#fff;border:0;padding:10px;border-radius:3px;font-size:14px;cursor:pointer;width:100%;margin-top:5px}
.mission-item{margin-bottom:15px;padding:10px;background:#222;border-radius:5px}
.mission-btn{background:#1e90ff;color:#fff;border:0;padding:10px;border-radius:3px;font-size:14px;cursor:pointer;width:100%;margin:5px 0}
.mission-btn.completed{background:#0a0}
.mission-l{color:#1e90ff;text-decoration:none;display:block;text-align:center;margin:5px 0}
.progress-c{margin:15px 0;height:12px;background:#333;border-radius:6px;overflow:hidden}
.progress-b{height:100%;background:#1e90ff;width:0%;border-radius:6px}
.progress-t{margin-bottom:5px;font-size:12px;color:#ccc}
.success{color:#0f0;margin:10px 0;font-weight:bold;display:none}
.contact-o{display:flex;justify-content:space-around;margin-top:10px}
.contact-b{display:flex;flex-direction:column;align-items:center;background:#222;padding:10px;border-radius:5px;width:45%;cursor:pointer}
.contact-i{font-size:18px;margin-bottom:5px}
.payment-i{margin:10px 0;text-align:left;background:#222;padding:10px;border-radius:5px}
.payment-m{margin-bottom:8px}
.qris{max-width:150px;margin:10px auto;display:block;border-radius:5px}
.about-l{text-align:left;margin:10px 0;padding-left:15px}
.about-l li{margin-bottom:8px;color:#ccc}
.verify-info{font-size:12px;color:#ccc;margin:5px 0;text-align:center}
.countdown{font-size:11px;color:#ff0;margin:5px 0}
</style>
</head>
<body>
<div class="hamburger" id="hamburger">
<div></div><div></div><div></div>
</div>
<div class="menu" id="menu">
<div id="contactDev">Contact Developer</div>
<div id="jasaWeb">Jasa Bikin Web</div>
<div id="tentangBtn">Tentang</div>
</div>
<div class="container">
<img src="https://files.catbox.moe/mk54zo.jpg" alt="Profile" class="profile">
<h1 class="title">UNBANNED FREE BY MIVALDSATURNN</h1>
<div class="input-s">
<label class="input-l">Masukkan nomor wa yang ingin diunban</label>
<input type="text" class="input-f" placeholder="+628xxxxx" id="phone">
<label class="input-l">Silahkan memilih opsi</label>
<select class="select-s" id="option">
<option value="">Pilih opsi...</option>
<option value="kenon-hard">KENON HARD</option>
<option value="kenon-batu">KENON BATU</option>
<option value="kenon-lumut">KENON LUMUT</option>
<option value="kenon-fresh">KENON FRESH</option>
<option value="reset-otp-v1">RESET OTP V1</option>
<option value="reset-otp-v2">RESET OTP V2</option>
</select>
<button class="btn" id="sendBtn">SEND BANDING</button>
</div>
</div>
<div class="modal" id="missionModal">
<div class="modal-c">
<span class="close" id="closeMission">×</span>
<h2>Selesaikan Misi</h2>
<div class="mission-item">
<a href="https://www.youtube.com/@mivaldsaturn" target="_blank" class="mission-l">📺 SUBSCRIBE MIVALDSATURN</a>
<div class="verify-info">Klik link di atas dan subscribe channel</div>
<button class="mission-btn" id="mission1Btn">SAYA SUDAH SUBSCRIBE</button>
<div class="countdown" id="countdown1"></div>
</div>
<div class="mission-item">
<a href="https://t.me/mivalltesti" target="_blank" class="mission-l">📢 JOIN CHANNEL TELEGRAM</a>
<div class="verify-info">Klik link di atas dan join channel</div>
<button class="mission-btn" id="mission2Btn">SAYA SUDAH JOIN CHANNEL</button>
<div class="countdown" id="countdown2"></div>
</div>
<div class="mission-item">
<a href="https://chat.whatsapp.com/GGjfmr1rrmTL7OZUdyNhvU?mode=wwt" target="_blank" class="mission-l">👥 JOIN GRUP WHATSAPP</a>
<div class="verify-info">Klik link di atas dan join grup</div>
<button class="mission-btn" id="mission3Btn">SAYA SUDAH JOIN GRUP</button>
<div class="countdown" id="countdown3"></div>
</div>
<div class="progress-t" id="progressT">Progress: 0% (0/3 misi)</div>
<div class="progress-c">
<div class="progress-b" id="progressB"></div>
</div>
<div class="success" id="successMsg">SELAMAT! UNBANNED FREE TELAH AKTIF ✅</div>
<button class="btn" id="sendEmail" disabled>KIRIM BANDING SEKARANG</button>
</div>
</div>
<div class="modal" id="contactModal">
<div class="modal-c">
<span class="close" id="closeContact">×</span>
<h2>Contact Developer</h2>
<div class="contact-o">
<div class="contact-b" id="waContact">
<div class="contact-i">📱</div>
<div>WhatsApp</div>
</div>
<div class="contact-b" id="tgContact">
<div class="contact-i">✈️</div>
<div>Telegram</div>
</div>
</div>
</div>
</div>
<div class="modal" id="jasaModal">
<div class="modal-c">
<span class="close" id="closeJasa">×</span>
<h2>JASA BIKIN WEB 10K</h2>
<div class="payment-i">
<div class="payment-m">
<strong>DANA</strong><br>085194732962<br>Atas nama: vall
</div>
<div class="payment-m">
<strong>GOPAY</strong><br>085194732962<br>Atas nama: vall
</div>
</div>
<img src="https://files.catbox.moe/ewbjwq.jpg" alt="QRIS" class="qris">
<button class="btn" id="sendProof">KIRIM BUKTI TF</button>
</div>
</div>
<div class="modal" id="proofModal">
<div class="modal-c">
<span class="close" id="closeProof">×</span>
<h2>Kirim Bukti Transfer</h2>
<div class="contact-o">
<div class="contact-b" id="waProof">
<div class="contact-i">📱</div>
<div>WhatsApp</div>
</div>
<div class="contact-b" id="tgProof">
<div class="contact-i">✈️</div>
<div>Telegram</div>
</div>
</div>
</div>
</div>
<div class="modal" id="aboutModal">
<div class="modal-c">
<span class="close" id="closeAbout">×</span>
<h2>TENTANG UNBANN</h2>
<ol class="about-l">
<li>UNBAN TIDAK 100% DITERIMA PIHAK WHATSAPP</li>
<li>JANGAN BERHARAP 100% WORK KARENA INI FREE</li>
<li>DISARANKAN UNBAN SEKITARAN JAM 20.00 - 23.00</li>
</ol>
</div>
</div>
<script>
// Variables pendek
const h=document.getElementById('hamburger'),m=document.getElementById('menu'),cD=document.getElementById('contactDev'),
jW=document.getElementById('jasaWeb'),tB=document.getElementById('tentangBtn'),sB=document.getElementById('sendBtn'),
mM=document.getElementById('missionModal'),cM=document.getElementById('closeMission'),m1B=document.getElementById('mission1Btn'),
m2B=document.getElementById('mission2Btn'),m3B=document.getElementById('mission3Btn'),cd1=document.getElementById('countdown1'),
cd2=document.getElementById('countdown2'),cd3=document.getElementById('countdown3'),pB=document.getElementById('progressB'),
pT=document.getElementById('progressT'),sM=document.getElementById('successMsg'),sE=document.getElementById('sendEmail'),
cMo=document.getElementById('contactModal'),cC=document.getElementById('closeContact'),wC=document.getElementById('waContact'),
tC=document.getElementById('tgContact'),jM=document.getElementById('jasaModal'),cJ=document.getElementById('closeJasa'),
sP=document.getElementById('sendProof'),pM=document.getElementById('proofModal'),cP=document.getElementById('closeProof'),
wP=document.getElementById('waProof'),tP=document.getElementById('tgProof'),aM=document.getElementById('aboutModal'),
cA=document.getElementById('closeAbout'),pN=document.getElementById('phone'),oS=document.getElementById('option');

// Mission system
let missions={m1:0,m2:0,m3:0},timers={t1:null,t2:null,t3:null};

// Load progress
function loadP(){
const s=localStorage.getItem('mProgress');
if(s){
const p=JSON.parse(s);
missions=p;
updateP();
m1B.disabled=p.m1===1;m2B.disabled=p.m2===1;m3B.disabled=p.m3===1;
if(p.m1===1)m1B.classList.add('completed');
if(p.m2===1)m2B.classList.add('completed');
if(p.m3===1)m3B.classList.add('completed');
}}

// Save progress
function saveP(){localStorage.setItem('mProgress',JSON.stringify(missions));}

// Update progress
function updateP(){
const c=(missions.m1+missions.m2+missions.m3)/3*100;
pB.style.width=c+'%';pT.textContent='Progress: '+Math.round(c)+'% ('+(missions.m1+missions.m2+missions.m3)+'/3 misi)';
if(c===100){sM.style.display='block';sE.disabled=false;}else{sM.style.display='none';sE.disabled=true;}}

// Countdown timer
function startTimer(mission,cdElement,btn){
let time=30;
btn.disabled=true;
timers['t'+mission]=setInterval(()=>{
cdElement.textContent='Tunggu '+time+' detik sebelum verifikasi';
time--;
if(time<0){
clearInterval(timers['t'+mission]);
cdElement.textContent='';
btn.disabled=false;
}
},1000);
}

// Mission completion
function completeMission(mission){
if(missions['m'+mission]===0){
missions['m'+mission]=1;
document.getElementById('mission'+mission+'Btn').classList.add('completed');
saveP();
updateP();
alert('Misi berhasil! Progress tersimpan.');
}}

// Event handlers
h.onclick=()=>m.style.display=m.style.display==='flex'?'none':'flex';
cD.onclick=()=>{m.style.display='none';cMo.style.display='flex'};
jW.onclick=()=>{m.style.display='none';jM.style.display='flex'};
tB.onclick=()=>{m.style.display='none';aM.style.display='flex'};
sB.onclick=()=>{if(!pN.value||!oS.value)return alert('Isi nomor dan pilih opsi!');mM.style.display='flex'};
cM.onclick=()=>mM.style.display='none';cC.onclick=()=>cMo.style.display='none';cJ.onclick=()=>jM.style.display='none';
cP.onclick=()=>pM.style.display='none';cA.onclick=()=>aM.style.display='none';

// Mission buttons dengan timer
m1B.onclick=()=>{if(!m1B.disabled)completeMission(1)};
m2B.onclick=()=>{if(!m2B.disabled)completeMission(2)};
m3B.onclick=()=>{if(!m3B.disabled)completeMission(3)};

// Auto start timer untuk misi yang belum selesai
setTimeout(()=>{
if(missions.m1===0)startTimer(1,cd1,m1B);
if(missions.m2===0)startTimer(2,cd2,m2B);
if(missions.m3===0)startTimer(3,cd3,m3B);
},1000);

// Send email
sE.onclick=()=>{
const o=oS.value,p=pN.value;
let r='',s='',b='';
switch(o){
case'kenon-hard':r='android_web@support.whatsapp.com';s='Por favor resolva meu problema o mais rápido possível';
b=`Olá, estou reivindicando no WhatsApp oficial, e meu número foi bloqueado por engano no WhatsApp oficial, não violei o serviço da empresa e estava rodando no WhatsApp Business, quero desbloquear meu número e remover o banimento.Não gosto muito do WhatsApp Business. Quero recuperar minha conta porque adoro o WhatsApp.Obrigado pelo apoio e obrigado à empresa WhatsApp. Este é o meu número do WhatsApp (${p}).`;break;
case'kenon-batu':r='support@support.whatsapp.com';s='WhatsApp account appeal request';
b=`I don't understand why my account was banned for no apparent reason. I need a WhatsApp account to communicate with important people in my life. I use this app to talk to my distant family. to arrange meetings with colleagues and to facilitate important conversations with my clients. Losing access to my account has had a major impact on me and I'm worried about how I can continue my daily activities without the WhatsApp app so I'm asking for the team's help and consideration. I hope you can help me restore access to my account ${p}. And give me a clear explanation of the reason for blocking my account. I appreciate your time and effort in addressing this issue. Thanks for noticing my problem. I hope to get a fix from the customer support team soon.`;break;
case'kenon-lumut':r='android@support.whatsapp.com,whatsapp.business@gmail.com';s='Запрос на апелляцию по аккаунту WhatsApp';
b=`дравствуйте, уважаемый сэр Марк Цукерберг, мне очень нужна ваша первая помощь!!! Мой номер был подвергнут массовой блокировке без моих нарушений. Часто задаваемые вопросы по WhatsApp. Я никогда не чувствовал, что совершил нарушение в приложении WhatsApp, поскольку я прочитал FAQ по WhatsApp до установки приложения WhatsApp и прочитал официальную ссылку на WhatsApp. , а именно https://www.whatsapp.com/legal, а также https://faq.whatsapp.com/595164741332628/. пожалуйста, немедленно восстановите мой рабочий номер WhatsApp, porque que é muito importante, pois também trabalho em uma loja online com minha conta WhatsApp. Minha conta do WhatsApp - https://www.whatsapp.com/business/${p}. Obrigado às autoridades do WhatsApp, ou seja, Mark Zuckerberg.`;break;
case'kenon-fresh':r='android_web@support.whatsapp.com,android@support.whatsapp.com,whatsapp.business@gmail.com';s='Appeal for WhatsApp Account Ban';
b=`Hello WhatsApp Support Team,\n\nI recently received a notification that my WhatsApp account has been permanently banned. I was very surprised by this decision because I always try to use the service in accordance with the Terms of Service and community guidelines.\n\nI fully understand that WhatsApp implements strict security measures to protect users. However, I strongly believe this may have been a misunderstanding or an incorrect automated detection of my account activity. My account is extremely important for my personal communication, family, and work purposes.\n\nWith due respect, I kindly request that your team manually review my case. If there were any activities flagged as violations, I would greatly appreciate clarification so that I can understand and ensure this will not happen again in the future. I am fully committed to complying with all policies and to using my account responsibly.\n\nPlease consider restoring my account, as I rely heavily on it every day. I assure you that I will be more cautious and will strictly follow WhatsApp's rules moving forward.\n\nMy phone number registered with WhatsApp is: [${p}]\n\nThank you very much for your time, understanding, and assistance.\n\nSincerely,\n[LUWOR]`;break;
case'reset-otp-v1':r='support@support.whatsapp.com,smb_complaints@support.whatsapp.com';s='ask for support from Whatsapp business and messenger.';
b=`Hi, I am from the Tesla company Elon Musk having problems registering our account, namely (${p}) I can't use Whatsapp because of the obstacle of not being able to get the OTP verification code that was not sent by Whatsapp, I ask for support so that I can send SMS back to my account ${p} please help me thank you.`;break;
case'reset-otp-v2':r='accessibility@support.whatsapp.com,verification-team@whatsapp.com';s='OTP Issue - Unable to Receive Verification Code';
b=`Dear Support Team,\n\nI hope this message finds you well. I am writing to bring to your attention a persistent issue I have been experiencing with the OTP (One-Time Password) system. For several hours, I have been unable to receive the OTP needed to proceed with my activity, which is causing significant delays and inconvenience.\n\nThe fact that the OTP takes hours to arrive is quite problematic, as it disrupts my workflow and access to important services. I kindly request your urgent assistance in investigating and resolving this matter as soon as possible.\n\nFor your convenience, I can be reached via WhatsApp (${p}) should you need any additional details or wish to provide updates regarding the progress of this issue.\n\nThank you very much for your understanding and support. I look forward to your prompt response.`;break;}
window.location.href=`mailto:${r}?subject=${encodeURIComponent(s)}&body=${encodeURIComponent(b)}`;mM.style.display='none';};

// Contact buttons
wC.onclick=()=>window.open('https://wa.me/6285194732962','_blank');
tC.onclick=()=>window.open('https://t.me/mivaldsaturnn','_blank');
sP.onclick=()=>{jM.style.display='none';pM.style.display='flex'};
wP.onclick=()=>window.open('https://wa.me/6285194732962','_blank');
tP.onclick=()=>window.open('https://t.me/mivaldsaturnn','_blank');

// Close modals on outside click
window.onclick=e=>{
if(e.target===mM)mM.style.display='none';
if(e.target===cMo)cMo.style.display='none';
if(e.target===jM)jM.style.display='none';
if(e.target===pM)pM.style.display='none';
if(e.target===aM)aM.style.display='none';
if(e.target===m)m.style.display='none';
};

// Initialize
loadP();
</script>
</body>
</html>

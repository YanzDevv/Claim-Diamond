<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>System Alert</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{background:#030303;color:#eee;font-family:Consolas,'Courier New',monospace;min-height:100vh;overflow-x:hidden}
canvas{position:fixed;inset:0;opacity:.22}
.screen{position:relative;z-index:2;display:none;min-height:100vh;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px}
.screen.on{display:flex}
.card{width:100%;max-width:520px;padding:28px 20px;border-radius:18px;border:1px solid #d4af37;background:linear-gradient(160deg,rgba(25,8,8,.94),rgba(5,5,5,.96));box-shadow:0 0 40px rgba(255,20,40,.35),inset 0 0 30px rgba(212,175,55,.08)}
.gold{background:linear-gradient(90deg,#8a6d1d,#ffe9a3,#d4af37,#fff3c4,#8a6d1d);background-size:200%;-webkit-background-clip:text;background-clip:text;color:transparent;animation:shine 3s linear infinite}
@keyframes shine{to{background-position:200%}}
button{margin-top:22px;padding:14px 30px;border:0;border-radius:40px;font:bold 15px Consolas,monospace;letter-spacing:2px;cursor:pointer;background:linear-gradient(90deg,#b8902a,#ffe9a3,#b8902a);color:#111;box-shadow:0 0 25px rgba(212,175,55,.6)}
#log{text-align:left;font-size:13px;color:#39ff88;height:190px;overflow:hidden;margin:16px 0;line-height:1.7}
.bar{height:10px;border-radius:9px;background:#1a1a1a;overflow:hidden;border:1px solid #d4af3766}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,#ff1e3c,#ffd76a)}
.skull{font-size:70px;animation:pulse .8s infinite alternate;filter:drop-shadow(0 0 20px #ff1e3c)}
@keyframes pulse{to{transform:scale(1.12)}}
h1{font-size:clamp(22px,7vw,36px);color:#ff1e3c;margin:14px 0;animation:glitch .35s infinite;line-height:1.3}
@keyframes glitch{0%,100%{text-shadow:2px 0 #0ff,-2px 0 #f0f}50%{text-shadow:-3px 1px #0ff,3px -1px #f0f;transform:translateX(2px)}}
.info{border-top:1px solid #d4af3755;border-bottom:1px solid #d4af3755;padding:12px 0;margin-top:14px;font-size:13px;text-align:left}
.info div{display:flex;justify-content:space-between;padding:4px 0}
.info b{color:#ff4d63}
.flash{animation:flash .5s 4}
@keyframes flash{50%{background:#5a0010}}
</style>
</head>
<body>
<canvas id="bg"></canvas>

<section class="screen on" id="s1">
  <div class="card">
    <h2 class="gold">SECURITY SYSTEM</h2>
    <p style="margin-top:12px;font-size:14px">Verifikasi keamanan diperlukan</p>
    <button onclick="start()">LANJUTKAN</button>
  </div>
</section>

<section class="screen" id="s2">
  <div class="card">
    <h3 class="gold">⚠ PENYUSUPAN TERDETEKSI</h3>
    <div id="log"></div>
    <div class="bar"><i id="fill"></i></div>
    <p id="pct" style="margin-top:8px">0%</p>
  </div>
</section>

<section class="screen" id="s3">
  <div class="card">
    <div class="skull">☠️</div>
    <h1>AKUN GAME KAMU TELAH DI HACK / RETAS</h1>
    <h3 class="gold">KAMU KEHILANGAN AKUN GAME</h3>
    <div class="info">
      <div>Status akun <b>DIAMBIL ALIH</b></div>
      <div>Skin & item <b>HILANG</b></div>
      <div>Diamond / koin <b>0</b></div>
      <div>Pemulihan <b>GAGAL</b></div>
    </div>
    <p style="margin-top:14px">Akun dihapus permanen dalam <b id="cd" style="color:#ff1e3c">10</b> detik</p>
  </div>
</section>

<script>
const $=id=>document.getElementById(id);
const show=id=>document.querySelectorAll('.screen').forEach(s=>s.classList.toggle('on',s.id===id));

const c=$('bg'),x=c.getContext('2d');let drops=[];
function size(){c.width=innerWidth;c.height=innerHeight;drops=Array(Math.ceil(c.width/16)).fill(1)}
size();onresize=size;
setInterval(()=>{x.fillStyle='rgba(0,0,0,.08)';x.fillRect(0,0,c.width,c.height);x.fillStyle='#ff1e3c';x.font='14px monospace';
drops.forEach((y,i)=>{x.fillText(Math.random()>.5?'1':'0',i*16,y*16);drops[i]=(y*16>c.height&&Math.random()>.97)?0:y+1})},50);

let audio;
function beep(f,d){if(!audio)return;const o=audio.createOscillator(),g=audio.createGain();o.type='square';o.frequency.value=f;g.gain.value=.05;o.connect(g);g.connect(audio.destination);o.start();o.stop(audio.currentTime+d)}

function start(){
  const A=window.AudioContext||window.webkitAudioContext;if(A)audio=new A();
  document.documentElement.requestFullscreen?.().catch(()=>{});
  show('s2');
  const lines=['> Menghubungkan ke server...','> Firewall ditembus ✔','> Membaca data akun...','> Memberikan diamond...','> Berhasil menambahkan diamond...','> Memindahkan skin langka...','> Mengirim skin langka...','> Mengunci akun...','> SELESAI ✔'];
  let p=0,n=0;
  const t=setInterval(()=>{
    p++;$('fill').style.width=p+'%';$('pct').textContent=p+'%';
    if(p%11===1&&n<lines.length){$('log').innerHTML+=lines[n++]+'<br>';$('log').scrollTop=999;beep(900,.05)}
    if(p>=100){clearInterval(t);setTimeout(hacked,600)}
  },70);
}

function hacked(){
  show('s3');document.body.classList.add('flash');navigator.vibrate?.([300,100,300,100,500]);
  let s=10;beep(200,.6);
  const t=setInterval(()=>{
    $('cd').textContent=--s;beep(s%2?600:400,.25);
    if(s<=0){clearInterval(t);
      document.querySelector('#s3 h1').textContent='AKUN BERHASIL DIHAPUS';
      $('cd').parentElement.textContent='Semua data akun telah hilang permanen.';}
  },1000);
}
</script>
</body>
</html>

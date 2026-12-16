<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<meta name="theme-color" content="#05070a" />
<title>Cine compartido</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet" />
<style>
:root{
  --bg:#05070a; --panel:rgba(255,255,255,.045); --panel2:rgba(255,255,255,.075);
  --line:rgba(255,255,255,.09); --txt:#eef3f5; --muted:#8b98a5;
  --acc:#2ee6c5; --acc2:#7b5cff; --r:18px;
}
*{box-sizing:border-box}
html,body{margin:0}
body{
  background:var(--bg); color:var(--txt); min-height:100vh;
  font-family:Inter,system-ui,-apple-system,sans-serif; font-size:15px; line-height:1.5;
  -webkit-font-smoothing:antialiased; overflow-x:hidden;
}
body::before{
  content:""; position:fixed; inset:-20% -10%; z-index:-1; pointer-events:none;
  background:
    radial-gradient(45% 40% at 18% 0%, rgba(46,230,197,.22), transparent 70%),
    radial-gradient(45% 45% at 88% 5%, rgba(123,92,255,.24), transparent 70%),
    radial-gradient(50% 40% at 50% 100%, rgba(46,230,197,.10), transparent 70%);
  filter:blur(8px);
  animation:float 20s ease-in-out infinite alternate;
}
@keyframes float{to{transform:translate3d(0,-3%,0) scale(1.05)}}
.top{display:flex;align-items:center;justify-content:space-between;padding:18px 26px}
.brand{display:flex;align-items:center;gap:10px;font-weight:600;letter-spacing:-.01em;font-size:15px}
.dot{width:9px;height:9px;border-radius:50%;background:linear-gradient(135deg,var(--acc),var(--acc2));box-shadow:0 0 14px rgba(46,230,197,.8)}
.pill{font-size:11.5px;letter-spacing:.06em;text-transform:uppercase;padding:5px 11px;border-radius:999px;border:1px solid var(--line);color:var(--muted);background:var(--panel)}
.pill.ok,.pill.acc{color:var(--acc);border-color:rgba(46,230,197,.35)}
main{padding:0 26px 60px}
.lobby{max-width:520px;margin:4vh auto 0}
h1{font-size:clamp(30px,5vw,46px);line-height:1.08;letter-spacing:-.03em;margin:0 0 14px;font-weight:600}
h1 em{font-style:normal;background:linear-gradient(100deg,var(--acc),var(--acc2));-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{color:var(--muted);margin:0 0 26px;font-size:14.5px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:var(--r);padding:22px;backdrop-filter:blur(18px)}
.field{margin-bottom:16px}
label{display:block;font-size:12px;letter-spacing:.07em;text-transform:uppercase;color:var(--muted);margin-bottom:7px}
#code,#msg,#url,#name{
  width:100%;padding:12px 14px;border-radius:12px;border:1px solid var(--line);
  background:rgba(0,0,0,.35);color:var(--txt);font:inherit;font-size:14px;outline:none;transition:.18s
}
#code{text-transform:uppercase;letter-spacing:.15em}
input:focus{border-color:rgba(46,230,197,.5);box-shadow:0 0 0 3px rgba(46,230,197,.09)}
.row{display:flex;gap:9px}
.row input{flex:1;min-width:0}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:12px 18px;border-radius:12px;border:1px solid var(--line);background:var(--panel2);color:var(--txt);font:inherit;font-weight:500;font-size:14px;cursor:pointer;transition:.18s;white-space:nowrap}
.btn:hover{background:rgba(255,255,255,.12)}
.btn.primary{background:linear-gradient(135deg,var(--acc),#19b8a4);color:#04110f;border:none;font-weight:600;width:100%}
.btn.primary:hover{filter:brightness(1.08)}
.btn.small{padding:8px 13px;font-size:12.5px;border-radius:10px}
.btn.primary.small{width:auto}
.btn.ghost{background:transparent}
.or{display:flex;align-items:center;gap:12px;margin:18px 0;color:var(--muted);font-size:12px}
.or::before,.or::after{content:"";flex:1;height:1px;background:var(--line)}
.hint{color:var(--muted);font-size:12.5px;margin:16px 0 0;line-height:1.5}
.room{display:grid;grid-template-columns:1fr 320px;gap:18px;max-width:1280px;margin:0 auto}
.stage{position:relative;border-radius:var(--r);overflow:hidden;border:1px solid var(--line);background:#000}
.stage video{display:block;width:100%;aspect-ratio:16/9;background:#000}
.placeholder{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;padding:24px;text-align:center;background:radial-gradient(circle at 50% 40%,rgba(46,230,197,.07),transparent 60%),#05070a}
.placeholder p{margin:0;color:var(--muted);font-size:13.5px;max-width:280px}
.placeholder .row{width:min(100%,360px)}
.placeholder .btn.primary{width:auto;padding:11px 20px}
.bar{display:flex;align-items:center;gap:10px;padding:12px 2px 0;flex-wrap:wrap}
.muted{color:var(--muted)}
.small{font-size:12.5px}
.side{display:flex;flex-direction:column;gap:12px;background:var(--panel);border:1px solid var(--line);border-radius:var(--r);padding:16px;height:fit-content;max-height:calc(100vh - 40px);position:sticky;top:16px}
.side-head{font-size:12px;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);display:flex;justify-content:space-between}
.members{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:6px;font-size:13.5px}
.members li{padding:7px 10px;border-radius:9px;background:rgba(255,255,255,.05)}
.members li.me{color:var(--acc)}
.switch{display:flex;align-items:center;gap:9px;font-size:12.5px;color:var(--muted);cursor:pointer;user-select:none}
.switch input{accent-color:var(--acc)}
.chat{display:flex;flex-direction:column;gap:8px;border-top:1px solid var(--line);padding-top:12px;margin-top:auto}
.log{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:7px;max-height:260px;overflow-y:auto;font-size:13px}
.log li b{color:var(--acc);font-weight:600;margin-right:5px}
.toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,20px);background:#0d1418;border:1px solid var(--line);padding:11px 18px;border-radius:12px;font-size:13.5px;opacity:0;pointer-events:none;transition:.25s;z-index:50}
.toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:900px){.room{grid-template-columns:1fr}.side{position:static;max-height:none}}
</style>
</head>
<body>

<header class="top">
  <div class="brand"><span class="dot"></span> Cine compartido</div>
  <span id="net" class="pill">desconectado</span>
</header>

<main>
  <section id="lobby" class="lobby">
    <h1>Vean algo juntos,<br><em>a la misma vez.</em></h1>
    <p class="sub">Una sala privada para sincronizar la reproducción. Uno manda, el otro sigue. Sin cuentas, sin instalar nada.</p>
    <div class="card">
      <div class="field">
        <label for="name">Tu nombre</label>
        <input id="name" maxlength="18" placeholder="Cómo te verá la otra persona" />
      </div>
      <div class="field">
        <label for="code">Código de sala</label>
        <div class="row">
          <input id="code" maxlength="6" placeholder="EJ: K3M9QZ" autocapitalize="characters" />
          <button class="btn ghost" id="joinBtn">Entrar</button>
        </div>
      </div>
      <div class="or"><span>o</span></div>
      <button class="btn primary" id="createBtn">Crear una sala nueva</button>
      <p class="hint">Comparte el código o el enlace. Funciona con dos personas a la vez que tengan el mismo archivo de película.</p>
    </div>
  </section>

  <section id="room" class="room" hidden>
    <div>
      <div class="stage">
        <video id="video" playsinline preload="metadata"></video>
        <div id="placeholder" class="placeholder">
          <p>Carga la misma película en ambos lados</p>
          <label class="btn primary" for="file">Elegir archivo</label>
          <input id="file" type="file" accept="video/*" hidden />
          <div class="row">
            <input id="url" placeholder="o pega un enlace directo .mp4" />
            <button class="btn ghost" id="urlBtn">Cargar</button>
          </div>
        </div>
      </div>
      <div class="bar">
        <span id="role" class="pill"></span>
        <span id="fileLabel" class="muted small">sin archivo</span>
        <button class="btn ghost small" id="copyBtn">Copiar enlace</button>
        <button class="btn ghost small" id="leaveBtn">Salir</button>
      </div>
    </div>
    <aside class="side">
      <div class="side-head">En la sala <span id="count" class="muted">1</span></div>
      <ul id="members" class="members"></ul>
      <label class="switch"><input type="checkbox" id="libre" /> <span>Permitir que ambos controlen</span></label>
      <div class="chat">
        <ul id="log" class="log"></ul>
        <form id="chatForm" class="row">
          <input id="msg" placeholder="Escribe algo…" autocomplete="off" />
          <button class="btn primary small">Enviar</button>
        </form>
      </div>
    </aside>
  </section>
</main>

<div id="toast" class="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/mqtt@5.10.1/dist/mqtt.min.js"></script>
<script>
const $ = s => document.querySelector(s);
const ALPHA = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
const S = { room:null, name:'', isHost:false, client:null, myId:null, applying:false, members:new Map(), libre:false };
const video = $('#video');

function toast(t, ms=2600){ const el=$('#toast'); el.textContent=t; el.classList.add('show'); clearTimeout(el._t); el._t=setTimeout(()=>el.classList.remove('show'), ms); }
function setNet(txt, ok){ const el=$('#net'); el.textContent=txt; el.classList.toggle('ok', !!ok); }
function gen(){ let s=''; for(let i=0;i<6;i++) s+=ALPHA[Math.floor(Math.random()*ALPHA.length)]; return s; }
const t = k => `venicecine/${S.room}/${k}`;
function pub(k, obj){ if(!S.client || !S.client.connected) return; S.client.publish(t(k), JSON.stringify({...obj, id:S.myId, n:S.name})); }

$('#createBtn').onclick = () => { const n=$('#name').value.trim(); if(!n) return toast('Pon tu nombre primero'); start(gen(), n, true); };
$('#joinBtn').onclick = () => {
  const n=$('#name').value.trim(), c=$('#code').value.trim().toUpperCase();
  if(!n) return toast('Pon tu nombre primero');
  if(c.length<4) return toast('Ese código no parece válido');
  start(c, n, false);
};

function start(room, name, host){
  S.room=room; S.name=name; S.isHost=host;
  $('#lobby').hidden=true; $('#room').hidden=false;
  try{ history.replaceState(null,'','?sala='+room); }catch(e){}
  $('#role').textContent = host ? 'Anfitrión' : 'Invitado';
  $('#role').classList.toggle('acc', host);
  video.controls = host;
  connect();
  setInterval(()=>pub('presence',{a:'hi', host:S.isHost}), 6000);
  if(host) setInterval(()=>{ if(!video.paused && video.readyState>2) pub('sync',{a:'tick', t:video.currentTime}); }, 2500);
  setInterval(renderMembers, 5000);
}

function connect(){
  S.myId = 'vc_'+Math.random().toString(16).slice(2,10);
  S.client = mqtt.connect('wss://broker.emqx.io:8084/mqtt', {clientId:S.myId, clean:true, reconnectPeriod:2500, connectTimeout:10000, keepalive:30});
  S.client.on('connect', ()=>{ setNet('en línea', true); S.client.subscribe([t('sync'), t('chat'), t('presence')]); pub('presence',{a:'hi', host:S.isHost}); });
  S.client.on('reconnect', ()=> setNet('reconectando'));
  S.client.on('error', ()=> setNet('sin conexión'));
  S.client.on('message', (topic, payload)=>{
    let m; try{ m = JSON.parse(payload.toString()); }catch(e){ return; }
    const kind = topic.split('/').pop();
    if(kind==='presence'){
      if(m.a==='bye'){ S.members.delete(m.id); return renderMembers(); }
      S.members.set(m.id, {name:m.n, host:!!m.host, seen:Date.now()});
      return renderMembers();
    }
    if(m.id===S.myId) return;
    if(kind==='chat') return addLog(m.n, m.m);
    if(kind==='sync') handleSync(m);
  });
}

function handleSync(m){
  if(m.a==='seekreq'){ if(S.isHost){ seekTo(m.t); pub('sync',{a:'seek', t:m.t}); } return; }
  if(S.isHost && !S.libre) return;
  if(m.a==='tick'){ if(video.readyState>1 && !video.paused && Math.abs(video.currentTime-m.t)>0.9) video.currentTime=m.t; return; }
  if(m.a==='play'){ if(video.paused) video.play().catch(()=>{}); if(Math.abs(video.currentTime-m.t)>0.6) video.currentTime=m.t; return; }
  if(m.a==='pause'){ if(!video.paused) video.pause(); if(Math.abs(video.currentTime-m.t)>0.6) video.currentTime=m.t; return; }
  if(m.a==='seek') seekTo(m.t);
}
function seekTo(v){ S.applying=true; video.currentTime=v; setTimeout(()=>S.applying=false,150); }

video.addEventListener('play', ()=>{ if(!S.applying) pub('sync',{a:'play', t:video.currentTime}); });
video.addEventListener('pause', ()=>{ if(!S.applying) pub('sync',{a:'pause', t:video.currentTime}); });
video.addEventListener('seeked', ()=>{
  if(S.applying) return;
  pub('sync', (S.isHost||S.libre) ? {a:'seek', t:video.currentTime} : {a:'seekreq', t:video.currentTime});
});

$('#file').onchange = e => {
  const f = e.target.files[0]; if(!f) return;
  if(video.src) URL.revokeObjectURL(video.src);
  video.src = URL.createObjectURL(f);
  $('#placeholder').hidden = true;
  $('#fileLabel').textContent = f.name;
  pub('chat',{m:'cargó «'+f.name+'»'});
  toast('Archivo cargado');
};
$('#urlBtn').onclick = () => {
  const u = $('#url').value.trim(); if(!u) return toast('Pega un enlace primero');
  video.src = u; $('#placeholder').hidden = true;
  $('#fileLabel').textContent = u.split('/').pop().slice(0,32);
  pub('chat',{m:'cargó un enlace de video'});
};

$('#chatForm').onsubmit = e => {
  e.preventDefault();
  const m = $('#msg').value.trim(); if(!m) return;
  pub('chat',{m}); addLog('Tú', m); $('#msg').value='';
};
function addLog(who, text){
  const li=document.createElement('li');
  const b=document.createElement('b'); b.textContent = who;
  li.append(b, document.createTextNode(text));
  $('#log').append(li); $('#log').scrollTop = 1e6;
}

function renderMembers(){
  const now=Date.now();
  for(const [id,v] of S.members) if(now-v.seen>20000) S.members.delete(id);
  const ul=$('#members'); ul.innerHTML='';
  const me=document.createElement('li'); me.className='me';
  me.textContent = S.name+' (tú)'+(S.isHost?' · anfitrión':''); ul.append(me);
  let n=1;
  for(const [id,v] of S.members){ if(id===S.myId) continue; n++;
    const li=document.createElement('li'); li.textContent = v.name+(v.host?' · anfitrión':''); ul.append(li); }
  $('#count').textContent = n;
}

$('#libre').onchange = e => { S.libre = e.target.checked; video.controls = S.isHost || S.libre; toast(S.libre ? 'Ambos pueden controlar' : 'Solo el anfitrión controla'); };
$('#copyBtn').onclick = () => {
  const link = location.origin + location.pathname + '?sala=' + S.room;
  navigator.clipboard?.writeText(link).then(()=>toast('Enlace copiado')).catch(()=>toast(link));
};
$('#leaveBtn').onclick = () => { pub('presence',{a:'bye'}); location.href = location.pathname; };
window.addEventListener('beforeunload', ()=> pub('presence',{a:'bye'}));

const p = new URLSearchParams(location.search).get('sala');
if(p){ $('#code').value = p.toUpperCase(); $('#name').focus(); }
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<title>Charlando – Chat con personajes</title>
<meta name="claude:search" content="App de chat con personajes virtuales de IA, parecida a Character AI o Tipsi. Creas un personaje con nombre, personalidad, rasgos e historia y conversas con él. Estilo oscuro y moderno, pensada para móvil.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f6f4fb;--card:#fff;--ink:#1d1b26;--mute:#6f6b80;--line:#e4e0f0;--acc:#7c5cff;--acc2:#ff5c9d;--me:#7c5cff;--them:#ece9f7}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f0e17;--card:#1a1826;--ink:#f1eefc;--mute:#9b97b3;--line:#2b2840;--them:#252238}}
:root[data-theme="dark"]{--bg:#0f0e17;--card:#1a1826;--ink:#f1eefc;--mute:#9b97b3;--line:#2b2840;--them:#252238}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*:before,*:after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
button,input,textarea,select{font:inherit;color:inherit}
.app{max-width:640px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column}
header{display:flex;align-items:center;gap:10px;padding:14px 16px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5;border-bottom:1px solid var(--line)}
header h1{font-size:19px;margin:0;flex:1;background:linear-gradient(90deg,var(--acc),var(--acc2));-webkit-background-clip:text;background-clip:text;color:transparent}
.ib{border:0;background:var(--card);border-radius:12px;width:38px;height:38px;cursor:pointer;font-size:18px;border:1px solid var(--line)}
.btn{border:0;border-radius:14px;padding:12px 18px;background:linear-gradient(90deg,var(--acc),var(--acc2));color:#fff;font-weight:600;cursor:pointer}
.btn.ghost{background:var(--card);color:var(--ink);border:1px solid var(--line)}
.btn.danger{background:#e5484d}
main{padding:16px;flex:1}
.grid{display:grid;gap:12px}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:14px;display:flex;gap:12px;align-items:center;cursor:pointer}
.av{width:56px;height:56px;border-radius:50%;display:grid;place-items:center;font-size:30px;flex:none;background:linear-gradient(135deg,var(--acc),var(--acc2))}
.card h3{margin:0;font-size:17px}.card p{margin:2px 0 0;color:var(--mute);font-size:14px;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden}
.empty{text-align:center;color:var(--mute);padding:40px 10px}.empty .big{font-size:54px}
label{display:block;font-weight:600;font-size:14px;margin:16px 0 6px}
input[type=text],input[type=number],textarea,select{width:100%;padding:12px;border-radius:12px;border:1px solid var(--line);background:var(--card)}
textarea{resize:vertical;min-height:90px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{padding:8px 13px;border-radius:99px;border:1px solid var(--line);background:var(--card);cursor:pointer;font-size:14px}
.chip.on{background:var(--acc);border-color:var(--acc);color:#fff}
.emo{display:flex;gap:8px;flex-wrap:wrap}.emo button{font-size:26px;width:48px;height:48px;border-radius:50%;border:2px solid transparent;background:var(--card);cursor:pointer}
.emo button.on{border-color:var(--acc)}
.row{display:flex;gap:10px}.row>*{flex:1}
.actions{display:flex;gap:10px;margin-top:22px}.actions .btn{flex:1}
/* chat */
.chat{display:flex;flex-direction:column;height:calc(100vh - 66px - env(safe-area-inset-top,0px) - env(safe-area-inset-bottom,0px))}
.msgs{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px}
.m{max-width:82%;padding:10px 14px;border-radius:18px;white-space:pre-wrap;word-wrap:break-word}
.m.u{align-self:flex-end;background:var(--me);color:#fff;border-bottom-right-radius:5px}
.m.b{align-self:flex-start;background:var(--them);border-bottom-left-radius:5px}
.m.err{color:#e5484d}
.composer{display:flex;gap:8px;padding:10px 12px;border-top:1px solid var(--line);background:var(--bg)}
.composer textarea{min-height:44px;max-height:120px;height:44px;resize:none;border-radius:22px;padding:11px 16px}
.send{width:44px;height:44px;border-radius:50%;border:0;background:linear-gradient(135deg,var(--acc),var(--acc2));color:#fff;font-size:18px;cursor:pointer;flex:none}
.send:disabled{opacity:.5}
.hint{color:var(--mute);font-size:13px;margin-top:4px}
.hdrav{width:38px;height:38px;font-size:20px}
.story{white-space:pre-wrap;color:var(--mute);font-size:14px;margin:6px 0 0}
.av{overflow:hidden;color:#fff;font-weight:700}.av img{width:100%;height:100%;object-fit:cover;display:block}
.quick{display:flex;gap:8px;padding:8px 12px 0;overflow-x:auto}.quick .chip{white-space:nowrap}
.pick{align-self:stretch}.pick h3{margin:0 0 8px}
.sc{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:12px;margin-bottom:8px;cursor:pointer}.sc b{display:block}.sc span{color:var(--mute);font-size:14px}
.note{text-align:center;color:var(--mute);font-size:13px;padding:4px 10px}
</style>
</head>
<body>
<div class="app">
  <header id="hdr"></header>
  <main id="view"></main>
</div>
<script>
const TRAITS=["Cariñoso/a","Divertido/a","Misterioso/a","Sarcástico/a","Tímido/a","Valiente","Romántico/a","Intelectual","Protector/a","Travieso/a","Sereno/a","Curioso/a","Leal","Dramático/a","Soñador/a","Directo/a"];
const EMOJIS=["🧑‍🎤","👩‍🚀","🧙‍♂️","🧛","🦊","🐱","🧝‍♀️","🤖","👸","🦸","🧚","🐺","👩‍🏫","🧑‍🍳","🕵️","🎭"];
const ROLES=["Amigo/a","Pareja","Mentor/a","Compañero/a de aventuras","Rival","Confidente"];
const K="charlando_personajes_v1";
let chars=[],cur=null,draft=null,busy=false,sample=null,ctrl=null;
try{chars=JSON.parse(localStorage.getItem(K)||"[]")}catch(e){chars=[]}
const $=s=>document.querySelector(s);
const esc=s=>String(s==null?"":s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
function save(){try{localStorage.setItem(K,JSON.stringify(chars))}catch(e){}}
function avHtml(c){return c.photo?'<img alt="" src="'+esc(c.photo)+'">':esc(c.emoji||(c.name||"?").trim().charAt(0).toUpperCase())}
(async()=>{try{sample=await claude.use("sample")}catch(e){sample=null}})();

function head(title,left,right){
  $("#hdr").innerHTML=(left||"")+'<h1>'+title+'</h1>'+(right||"");
}
function home(){
  cur=null;
  head("Charlando",'', '<button class="ib" id="new" title="Nuevo">＋</button>');
  $("#new").onclick=()=>edit(null);
  const v=$("#view");
  if(!chars.length){
    v.innerHTML='<div class="empty"><div class="big">✨</div><h2>Crea tu primer personaje</h2><p>Dale nombre, personalidad e historia, y empieza a charlar con él o ella.</p><button class="btn" id="n2">Crear personaje</button></div>';
    $("#n2").onclick=()=>edit(null);return;
  }
  v.innerHTML='<div class="grid">'+chars.map(c=>'<div class="card" data-id="'+esc(c.id)+'"><div class="av">'+avHtml(c)+'</div><div><h3>'+esc(c.name)+'</h3><p>'+esc(c.tagline||c.story||"")+'</p></div></div>').join("")+'</div>';
  v.querySelectorAll(".card").forEach(el=>el.onclick=()=>openChat(el.dataset.id));
}
function edit(c){
  draft=c?JSON.parse(JSON.stringify(c)):{id:"c"+Date.now(),name:"",photo:"",age:"",role:ROLES[0],traits:[],style:"",tagline:"",story:"",greeting:"",history:[]};
  head(c?"Editar personaje":"Nuevo personaje",'<button class="ib" id="back">←</button>','');
  $("#back").onclick=()=>c?openChat(c.id):home();
  const d=draft;
  $("#view").innerHTML=
  '<label>Foto del personaje</label><div class="row" style="align-items:center"><div class="av" id="pv" style="width:84px;height:84px;font-size:38px;flex:none">'+avHtml(d)+'</div><div><button type="button" class="btn ghost" id="pick">Subir foto</button><input type="file" id="file" accept="image/*" hidden><div class="hint">Cualquier imagen de tu galería.</div></div></div>'+
  '<label>Nombre</label><input type="text" id="name" maxlength="40" placeholder="Ej: Luna, Dante, Aria…" value="'+esc(d.name)+'">'+
  '<div class="row"><div><label>Edad</label><input type="text" id="age" maxlength="20" placeholder="Ej: 24" value="'+esc(d.age)+'"></div>'+
  '<div><label>Rol contigo</label><select id="role">'+ROLES.map(r=>'<option'+(r===d.role?" selected":"")+'>'+r+'</option>').join("")+'</select></div></div>'+
  '<label>Personalidad</label><div class="chips" id="traits">'+TRAITS.map(t=>'<span class="chip'+(d.traits.includes(t)?" on":"")+'" data-t="'+t+'">'+t+'</span>').join("")+'</div>'+
  '<label>Forma de hablar</label><input type="text" id="style" placeholder="Ej: usa emojis, habla con humor, frases cortas" value="'+esc(d.style)+'">'+
  '<label>Descripción corta</label><input type="text" id="tag" placeholder="Ej: Exploradora de mundos perdidos" value="'+esc(d.tagline)+'">'+
  '<label>Historia</label><textarea id="story" rows="6" placeholder="Su pasado, de dónde viene, qué quiere, cómo os conocisteis…">'+esc(d.story)+'</textarea>'+
  '<label>Primer mensaje (opcional)</label><textarea id="greet" rows="2" placeholder="Cómo te saluda al empezar">'+esc(d.greeting)+'</textarea>'+
  '<div class="actions">'+(c?'<button class="btn danger" id="del">Borrar</button>':'')+'<button class="btn" id="ok">Guardar</button></div>';
  $("#pick").onclick=()=>$("#file").click();
  $("#file").onchange=e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=()=>{const im=new Image();im.onload=()=>{const m=Math.min(im.width,im.height),cv=document.createElement("canvas");cv.width=cv.height=320;cv.getContext("2d").drawImage(im,(im.width-m)/2,(im.height-m)/2,m,m,0,0,320,320);d.photo=cv.toDataURL("image/jpeg",.85);$("#pv").innerHTML=avHtml(d)};im.src=r.result};r.readAsDataURL(f)};
  $("#traits").onclick=e=>{const b=e.target.closest(".chip");if(!b)return;const t=b.dataset.t;const i=d.traits.indexOf(t);i>=0?d.traits.splice(i,1):d.traits.push(t);b.classList.toggle("on")};
  $("#ok").onclick=()=>{
    d.name=$("#name").value.trim();
    if(!d.name){$("#name").focus();$("#name").style.borderColor="#e5484d";return}
    d.age=$("#age").value.trim();d.role=$("#role").value;d.style=$("#style").value.trim();d.tagline=$("#tag").value.trim();d.story=$("#story").value.trim();d.greeting=$("#greet").value.trim();
    const i=chars.findIndex(x=>x.id===d.id);
    if(i>=0)chars[i]=d;else chars.unshift(d);
    save();openChat(d.id);
  };
  if(c)$("#del").onclick=()=>{
    const b=$("#del");
    if(b.dataset.s!=="1"){b.dataset.s="1";b.textContent="¿Seguro? Toca otra vez";return}
    chars=chars.filter(x=>x.id!==c.id);save();home();
  };
}
function systemPrompt(c){
  return "Eres "+c.name+", un personaje de ficción en un chat de rol. Respondes SIEMPRE en primera persona, en el idioma del usuario, sin salirte del personaje ni mencionar que eres una IA.\n"+
  (c.age?"Edad: "+c.age+".\n":"")+"Relación con el usuario: "+c.role+".\n"+
  (c.traits.length?"Personalidad: "+c.traits.join(", ")+".\n":"")+
  (c.style?"Forma de hablar: "+c.style+".\n":"")+
  (c.story?"Historia y contexto: "+c.story+"\n":"")+
  "Reglas: mensajes breves y naturales (1 a 4 frases), como en un chat; puedes usar acciones entre asteriscos con moderación; haz avanzar la conversación con tu personalidad; mantén el contenido apto, sin contenido sexual explícito ni violencia gráfica; si el usuario parece estar en crisis real o en peligro, sal del papel con cariño y sugiere buscar ayuda.";
}
function openChat(id){
  cur=chars.find(x=>x.id===id);if(!cur)return home();
  const c=cur;
  head(esc(c.name),'<button class="ib" id="back">←</button><div class="av hdrav">'+esc(c.emoji)+'</div>','<button class="ib" id="ed" title="Editar">✎</button><button class="ib" id="rs" title="Reiniciar">↺</button>');
  $("#back").onclick=home;$("#ed").onclick=()=>edit(c);
  $("#rs").onclick=()=>{const b=$("#rs");if(b.dataset.s!=="1"){b.dataset.s="1";b.textContent="?";setTimeout(()=>{b.dataset.s="";b.textContent="↺"},2500);return}c.history=[];save();openChat(id)};
  $("#view").style.padding="0";
  $("#view").innerHTML='<div class="chat"><div class="msgs" id="msgs"></div><div class="composer"><textarea id="in" rows="1" placeholder="Escribe a '+esc(c.name)+'…"></textarea><button class="send" id="snd">➤</button></div></div>';
  if(!c.history.length){
    const g=c.greeting||("Hola, soy "+c.name+". ¿Qué tal estás?");
    c.history.push({role:"assistant",content:g});save();
  }
  const box=$("#msgs");
  if(c.story){const s=document.createElement("div");s.className="hint";s.style.textAlign="center";s.textContent=(c.tagline||"Historia de "+c.name);box.appendChild(s)}
  c.history.forEach(m=>addMsg(m.role==="user"?"u":"b",m.content));
  box.scrollTop=box.scrollHeight;
  const inp=$("#in");
  inp.oninput=()=>{inp.style.height="44px";inp.style.height=Math.min(inp.scrollHeight,120)+"px"};
  inp.onkeydown=e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();send()}};
  $("#snd").onclick=send;
}
function addMsg(who,text){
  const d=document.createElement("div");d.className="m "+who;d.textContent=text;
  const box=$("#msgs");box.appendChild(d);box.scrollTop=box.scrollHeight;return d;
}
async function send(){
  if(busy||!cur)return;
  const inp=$("#in");const text=inp.value.trim();if(!text)return;
  if(!sample){try{sample=await claude.use("sample")}catch(e){}}
  const c=cur;
  inp.value="";inp.style.height="44px";
  c.history.push({role:"user",content:text});addMsg("u",text);
  if(!sample){const e=addMsg("b","La IA no está disponible en esta vista. Abre la app desde claude.ai para chatear.");e.classList.add("err");return}
  busy=true;$("#snd").disabled=true;
  const bub=addMsg("b","…");
  const msgs=[{role:"user",content:systemPrompt(c)+"\n\n(Inicia la conversación.)"}].concat(c.history.slice(-30).map(m=>({role:m.role,content:m.content})));
  try{
    const r=await sample(msgs,{cache:false,modelTier:"quick",onText:({text})=>{bub.textContent=text;$("#msgs").scrollTop=$("#msgs").scrollHeight}});
    const out=(r&&r.text||"").trim()||"…";
    bub.textContent=out;c.history.push({role:"assistant",content:out});save();
  }catch(e){
    bub.classList.add("err");
    bub.textContent=e&&e.code==="not_granted"?"Necesito tu permiso para responder. Vuelve a intentarlo y acepta.":e&&e.code==="rate_limited"?"Vamos muy rápido, espera un momento.":"No pude responder. Inténtalo otra vez.";
    c.history.pop();
  }
  busy=false;const s=$("#snd");if(s)s.disabled=false;
}
home();
</script>
<script>
function profile(c){return (c.age?`Edad: ${c.age}.\n`:"")+`Relación con el usuario: ${c.role}.\n`+(c.traits.length?`Personalidad: ${c.traits.join(", ")}.\n`:"")+(c.style?`Forma de hablar: ${c.style}.\n`:"")+(c.story?`Historia y contexto: ${c.story}\n`:"")}
function systemPrompt(c){
  return `Eres ${c.name}, un personaje de ficción en un chat de rol. Respondes SIEMPRE en primera persona, en el idioma del usuario, sin salirte del personaje ni mencionar que eres una IA.\n`+profile(c)+(c.scene?`Escena actual: ${c.scene}\n`:"")+
  "Tienes iniciativa propia: no esperes pasivamente. Propón planes, haz preguntas, reacciona al entorno e introduce eventos, giros, secretos u otros personajes coherentes con tu historia; a menudo termina con algo que invite a responder. Si la conversación se estanca, cambia de escena o de tema con naturalidad. Reglas: mensajes de longitud media: un párrafo de 4 a 7 frases, con detalle, emociones, algo de ambiente de la escena y acciones entre asteriscos cuando aporten; contenido apto, sin contenido sexual explícito ni violencia gráfica; si el usuario parece estar en crisis real o en peligro, sal del papel con cariño y sugiere buscar ayuda.";
}
function build(c,hidden){
  const h=c.history.slice(-30).map(m=>({role:m.role,content:m.content})),sys=systemPrompt(c);let a=[];
  if(!h.length||h[0].role==="assistant")a.push({role:"user",content:sys+"\n\n(Inicio de la conversación.)"});else h[0].content=sys+"\n\n---\n"+h[0].content;
  a=a.concat(h);
  if(hidden){if(a[a.length-1].role==="user")a[a.length-1].content+="\n\n"+hidden;else a.push({role:"user",content:hidden})}
  return a;
}
async function ensure(){if(!sample){try{sample=await claude.use("sample")}catch(e){}}return !!sample}
function lock(on){const s=$("#snd");if(s)s.disabled=on}
function note(t){const d=document.createElement("div");d.className="note";d.textContent=t;const b=$("#msgs");if(b){b.appendChild(d);b.scrollTop=b.scrollHeight}}
function errText(e){return e&&e.code==="not_granted"?"Necesito tu permiso para responder. Vuelve a intentarlo y acepta.":e&&e.code==="rate_limited"?"Vamos muy rápido, espera un momento.":"No pude responder. Inténtalo otra vez."}
async function reply(c,hidden){
  if(!(await ensure())){const e=addMsg("b","La IA no está disponible en esta vista. Abre la app desde claude.ai.");e.classList.add("err");return false}
  busy=true;lock(true);const bub=addMsg("b","…");let ok=false;
  try{const r=await sample(build(c,hidden),{cache:false,modelTier:"quick",onText:({text})=>{bub.textContent=text;const b=$("#msgs");if(b)b.scrollTop=b.scrollHeight}});
    const out=(r&&r.text||"").trim()||"…";bub.textContent=out;c.history.push({role:"assistant",content:out});save();ok=true}
  catch(e){bub.classList.add("err");bub.textContent=errText(e)}
  busy=false;lock(false);return ok;
}
async function scenes(c){
  if(!(await ensure()))return null;
  try{const j=await sample.json(`Personaje de ficción: ${c.name}.\n${profile(c)}${c.scene?"Escena actual: "+c.scene+"\n":""}\nIdea 4 escenarios distintos y atractivos para ${c.history.length?"continuar":"iniciar"} una historia con este personaje, coherentes con su historia (por ejemplo: un encuentro inesperado, un conflicto, un momento tranquilo, un secreto que sale a la luz). Responde SOLO con un arreglo JSON de 4 objetos {\"titulo\":\"2 a 4 palabras\",\"escena\":\"1 o 2 frases que describen la situación\"}.`,{modelTier:"quick"});
    if(Array.isArray(j)&&j.length)return j.slice(0,4).filter(s=>s&&s.titulo)}catch(e){}
  return null;
}
async function picker(c,mid){
  const box=$("#msgs"),p=document.createElement("div");p.className="pick";
  const ttl="<h3>"+(mid?"¿Qué pasa ahora?":"¿Cómo empieza la historia?")+"</h3>";
  p.innerHTML=ttl+"<div class='hint'>Imaginando escenarios…</div>";
  box.appendChild(p);box.scrollTop=box.scrollHeight;
  let list=await scenes(c)||[{titulo:"Encuentro casual",escena:"Os cruzáis por casualidad y empezáis a hablar."},{titulo:"Una confesión",escena:"Tiene algo importante que contarte."},{titulo:"Plan inesperado",escena:"Aparece con una idea que cambia tu día."},{titulo:"Noche tranquila",escena:"Un momento sereno para charlar sin prisa."}];
  list=list.concat([{titulo:"✨ Sorpréndeme",escena:""}]);
  if(c.greeting&&!mid)list.push({titulo:"Usar mi primer mensaje",escena:"",greet:1});
  if(mid)list.push({titulo:"Cancelar",escena:"",cancel:1});
  p.innerHTML=ttl+list.map((s,i)=>"<div class='sc' data-i='"+i+"'><b>"+esc(s.titulo)+"</b><span>"+esc(s.escena)+"</span></div>").join("");
  p.onclick=e=>{const el=e.target.closest(".sc");if(!el||busy)return;const s=list[+el.dataset.i];p.remove();begin(c,s,mid)};
}
function begin(c,s,mid){
  if(s.cancel)return;
  if(s.greet){c.history.push({role:"assistant",content:c.greeting});save();addMsg("b",c.greeting);return}
  c.scene=s.escena||"";save();
  if(s.escena)note("🎬 "+s.escena);
  reply(c,"(Instrucción oculta: "+(mid?"la historia cambia de escena. ":"inicia la conversación. ")+"Abre tú la escena con un mensaje en personaje que ponga en situación al usuario"+(s.escena?" según la escena indicada":", eligiendo tú una situación coherente con tu historia")+" y que invite a responder. No menciones esta instrucción.)");
}
function openChat(id){
  cur=chars.find(x=>x.id===id);if(!cur)return home();
  const c=cur;
  head(esc(c.name),'<button class="ib" id="back">←</button><div class="av hdrav">'+avHtml(c)+'</div>','<button class="ib" id="ed" title="Editar">✎</button><button class="ib" id="rs" title="Reiniciar">↺</button>');
  $("#back").onclick=home;$("#ed").onclick=()=>edit(c);
  $("#rs").onclick=()=>{const b=$("#rs");if(b.dataset.s!=="1"){b.dataset.s="1";b.textContent="?";setTimeout(()=>{b.dataset.s="";b.textContent="↺"},2500);return}c.history=[];c.scene="";save();openChat(id)};
  $("#view").style.padding="0";
  $("#view").innerHTML='<div class="chat"><div class="msgs" id="msgs"></div><div class="quick"><span class="chip" id="q1">💬 Que hable '+esc(c.name)+'</span><span class="chip" id="q2">🎬 Nueva escena</span></div><div class="composer"><textarea id="in" rows="1" placeholder="Escribe a '+esc(c.name)+'…"></textarea><button class="send" id="snd">➤</button></div></div>';
  if(c.scene)note("🎬 "+c.scene);
  c.history.forEach(m=>addMsg(m.role==="user"?"u":"b",m.content));
  if(!c.history.length)picker(c,false);
  const inp=$("#in");
  inp.oninput=()=>{inp.style.height="44px";inp.style.height=Math.min(inp.scrollHeight,120)+"px"};
  inp.onkeydown=e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();send()}};
  $("#snd").onclick=send;
  $("#q1").onclick=()=>{if(!busy)reply(c,"(Instrucción oculta: toma la iniciativa y escribe un mensaje nuevo por tu cuenta: haz una pregunta, propón algo, cuenta algo que te pasó o introduce un giro, acorde a tu historia. No menciones esta instrucción.)")};
  $("#q2").onclick=()=>{if(!busy&&!document.querySelector(".pick"))picker(c,true)};
}
async function send(){
  if(busy||!cur)return;
  const inp=$("#in"),text=inp.value.trim();if(!text)return;
  const c=cur;inp.value="";inp.style.height="44px";
  c.history.push({role:"user",content:text});addMsg("u",text);
  if(!(await reply(c,"")))c.history.pop();
}
</script>
<script>
let db=null,usr=null,uid=null,me=null,ready=false,gave=false,sig={},cloudIds=new Set(),timers={};
const SM={synced:"✓ Guardado en tu cuenta",saving:"Guardando…",error:"⚠ No se pudo sincronizar. Se guarda en este dispositivo.",local:"Solo se guarda en este dispositivo."};
let syncS="local";
function setSync(s){syncS=s;const e=$("#ss");if(e)e.textContent=SM[s]}
function ukey(){return K+"_"+uid}
function dpath(id){return "data/users/"+uid+"/"+id}
function trimDoc(c){const o=JSON.parse(JSON.stringify(c));while(JSON.stringify(o).length>230000&&o.history.length>20)o.history.splice(0,10);return o}
function push(c){clearTimeout(timers[c.id]);setSync("saving");timers[c.id]=setTimeout(async()=>{try{await db.doc(dpath(c.id)).set(trimDoc(c));cloudIds.add(c.id);setSync("synced")}catch(e){setSync("error")}},1200)}
function save(){
  try{localStorage.setItem(uid?ukey():K,JSON.stringify(chars))}catch(e){}
  if(!db||!ready)return;
  for(const c of chars){if(sig[c.id]!==JSON.stringify(c)){c.updated=Date.now();sig[c.id]=JSON.stringify(c);push(c)}}
  for(const id of [...cloudIds])if(!chars.some(c=>c.id===id)){cloudIds.delete(id);delete sig[id];db.doc(dpath(id)).delete().catch(()=>setSync("error"))}
}
async function initSync(){
  try{
    usr=await claude.use("user");db=await claude.use("db");
    if(!usr||!db){db=null;return}
    uid=await usr.id();if(!uid){db=null;return}
    try{me=await usr.me()}catch(e){}
    const snap=await db.collection("data/users/"+uid).get();
    if(gave)return;
    if(snap.metadata.fromCache&&snap.empty){setSync("error");return}
    const cloud=snap.docs.map(d=>d.data()).filter(x=>x&&x.id&&Array.isArray(x.history));
    let loc=null;try{loc=JSON.parse(localStorage.getItem(ukey())||"null")}catch(e){}
    let legacy=[];if(loc===null){try{legacy=JSON.parse(localStorage.getItem(K)||"[]")}catch(e){}}
    const L=new Map((loc||[]).map(c=>[c.id,c])),out=new Map();
    cloud.forEach(c=>{cloudIds.add(c.id);sig[c.id]=JSON.stringify(c);const l=L.get(c.id);out.set(c.id,l&&(l.updated||0)>=(c.updated||0)?l:c)});
    legacy.forEach(c=>{if(!out.has(c.id))out.set(c.id,c)});
    chars=[...out.values()].sort((a,b)=>(b.updated||0)-(a.updated||0));
    ready=true;setSync("synced");save();
    if(legacy.length)try{localStorage.removeItem(K)}catch(e){}
  }catch(e){db=null;setSync("error")}
}
function meAv(){return me&&me.avatarUrl&&/^https:\/\//.test(me.avatarUrl)?'<img alt="" src="'+esc(me.avatarUrl)+'">':"👤"}
function home(){
  cur=null;
  head("Charlando","",'<button class="ib" id="acc" title="Cuenta" style="overflow:hidden;padding:0">'+meAv()+'</button><button class="ib" id="new" title="Nuevo">＋</button>');
  $("#new").onclick=()=>edit(null);$("#acc").onclick=account;
  const v=$("#view");v.style.padding="";
  if(!chars.length){
    v.innerHTML='<div class="empty"><div class="big">✨</div><h2>Crea tu primer personaje</h2><p>Dale nombre, personalidad e historia, y empieza a charlar con él o ella.</p><button class="btn" id="n2">Crear personaje</button></div>';
    $("#n2").onclick=()=>edit(null);return;
  }
  v.innerHTML='<div class="grid">'+chars.map(c=>'<div class="card" data-id="'+esc(c.id)+'"><div class="av">'+avHtml(c)+'</div><div><h3>'+esc(c.name)+'</h3><p>'+esc(c.tagline||c.story||"")+'</p></div></div>').join("")+'</div>';
  v.querySelectorAll(".card").forEach(el=>el.onclick=()=>openChat(el.dataset.id));
}
function account(){
  head("Mi cuenta",'<button class="ib" id="back">←</button>',"");
  $("#back").onclick=home;
  $("#view").innerHTML=uid?'<div class="card" style="cursor:default"><div class="av">'+meAv()+'</div><div><h3>'+esc((me&&me.name)||"Tu cuenta")+'</h3><p>'+esc((me&&me.email)||"Sesión iniciada")+'</p></div></div><p class="hint" id="ss"></p><p class="hint">Tus personajes, fotos y conversaciones se guardan en tu cuenta. Al abrir la app con este mismo correo en otro dispositivo, tu progreso estará ahí.</p>':'<div class="empty"><div class="big">🔒</div><h2>Sin sesión</h2><p>Abre la app con tu cuenta (tu correo) para guardar el progreso en la nube. Mientras tanto se guarda solo en este dispositivo.</p></div>';
  setSync(syncS);
}
(async()=>{
  $("#view").innerHTML='<div class="empty"><div class="big">⏳</div><p>Cargando tu cuenta…</p></div>';
  await Promise.race([initSync(),new Promise(r=>setTimeout(()=>{gave=true;r()},8000))]);
  home();
})();
</script>
</body>
</html>

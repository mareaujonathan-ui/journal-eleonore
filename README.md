Journal Éléonore - application de suivi MAM
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
<title>Journal Éléonore</title>
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#fdfaf6">
<link rel="icon" type="image/png" href="icon-192.png">
<link rel="apple-touch-icon" href="icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Éléonore">
<style>
  :root{--bg:#fdfaf6;--card:#fff;--ink:#3b3550;--muted:#8a849c;--line:#ece6f3;
    --rose:#f4a7b9;--orange:#f6b98a;--jaune:#f5d76e;--vert:#8fd3b6;--bleu:#7ec8e3;--violet:#a99be0;
    --alerte:#e2574c;--ok:#2f9e6e;}
  *{box-sizing:border-box}
  body{margin:0;font-family:-apple-system,Segoe UI,Roboto,Helvetica,Arial,sans-serif;background:var(--bg);color:var(--ink);font-size:16px}
  .fanions{display:flex;justify-content:center;gap:4px;padding-top:6px}
  .fanions i{width:16px;height:18px;clip-path:polygon(0 0,100% 0,50% 100%);display:block}
  header{padding:4px 16px 10px;text-align:center}
  h1{font-size:22px;margin:6px 0 2px;color:#e08a5a;letter-spacing:.3px}
  .qui{font-size:13px;color:var(--muted)}
  .qui a{color:var(--muted)}
  .nav{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:0 12px 8px}
  .nav button{border:none;background:#fff;border:1px solid var(--line);border-radius:12px;width:44px;height:40px;font-size:18px;color:var(--ink)}
  .nav .jour{flex:1;text-align:center;font-weight:600}
  .nav .jour small{display:block;font-weight:400;color:var(--muted);font-size:12px}
  main{padding:0 12px 120px;max-width:620px;margin:0 auto}
  .bandeau{border-radius:14px;padding:10px 12px;margin:8px 0;font-size:15px}
  .bandeau.rouge{background:#fde8e6;color:#9b2d24;border:1px solid #f6c3be}
  .bandeau.jaune{background:#fff6d6;color:#7a5b00;border:1px solid #f3df92}
  .bandeau.bleu{background:#e8f4fb;color:#1d5c7a;border:1px solid #bfe0f0}
  .resume{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:6px 0 12px}
  .tuile{background:var(--card);border-radius:14px;padding:10px 8px;text-align:center;border:1px solid var(--line)}
  .tuile .ico{font-size:20px}
  .tuile .v{font-weight:700;font-size:16px;margin-top:2px}
  .tuile .l{font-size:11px;color:var(--muted)}
  .tuile.chaud{background:#fde8e6;border-color:#f6c3be}.tuile.chaud .v{color:var(--alerte)}
  h2{font-size:14px;text-transform:uppercase;letter-spacing:.6px;color:var(--muted);margin:16px 4px 8px}
  .fil{list-style:none;margin:0;padding:0}
  .fil li{display:flex;gap:10px;align-items:flex-start;background:var(--card);border:1px solid var(--line);border-left:5px solid var(--c,#ddd);border-radius:12px;padding:10px;margin-bottom:8px}
  .fil .h{font-weight:700;min-width:46px;font-variant-numeric:tabular-nums}
  .fil .corps{flex:1;line-height:1.35}
  .fil .par{font-size:12px;color:var(--muted)}
  .fil .x{border:none;background:none;color:#c4bdd3;font-size:18px;padding:0 4px}
  .fil .mini{border:1px solid var(--bleu);background:#eef8fc;color:#1d5c7a;border-radius:8px;padding:4px 8px;font-size:13px;margin-top:4px}
  .vide{text-align:center;color:var(--muted);padding:24px 8px}
  .maj{text-align:center;font-size:12px;color:var(--muted);margin-top:8px}
  .boutons{position:fixed;left:0;right:0;bottom:0;background:rgba(253,250,246,.97);border-top:1px solid var(--line);padding:8px 8px calc(8px + env(safe-area-inset-bottom))}
  .boutons .g{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;max-width:620px;margin:0 auto}
  .boutons button{border:1px solid var(--line);background:#fff;border-radius:12px;padding:6px 2px;font-size:11px;color:var(--ink)}
  .boutons button span{display:block;font-size:20px}
  .boutons .large{grid-column:1/-1;font-size:15px;padding:12px;background:var(--rose);border:none;color:#fff;font-weight:700}
  .fond{position:fixed;inset:0;background:rgba(40,30,60,.35);display:flex;align-items:flex-end;justify-content:center;z-index:9}
  .fenetre{background:#fff;width:100%;max-width:620px;border-radius:20px 20px 0 0;padding:16px 16px calc(16px + env(safe-area-inset-bottom));max-height:90vh;overflow:auto}
  .fenetre h3{margin:0 0 12px;font-size:19px}
  label.l{display:block;font-size:13px;color:var(--muted);margin:12px 0 4px}
  input[type=text],input[type=time],input[type=number],input[type=password],textarea{width:100%;font-size:17px;padding:10px 12px;border:1px solid #d9d2e6;border-radius:10px;background:#fff;color:var(--ink);font-family:inherit}
  textarea{min-height:80px}
  .chips{display:flex;flex-wrap:wrap;gap:6px}
  .chips button{border:1px solid #d9d2e6;background:#fff;border-radius:20px;padding:8px 12px;font-size:15px;color:var(--ink)}
  .chips button.on{background:var(--violet);border-color:var(--violet);color:#fff}
  .coche{display:flex;gap:8px;align-items:center;margin-top:12px;font-size:16px}
  .coche input{width:22px;height:22px}
  .actions{display:flex;gap:8px;margin-top:16px}
  .actions button{flex:1;padding:13px;font-size:16px;border-radius:12px;border:none}
  .btn{background:var(--violet);color:#fff;font-weight:700}
  .btn2{background:#f0ecf6;color:var(--ink)}
  .erreur{color:var(--alerte);font-size:14px;margin-top:8px;min-height:18px}
  .ecran{max-width:420px;margin:30px auto;padding:0 16px;text-align:center}
  .ecran .carte{background:#fff;border:1px solid var(--line);border-radius:18px;padding:20px}
  .ecran .choix{display:grid;gap:8px;margin-top:12px}
  .ecran .choix button{padding:14px;font-size:17px;border-radius:12px;border:1px solid var(--line);background:#fff;color:var(--ink)}
  .charge{opacity:.55;pointer-events:none}
  /* Texte plus gros sur téléphone */
  @media (pointer:coarse){
    main,.boutons .g{max-width:none}
    body{font-size:19px}
    h1{font-size:26px}
    .qui{font-size:15px}
    .nav .jour{font-size:19px} .nav .jour small{font-size:14px}
    .bandeau{font-size:18px}
    .tuile .ico{font-size:24px} .tuile .v{font-size:21px} .tuile .l{font-size:14px}
    h2{font-size:16px}
    .fil .h{font-size:19px;min-width:56px} .fil .corps{font-size:19px} .fil .par{font-size:15px}
    .fil .mini{font-size:16px;padding:6px 10px}
    .maj{font-size:14px}
    .boutons button{font-size:13px} .boutons button span{font-size:24px}
    .boutons .large{font-size:18px}
    .fenetre h3{font-size:22px} label.l{font-size:15px}
    .chips button{font-size:17px}
    .ecran .choix button{font-size:19px}
  }
</style>
</head>
<body>
<div class="fanions" id="fanions"></div>
<div id="app"><div class="ecran">Chargement…</div></div>

<script>
const COUL = ['--rose','--orange','--jaune','--vert','--bleu','--violet','--rose','--orange','--jaune','--vert','--bleu','--violet'];
document.getElementById('fanions').innerHTML = COUL.map(c => `<i style="background:var(${c})"></i>`).join('');

const T = {
  arrivee:     {ico:'🚪', lbl:'Arrivée',      c:'var(--vert)'},
  depart:      {ico:'👋', lbl:'Départ',       c:'var(--vert)'},
  repas:       {ico:'🍼', lbl:'Repas',        c:'var(--orange)'},
  sieste:      {ico:'😴', lbl:'Sieste',       c:'var(--bleu)'},
  change:      {ico:'🧷', lbl:'Change',       c:'var(--jaune)'},
  humeur:      {ico:'🙂', lbl:'Humeur',       c:'var(--rose)'},
  activite:    {ico:'🎨', lbl:'Activité',     c:'var(--violet)'},
  temperature: {ico:'🌡️', lbl:'Température',  c:'var(--alerte)'},
  soin:        {ico:'💊', lbl:'Soin / médicament', c:'var(--alerte)'},
  observation: {ico:'📝', lbl:'Observation',  c:'var(--violet)'},
  ramener:     {ico:'🎒', lbl:'À ramener',    c:'var(--jaune)'},
  mot:         {ico:'💌', lbl:'Mot des parents', c:'var(--bleu)'}
};
const H = {k:'heure', t:'time', l:'Heure'};
const F = {
  arrivee:     [H],
  depart:      [H],
  repas:       [H, {k:'valeur', t:'multi', l:'Quoi ? (plusieurs choix possibles)', opts:['Biberon de lait','Purée','Compote','Yaourt','Laitage','Goûter','Eau'], libre:true, req:true},
                   {k:'detail', t:'text', l:'Quantité', ph:'ex : 180 ml, la moitié, tout'}],
  sieste:      [{k:'heure', t:'time', l:'Début'}, {k:'valeur', t:'time', l:'Fin (laisser vide si elle dort encore)', vide:true}],
  change:      [H, {k:'valeur', t:'chips', l:'Type', opts:['Urine','Selles','Urine + selles','Selles liquides'], req:true},
                   {k:'detail', t:'text', l:'Remarque', ph:'ex : rougeurs, crème mise'}],
  humeur:      [H, {k:'valeur', t:'chips', l:'Humeur', opts:['😊 Contente','😐 Bof','😣 Grognon','🥱 Fatiguée'], req:true},
                   {k:'detail', t:'text', l:'Précision', ph:'ex : beaucoup de pleurs le matin'}],
  activite:    [H, {k:'valeur', t:'textarea', l:'Activité', ph:'ex : gambade partout dans la MAM, peinture, balade', req:true}],
  temperature: [H, {k:'valeur', t:'number', l:'Température (°C)', ph:'38.4', req:true},
                   {k:'detail', t:'text', l:'Ce qui a été fait', ph:'ex : Doliprane à 9 h 20, parents appelés'}],
  soin:        [H, {k:'valeur', t:'text', l:'Soin ou médicament', ph:'ex : Doliprane, lavage de nez', req:true},
                   {k:'detail', t:'text', l:'Dose / précision'}],
  observation: [H, {k:'valeur', t:'textarea', l:'Observation', req:true}, {k:'detail', t:'check', l:'Important : prévenir les parents', val:'important'}],
  ramener:     [{k:'valeur', t:'multi', l:'Que faut-il ramener ?', opts:['Lait en poudre','Couches','Crème','Lingettes','Rechanges','Doudou','Tétine'], libre:true, req:true}],
  mot:         [H, {k:'valeur', t:'textarea', l:'Message pour la MAM', ph:'ex : mauvaise nuit, Doliprane donné à 7 h, papa vient la chercher', req:true}]
};
const BOUTONS_MAM = ['arrivee','repas','sieste','change','humeur','activite','temperature','soin','observation','ramener','depart'];

let S = {code:null, nom:null, role:null, cfg:null, date:aujourdhui(), entrees:[], minuteur:null, derniere:null};

function p2(n){return String(n).padStart(2,'0')}
function aujourdhui(){const d=new Date();return d.getFullYear()+'-'+p2(d.getMonth()+1)+'-'+p2(d.getDate())}
function maintenant(){const d=new Date();return p2(d.getHours())+':'+p2(d.getMinutes())}
function esc(s){return String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function decale(date,n){const [y,m,d]=date.split('-').map(Number);const x=new Date(y,m-1,d+n);return x.getFullYear()+'-'+p2(x.getMonth()+1)+'-'+p2(x.getDate())}
function jolieDate(date){const [y,m,d]=date.split('-').map(Number);
  const s=new Date(y,m-1,d).toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long'});return s.charAt(0).toUpperCase()+s.slice(1)}
function minutes(h){if(!/^\d{2}:\d{2}$/.test(h||''))return null;const [a,b]=h.split(':').map(Number);return a*60+b}
function duree(m){if(m==null||m<0)return '';const h=Math.floor(m/60),r=m%60;return h?(h+' h'+(r?' '+p2(r):'')):(r+' min')}
function temp(v){const x=parseFloat(String(v).replace(',','.'));return isNaN(x)?null:x}
function memo(k,v){try{if(v===undefined)return JSON.parse(localStorage.getItem(k));if(v===null)localStorage.removeItem(k);else localStorage.setItem(k,JSON.stringify(v))}catch(e){return null}}
const API = "https://script.google.com/macros/s/AKfycbzjdxnznSjmnXXgf2W3iW77AUtOrQQccogyJ0AQYzWTxoFsAqUL3g_rfshMrsbaa2Rigg/exec";
async function appel(fn,...args){
  const ctrl = new AbortController(); const t = setTimeout(()=>ctrl.abort(), 25000);
  try {
    const r = await fetch(API,{method:'POST',headers:{'Content-Type':'text/plain;charset=utf-8'},body:JSON.stringify({fn,args}),signal:ctrl.signal});
    const j = await r.json();
    if(!j.ok) throw new Error(j.error||'Erreur');
    return j.data;
  } catch(e){
    if(e.name==='AbortError' || e instanceof TypeError) throw new Error('Pas de connexion au serveur, réessayez.');
    throw e;
  } finally { clearTimeout(t); }
}
function msgErreur(e){const m=String(e&&e.message||e);return m.replace(/^Exception:\s*/,'').replace(/^Error:\s*/,'')}

/* ---------- connexion ---------- */
async function demarrer(){
  const s = memo('mam_session');
  if (s && s.code && s.nom){
    try { const cfg = await appel('connexion', s.code); return lancer(s.code, s.nom, cfg); } catch(e) {}
  }
  ecranCode();
}
function ecranCode(err){
  document.getElementById('app').innerHTML = `
    <div class="ecran"><h1>Journal de la MAM</h1>
      <div class="carte">
        <label class="l" for="code">Entrez votre code</label>
        <input id="code" type="password" autocomplete="current-password" placeholder="Code">
        <div class="erreur" id="err">${esc(err||'')}</div>
        <div class="actions"><button class="btn" id="go">Entrer</button></div>
      </div></div>`;
  const go = async () => {
    const code = document.getElementById('code').value.trim();
    if(!code) return;
    document.getElementById('go').classList.add('charge');
    try { const cfg = await appel('connexion', code); ecranNom(code, cfg); }
    catch(e){ ecranCode(msgErreur(e)); }
  };
  document.getElementById('go').onclick = go;
  document.getElementById('code').onkeydown = e => { if(e.key==='Enter') go(); };
}
function ecranNom(code, cfg){
  const noms = cfg.role==='mam' ? cfg.equipe : cfg.parents;
  document.getElementById('app').innerHTML = `
    <div class="ecran"><h1>Qui êtes-vous ?</h1>
      <div class="carte"><div class="choix">${noms.map(n=>`<button data-n="${esc(n)}">${esc(n)}</button>`).join('')}</div></div></div>`;
  document.querySelectorAll('.choix button').forEach(b => b.onclick = () => lancer(code, b.dataset.n, cfg));
}
function lancer(code, nom, cfg){
  S.code=code; S.nom=nom; S.cfg=cfg; S.role=cfg.role;
  memo('mam_session', {code, nom});
  S.date = aujourdhui();
  dessinerCadre();
  charger();
  clearInterval(S.minuteur);
  S.minuteur = setInterval(() => { if(S.date===aujourdhui() && !document.querySelector('.fond')) charger(true); }, 30000);
}
function deconnexion(){ memo('mam_session', null); clearInterval(S.minuteur); ecranCode(); }

/* ---------- écran principal ---------- */
function dessinerCadre(){
  const mam = S.role==='mam';
  document.getElementById('app').innerHTML = `
    <header><h1>La journée d'${esc(S.cfg.prenom)}</h1>
      <div class="qui">Connecté : ${esc(S.nom)} · <a href="#" id="sortir">changer</a></div></header>
    <div class="nav"><button id="prec" aria-label="Jour précédent">‹</button>
      <div class="jour" id="jour"></div><button id="suiv" aria-label="Jour suivant">›</button></div>
    <main id="contenu"><div class="vide">Chargement…</div></main>
    <div class="boutons"><div class="g">${ mam
      ? BOUTONS_MAM.map(t=>`<button data-t="${t}"><span>${T[t].ico}</span>${T[t].lbl.split(' ')[0]}</button>`).join('') + `<button id="actu"><span>🔄</span>Actualiser</button>`
      : `<button class="large" data-t="mot">💌 Envoyer un mot à la MAM</button>` }</div></div>`;
  document.getElementById('sortir').onclick = e => { e.preventDefault(); deconnexion(); };
  document.getElementById('prec').onclick = () => { S.date=decale(S.date,-1); charger(); };
  document.getElementById('suiv').onclick = () => { S.date=decale(S.date,1); charger(); };
  const a = document.getElementById('actu'); if(a) a.onclick = () => charger();
  document.querySelectorAll('.boutons [data-t]').forEach(b => b.onclick = () => formulaire(b.dataset.t));
}
async function charger(discret){
  const j = document.getElementById('jour');
  j.innerHTML = esc(jolieDate(S.date)) + `<small>${S.date===aujourdhui()?"Aujourd'hui":''}</small>`;
  document.getElementById('suiv').style.visibility = S.date>=aujourdhui() ? 'hidden' : 'visible';
  if(!discret) document.getElementById('contenu').classList.add('charge');
  const date = S.date;
  try {
    const es = await appel('journee', S.code, date);
    if(date!==S.date) return;
    S.entrees = es; S.derniere = maintenant();
    afficher();
  } catch(e){
    const m = msgErreur(e);
    if(/Code incorrect/.test(m)) return deconnexion();
    document.getElementById('contenu').innerHTML = `<div class="bandeau rouge">Impossible de charger : ${esc(m)}</div>`;
  } finally { document.getElementById('contenu').classList.remove('charge'); }
}
function afficher(){
  const es = S.entrees, g = t => es.filter(e=>e.type===t);
  const arr = g('arrivee')[0], dep = g('depart').slice(-1)[0];
  const ml = g('repas').reduce((s,e)=>{const m=String(e.detail+' '+e.valeur).match(/(\d+)\s*ml/i);return s+(m?+m[1]:0)},0);
  const sommeil = g('sieste').reduce((s,e)=>{const a=minutes(e.heure),b=minutes(e.valeur);return s+(a!=null&&b!=null&&b>a?b-a:0)},0);
  const enSieste = g('sieste').some(e=>!e.valeur);
  const temps = g('temperature').map(e=>temp(e.valeur)).filter(x=>x!=null);
  const tmax = temps.length ? Math.max(...temps) : null;
  const humeur = g('humeur').slice(-1)[0];
  const ramener = [...new Set(g('ramener').flatMap(e=>e.valeur.split(',').map(x=>x.trim()).filter(Boolean)))];
  const importants = g('observation').filter(e=>e.detail==='important');
  const mots = g('mot');

  let h = '';
  if(tmax!=null && tmax>=38) h += `<div class="bandeau rouge">🌡️ <b>Fièvre : ${esc(String(tmax).replace('.',','))} °C</b> aujourd'hui.</div>`;
  importants.forEach(e => h += `<div class="bandeau rouge">⚠️ <b>${esc(e.heure)}</b> — ${esc(e.valeur)} <span class="par">(${esc(e.auteur)})</span></div>`);
  if(ramener.length) h += `<div class="bandeau jaune">🎒 <b>À ramener :</b> ${esc(ramener.join(', '))}</div>`;
  mots.forEach(e => h += `<div class="bandeau bleu">💌 <b>Mot de ${esc(e.auteur)}</b> (${esc(e.heure)}) : ${esc(e.valeur)}</div>`);
  if(enSieste) h += `<div class="bandeau bleu">😴 ${esc(S.cfg.prenom)} fait la sieste en ce moment.</div>`;

  h += `<div class="resume">
    ${tuile('🚪', arr?arr.heure:'—', 'Arrivée')}
    ${tuile('👋', dep?dep.heure:'—', 'Départ')}
    ${tuile('🍼', ml?ml+' ml':g('repas').length, ml?(g('repas').length+' repas'):'Repas')}
    ${tuile('😴', sommeil?duree(sommeil):(enSieste?'en cours':'—'), 'Sommeil')}
    ${tuile('🧷', g('change').length, 'Changes')}
    ${tmax!=null ? tuile('🌡️', String(tmax).replace('.',',')+' °C', 'Température max', tmax>=38) : tuile(humeur?humeur.valeur.split(' ')[0]:'—', humeur?humeur.valeur.split(' ').slice(1).join(' '):'', 'Humeur')}
  </div>`;

  const fil = es.filter(e=>e.type!=='mot');
  h += `<h2>Fil de la journée</h2>`;
  h += fil.length ? `<ul class="fil">${fil.map(ligne).join('')}</ul>`
                  : `<div class="vide">Rien de noté pour ce jour${S.date===aujourdhui()?' pour le moment':''}.</div>`;
  h += `<div class="maj">Mis à jour à ${esc(S.derniere)}${S.date===aujourdhui()?' · actualisation automatique toutes les 30 s':''}</div>`;
  document.getElementById('contenu').innerHTML = h;

  document.querySelectorAll('.fil .x').forEach(b => b.onclick = () => effacer(b.dataset.id));
  document.querySelectorAll('.fil .mini').forEach(b => b.onclick = () => finSieste(b.dataset.id));
  document.querySelectorAll('.bandeau [data-del]').forEach(b => b.onclick = () => effacer(b.dataset.del));
}
function tuile(ico, v, l, chaud){ return `<div class="tuile${chaud?' chaud':''}"><div class="ico">${ico}</div><div class="v">${esc(v)}</div><div class="l">${esc(l)}</div></div>`; }
function texteLigne(e){
  const d = e.detail && e.detail!=='important' ? ` <span class="par">— ${esc(e.detail)}</span>` : '';
  switch(e.type){
    case 'arrivee': return `<b>Arrivée à la MAM</b>`;
    case 'depart':  return `<b>Départ de la MAM</b>`;
    case 'sieste': {
      const a=minutes(e.heure), b=minutes(e.valeur);
      return e.valeur ? `<b>Sieste</b> ${esc(e.heure)} → ${esc(e.valeur)} <span class="par">(${duree(b-a)})</span>` + (S.role==='mam'?`<br><button class="mini" data-id="${esc(e.id)}">Modifier les heures</button>`:'')
                      : `<b>Sieste en cours</b> depuis ${esc(e.heure)}` + (S.role==='mam'?`<br><button class="mini" data-id="${esc(e.id)}">Elle est réveillée</button>`:'');
    }
    case 'temperature': { const t=temp(e.valeur); return `<b style="color:${t>=38?'var(--alerte)':'inherit'}">${esc(String(e.valeur).replace('.',','))} °C</b>${d}`; }
    case 'observation': return (e.detail==='important'?'⚠️ ':'') + esc(e.valeur);
    case 'ramener': return `<b>À ramener :</b> ${esc(e.valeur)}`;
    case 'change': case 'repas': case 'humeur': case 'soin': return `<b>${esc(e.valeur)}</b>${d}`;
    default: return esc(e.valeur) + d;
  }
}
function ligne(e){
  const t = T[e.type] || {ico:'•', c:'#ddd'};
  const x = S.role==='mam' ? `<button class="x" data-id="${esc(e.id)}" aria-label="Supprimer">✕</button>` : '';
  return `<li style="--c:${t.c}"><div class="h">${esc(e.heure||'')}</div>
    <div class="corps">${e.type==='humeur'?'':t.ico+' '}${texteLigne(e)}<div class="par">${esc(e.auteur)}</div></div>${x}</li>`;
}

/* ---------- formulaires ---------- */
function formulaire(type, init){
  const champs = F[type];
  const fond = document.createElement('div'); fond.className='fond';
  fond.innerHTML = `<div class="fenetre"><h3>${T[type].ico} ${init && init.remplace ? 'Modifier : ' + T[type].lbl.toLowerCase() : T[type].lbl}</h3>
    ${champs.map((c,i)=>champ(c,i,init)).join('')}
    <div class="erreur" id="ferr"></div>
    <div class="actions"><button class="btn2" id="annul">Annuler</button><button class="btn" id="ok">Enregistrer</button></div></div>`;
  document.body.appendChild(fond);
  fond.onclick = e => { if(e.target===fond) fond.remove(); };
  fond.querySelector('#annul').onclick = () => fond.remove();
  fond.querySelectorAll('.chips').forEach(ch => {
    const multi = ch.dataset.multi==='1';
    ch.querySelectorAll('button').forEach(b => b.onclick = () => {
      if(!multi) ch.querySelectorAll('button').forEach(x=>x!==b&&x.classList.remove('on'));
      b.classList.toggle('on');
    });
  });
  fond.querySelector('#ok').onclick = async () => {
    const e = {type, date:S.date, auteur:S.nom, heure:'', valeur:'', detail:''};
    for(let i=0;i<champs.length;i++){
      const c = champs[i], el = fond.querySelector(`[data-i="${i}"]`);
      let v = '';
      if(c.t==='chips'||c.t==='multi'){
        const pris=[...el.querySelectorAll('button.on')].map(b=>b.textContent);
        const libre=fond.querySelector(`[data-libre="${i}"]`); if(libre&&libre.value.trim()) pris.push(libre.value.trim());
        v = pris.join(', ');
      } else if(c.t==='check'){ v = el.checked ? c.val : ''; }
      else v = el.value.trim();
      if(c.req && !v){ fond.querySelector('#ferr').textContent = 'Merci de remplir : ' + c.l; return; }
      e[c.k] = v;
    }
    if(type==='sieste' && e.valeur && minutes(e.valeur)<=minutes(e.heure)){ fond.querySelector('#ferr').textContent='La fin doit être après le début.'; return; }
    if(!e.heure && type!=='ramener') e.heure = maintenant();
    const ok = fond.querySelector('#ok'); ok.classList.add('charge'); ok.textContent='Envoi…';
    try { await appel('ajouter', S.code, e); if(init && init.remplace) await appel('supprimer', S.code, init.remplace); fond.remove(); charger(true); }
    catch(err){ ok.classList.remove('charge'); ok.textContent='Enregistrer'; fond.querySelector('#ferr').textContent = msgErreur(err); }
  };
}
function champ(c,i,init){
  const lab = `<label class="l">${esc(c.l||'')}</label>`;
  const ph = c.ph ? ` placeholder="${esc(c.ph)}"` : '';
  switch(c.t){
    case 'time': { const v = init && init[c.k] != null ? init[c.k] : (c.vide ? '' : maintenant()); return lab + `<input type="time" data-i="${i}" value="${esc(v)}">`; }
    case 'number': return lab + `<input type="number" inputmode="decimal" step="0.1" min="34" max="43" data-i="${i}"${ph}>`;
    case 'textarea': return lab + `<textarea data-i="${i}"${ph}></textarea>`;
    case 'check': return `<label class="coche"><input type="checkbox" data-i="${i}"> ${esc(c.l)}</label>`;
    case 'chips': case 'multi':
      return lab + `<div class="chips" data-i="${i}" data-multi="${c.t==='multi'?1:0}">${c.opts.map(o=>`<button type="button">${esc(o)}</button>`).join('')}</div>`
        + (c.libre ? `<input type="text" data-libre="${i}" placeholder="Autre…" style="margin-top:8px">` : '');
    default: return lab + `<input type="text" data-i="${i}"${ph}>`;
  }
}
async function effacer(id){
  if(!confirm('Supprimer cette ligne ?')) return;
  try { await appel('supprimer', S.code, id); charger(true); } catch(e){ alert(msgErreur(e)); }
}
function finSieste(id){
  const e = S.entrees.find(x => x.id === id); if(!e) return;
  formulaire('sieste', {heure: e.heure, valeur: e.valeur || maintenant(), remplace: id});
}

/* Taille : sur téléphone, la page s'agrandit pour remplir la largeur de l'écran sans déborder */
function ajusterTaille(){
  try {
    if (!matchMedia('(pointer:coarse)').matches) { document.body.style.zoom = ''; return; }
    const w = window.innerWidth;
    document.body.style.zoom = w >= 700 ? (w / 460).toFixed(2) : '1.4';
  } catch(e) {}
}
ajusterTaille();
addEventListener('resize', ajusterTaille);

demarrer();
if('serviceWorker' in navigator){navigator.serviceWorker.register('sw.js');}
</script>
</body>
</html>

# Daleeh
<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#FFF5F7">
<title>DALEEH – Évoluons ensemble</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@700&family=Nunito+Sans:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--prune:#765267;--rose:#E8A6B8;--clair:#FFF5F7;--creme:#FFF5E9;--sauge:#A9B9A4;--or:#D6B66E}
*{box-sizing:border-box}
body{margin:0;background:var(--clair);color:var(--prune);font:16px 'Nunito Sans',system-ui,sans-serif}
main{max-width:480px;margin:auto;padding:calc(20px + env(safe-area-inset-top)) 18px 110px}
h1,h2,.titre{font-family:'Cormorant Garamond',Georgia,serif}
h1{font-size:2rem;margin:16px 0}h2{font-size:1.4rem;margin:0 0 6px}
.marque{display:flex;align-items:center;gap:8px;font-size:1.4rem;letter-spacing:4px}
.carte{display:block;background:#fff;border-radius:20px;padding:16px;margin-bottom:12px}
.prune{background:var(--prune);color:var(--creme)}
.grille{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:12px}
a{color:inherit;text-decoration:none}
.grille a{border-radius:20px;padding:14px;min-height:96px;display:flex;flex-direction:column;justify-content:space-between;font-weight:700;background:var(--creme);border:1px solid #D6B66E66}
.grille a:nth-child(odd){background:#A9B9A455}
svg.ic{width:28px;height:28px;fill:none;stroke:currentColor;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round}
nav{position:fixed;bottom:0;left:0;right:0;display:flex;justify-content:center;gap:4px;background:#fff;padding:6px 8px calc(6px + env(safe-area-inset-bottom))}
nav a{flex:1;max-width:110px;display:flex;flex-direction:column;align-items:center;padding:6px;border-radius:18px;font-size:.8rem;font-weight:700}
nav a[aria-current]{background:#E8A6B855}
input,button{font:inherit;min-height:48px;border-radius:24px;padding:0 16px;width:100%;margin-top:8px}
input{border:1px solid var(--sauge)}button{border:0;background:var(--prune);color:var(--creme);font-weight:700}
</style>
</head>
<body>
<main id="vue"></main>
<nav id="nav" aria-label="Navigation principale"></nav>
<script>
const icones={
accueil:'<path d="M4 11l8-7 8 7v9h-5v-6H9v6H4z"/>',
vision:'<rect x="4" y="4" width="7" height="9" rx="2"/><rect x="13" y="4" width="7" height="5" rx="2"/><rect x="13" y="11" width="7" height="9" rx="2"/><rect x="4" y="15" width="7" height="5" rx="2"/>',
journal:'<path d="M6 3h12v18H6zM9 8h6M9 12h6"/>',
profil:'<circle cx="12" cy="8" r="4"/><path d="M4 21c1-5 4-7 8-7s7 2 8 7"/>',
foi:'<path d="M17 15A8 8 0 019 4a8 8 0 1011 11z"/>',
evolution:'<path d="M12 21V10M12 14C7 14 5 11 5 7c5 0 7 3 7 7zM12 11c5 0 7-3 7-7-5 0-7 3-7 7z"/>',
bienetre:'<path d="M12 20S4 15 4 9a4 4 0 018-1 4 4 0 018 1c0 6-8 11-8 11z"/>',
organisation:'<path d="M4 6h16v14H4zM4 10h16M8 3v5M16 3v5M9 15l2 2 4-4"/>',
independance:'<path d="M4 20h16M6 20v-6M12 20V9M18 20V4"/>'
};
const ic=n=>`<svg class="ic" viewBox="0 0 24 24" aria-hidden="true">${icones[n]}</svg>`;
const logo='<svg width="36" height="36" viewBox="0 0 120 120" aria-hidden="true"><circle cx="60" cy="60" r="56" fill="#765267"/><text x="60" y="86" text-anchor="middle" font-family="Cormorant Garamond,serif" font-size="80" fill="#FFF5E9">D</text><circle cx="88" cy="28" r="9" fill="#D6B66E"/><circle cx="92" cy="25" r="8" fill="#765267"/></svg>';
const espaces={foi:'Ma foi',evolution:'Mon évolution',journal:'Mon journal',bienetre:'Mon bien-être',organisation:'Mon organisation',independance:'Mon indépendance'};
const onglets={accueil:'Accueil',vision:'Vision',journal:'Journal',profil:'Profil'};
const intentions=['Avancer avec douceur et constance','Faire un petit pas aujourd’hui','Prendre le temps de la gratitude','Être patiente envers moi-même'];
const lire=()=>{try{return localStorage.getItem('daleeh-prenom')||''}catch(e){return ''}};
let prenom=lire();
const vue=document.getElementById('vue');
function accueil(){
 const d=new Date();
 const date=d.toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long'});
 return `<div class="marque titre">${logo}DALEEH</div><h1 id="salut"></h1><p>${date}</p>
 <div class="carte prune"><h2>Intention du jour</h2>${intentions[d.getDate()%intentions.length]}</div>
 <div class="grille">${Object.entries(espaces).map(([k,v])=>`<a href="#${k}">${ic(k)}<span>${v}</span></a>`).join('')}</div>
 <a class="carte" href="#vision"><h2>Mon Vision Board</h2>Donnez une place à vos rêves.</a>`;
}
function afficher(){
 let p=location.hash.slice(1);
 const titres={...espaces,...onglets};
 if(!titres[p])p='accueil';
 if(p==='accueil')vue.innerHTML=accueil();
 else if(p==='profil'){
  vue.innerHTML=`<h1>Mon profil</h1><form class="carte" id="f"><label for="p">Votre prénom</label><input id="p" maxlength="30" autocomplete="given-name"><button>Enregistrer mon prénom</button><p id="ok" role="status"></p></form>`;
  const champ=document.getElementById('p');champ.value=prenom;
  document.getElementById('f').onsubmit=e=>{e.preventDefault();prenom=champ.value.trim();
   let m='Prénom enregistré.';
   try{localStorage.setItem('daleeh-prenom',prenom)}catch(x){m='Impossible d’enregistrer. Vérifiez que la navigation privée est désactivée.'}
   document.getElementById('ok').textContent=m};
 } else vue.innerHTML=`<h1>${titres[p]}</h1><div class="carte">${ic(p)}<p>Cet espace sera construit dans une prochaine phase.</p><a href="#accueil"><b>Revenir à l’accueil</b></a></div>`;
 const s=document.getElementById('salut');
 if(s)s.textContent='As-salâmou ’alaykum'+(prenom?', '+prenom:'');
 document.getElementById('nav').innerHTML=Object.entries(onglets).map(([k,v])=>`<a href="#${k}" ${k===p?'aria-current="page"':''}>${ic(k)}${v}</a>`).join('');
 scrollTo(0,0);
}
addEventListener('hashchange',afficher);
afficher();
</script>
</body>
</html>


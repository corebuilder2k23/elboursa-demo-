# elboursa-demo-
application fictive de trading à la bourse de Tunis
<!doctype html>
<html lang="fr" dir="ltr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>ElBoursa — Démo marché tunisien</title>
<meta name="claude:search" content="Application de démonstration d’une bourse en ligne tunisienne : marché, portefeuille, ordres d’achat et de vente fictifs, alimentation par carte simulée. Français et arabe, mobile. Toutes les données sont fictives ; ressemble à une application de courtage.">
<style>
:root{--bg:#f2f5fa;--card:#fff;--ink:#0d1526;--mut:#64718a;--line:#dfe5ee;--pri:#3a62ee;--up:#0f8a5a;--dn:#c8433a;--nav:#0b1220;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0a101c;--card:#141c2b;--ink:#e8edf6;--mut:#93a0b8;--line:#25304a;--pri:#7c9bff;--up:#43c996;--dn:#ff8a80}}
:root[data-theme="dark"]{--bg:#0a101c;--card:#141c2b;--ink:#e8edf6;--mut:#93a0b8;--line:#25304a;--pri:#7c9bff;--up:#43c996;--dn:#ff8a80}
html,body{margin:0}body{background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,"Segoe UI",Tahoma,sans-serif}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
header{background:var(--nav);color:#fff;display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;justify-content:space-between;padding:.7rem 1rem}
.br{font-weight:800;font-size:1.25rem}.br i{color:#45d3a2;font-style:normal}.br small{font-weight:500;font-size:.7rem;opacity:.7;margin-inline-start:.4rem}
.ban{background:#b25e00;color:#fff;text-align:center;font-size:.85rem;padding:.35rem 1rem}
button,select,input{font:inherit;color:inherit}button{border:1px solid var(--line);background:var(--card);padding:.45rem .85rem;border-radius:8px;cursor:pointer}
header button{background:transparent;color:#fff;border-color:#ffffff55;padding:.25rem .6rem}button.p{background:var(--pri);border-color:var(--pri);color:#fff}button.on{background:var(--pri);color:#fff;border-color:var(--pri)}
button:focus-visible,input:focus-visible,select:focus-visible{outline:3px solid #f0a53a;outline-offset:1px}button:disabled{opacity:.5}
nav{display:flex;gap:.3rem;padding:.7rem 1rem;overflow-x:auto}main{max-width:1000px;margin:auto;padding:0 1rem 1.5rem}
.g{display:grid;gap:.7rem;grid-template-columns:repeat(auto-fit,minmax(160px,1fr))}.c{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:.9rem}
.c small,.m{color:var(--mut)}.big{font-size:1.5rem;font-weight:800;display:block}.row{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center}
.w{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:560px}th{font-size:.8rem;color:var(--mut);font-weight:600;text-align:start;padding:.5rem}td{padding:.55rem .5rem;border-top:1px solid var(--line)}
.u{color:var(--up)}.d{color:var(--dn)}.b{display:inline-block;padding:0 .5rem;border-radius:99px;font-weight:700;font-size:.85rem;background:color-mix(in srgb,currentColor 14%,transparent)}
.st{background:none;border:0;font-size:1.2rem;padding:.2rem .4rem}.sy{font-weight:700}.sy small{display:block;font-weight:400}
input,select{width:100%;padding:.55rem;border:1px solid var(--line);border-radius:8px;background:var(--bg)}label{display:block;font-size:.9rem;margin-top:.6rem}.e{color:var(--dn);font-size:.85rem;min-height:1.2em}
dialog{border:1px solid var(--line);border-radius:14px;background:var(--card);color:var(--ink);max-width:420px;width:92vw;padding:1.1rem}dialog::backdrop{background:#000a}
.empty{text-align:center;padding:2rem 1rem}footer{max-width:1000px;margin:auto;padding:1rem;font-size:.8rem;color:var(--mut)}
</style></head><body>
<header><div class="br">elboursa<i>.</i><small>TUNISIE · DÉMO</small></div><div class="row"><button onclick="tick()" id="bt"></button><button onclick="rst()" id="br2"></button><button onclick="setL('fr')">FR</button><button onclick="setL('ar')">العربية</button></div></header>
<div class="ban" id="ban" role="note"></div><nav id="nav"></nav><main id="app"></main><footer id="ft"></footer>
<dialog id="dg"></dialog>
<script>
const T={fr:{demo:"DÉMONSTRATION : prix, portefeuille et ordres sont fictifs. Aucun ordre réel n’est transmis, aucune vraie carte n’est demandée.",mk:"Marché",pf:"Portefeuille",od:"Mes ordres",tick:"Simuler une séance",rst:"Réinitialiser",srch:"Rechercher une valeur…",fav:"Favoris",px:"Dernier cours",chg:"Variation",trd:"Négocier",cash:"Liquidités",tot:"Valeur totale",fund:"Alimenter par carte",pos:"Positions",qty:"Quantité",avg:"Prix moyen",val:"Valeur",pl:"Plus-value",nopos:"Aucune position. Passez un premier ordre fictif depuis l’onglet Marché.",noord:"Aucun ordre pour l’instant.",buy:"Achat",sell:"Vente",stk:"Valeur",est:"Montant estimé",ok:"Confirmer l’ordre fictif",no:"Annuler",amt:"Montant (TND)",card:"Carte démo •••• 4242 (fictive)",cn:"Aucune vraie carte n’est demandée ni enregistrée.",e1:"Entrez une quantité entière d’au moins 1.",e2:"Solde insuffisant : il manque ",e3:"Vous ne détenez que ",e4:"Entrez un montant entre 10 et 5 000 TND.",e5:"Quantité trop élevée.",done:"Exécuté (fictif)",dep:"Dépôt par carte (fictif)",dt:"Date",ty:"Type",dl:"Détail",stt:"Statut",nm:"Aucune valeur ne correspond.",conf:"Confirmer le dépôt fictif",ft:"© 2026 ElBoursa · Maquette de démonstration indépendante, non affiliée à la Bourse de Tunis. Ne constitue pas un conseil en investissement. Les noms de sociétés sont réels, les prix et les données sont simulés.",c1:"Titres"},
ar:{demo:"عرض تجريبي: الأسعار والمحفظة والأوامر وهمية. لا يُرسل أي أمر حقيقي ولا تُطلب أي بطاقة حقيقية.",mk:"السوق",pf:"المحفظة",od:"أوامري",tick:"محاكاة جلسة",rst:"إعادة الضبط",srch:"ابحث عن سهم…",fav:"المفضلة",px:"آخر سعر",chg:"التغيّر",trd:"تداول",cash:"السيولة",tot:"القيمة الإجمالية",fund:"الشحن بالبطاقة",pos:"المراكز",qty:"الكمية",avg:"متوسط السعر",val:"القيمة",pl:"الربح/الخسارة",nopos:"لا توجد مراكز. أرسل أول أمر وهمي من تبويب السوق.",noord:"لا توجد أوامر بعد.",buy:"شراء",sell:"بيع",stk:"السهم",est:"المبلغ التقديري",ok:"تأكيد الأمر الوهمي",no:"إلغاء",amt:"المبلغ (د.ت)",card:"بطاقة تجريبية •••• 4242 (وهمية)",cn:"لا تُطلب ولا تُحفظ أي بطاقة حقيقية.",e1:"أدخل كمية صحيحة لا تقل عن 1.",e2:"الرصيد غير كافٍ: ينقصك ",e3:"لا تملك سوى ",e4:"أدخل مبلغًا بين 10 و5 000 د.ت.",e5:"الكمية مرتفعة جدًا.",done:"منفّذ (وهمي)",dep:"إيداع بالبطاقة (وهمي)",dt:"التاريخ",ty:"النوع",dl:"التفاصيل",stt:"الحالة",nm:"لا يوجد سهم مطابق.",conf:"تأكيد الإيداع الوهمي",ft:"© 2026 ElBoursa · نموذج تجريبي مستقل غير تابع لبورصة تونس. لا يُعدّ نصيحة استثمارية. أسماء الشركات حقيقية أما الأسعار والبيانات فمحاكاة.",c1:"الأسهم"}};
const ST=[["BIAT","Banque Internationale Arabe de Tunisie",104.5],["SFBT","Société de Fabrication des Boissons",12.8],["ATTIJARI","Attijari Bank",51.2],["DELICE","Délice Holding",14.65],["POULINA","Groupe Poulina",8.94],["TELNET","Telnet Holding",6.72],["TUNIS RE","Tunis Re",9.16],["ONE TECH","One Tech Holding",9.88]];
let S,tab="mk",q="",favOnly=false;const $=i=>document.getElementById(i);
function fresh(){const px={};ST.forEach(([s,,p],k)=>{px[s]=Array.from({length:14},(_,i)=>i==13?p:+(p*(1+Math.sin(i*1.3+k*2)*0.012)).toFixed(3))});return{cash:8450,pos:{BIAT:{q:50,avg:98.2},SFBT:{q:200,avg:12.1}},ord:[],fav:["BIAT","SFBT"],px,lang:"fr"}}
function load(){try{S=JSON.parse(localStorage.getItem("elb")||"null")}catch(e){}if(!S||!S.px)S=fresh()}
function save(){try{localStorage.setItem("elb",JSON.stringify(S))}catch(e){}}
const t=k=>T[S.lang][k],nf=(n,d=3)=>new Intl.NumberFormat(S.lang=="ar"?"ar-TN":"fr-TN",{minimumFractionDigits:d,maximumFractionDigits:d}).format(n),last=s=>S.px[s][S.px[s].length-1],chgp=s=>{const a=S.px[s];return(a[a.length-1]/a[0]-1)*100};
function setL(l){S.lang=l;save();draw()}function rst(){S=fresh();q="";favOnly=false;save();draw()}
function tick(){ST.forEach(([s])=>{const a=S.px[s],p=+(a[a.length-1]*(1+(Math.random()-0.5)*0.024)).toFixed(3);a.push(p);if(a.length>24)a.shift()});save();draw()}
function spark(s){const a=S.px[s],mn=Math.min(...a),mx=Math.max(...a)||1,r=mx-mn||1,pts=a.map((v,i)=>(i*65/(a.length-1)).toFixed(1)+","+(20-(v-mn)/r*18).toFixed(1)).join(" ");return `<svg width="65" height="22" viewBox="0 0 65 22" aria-hidden="true"><polyline points="${pts}" fill="none" stroke="${chgp(s)>=0?"var(--up)":"var(--dn)"}" stroke-width="1.8"/></svg>`}
function lst(){const R=ST.filter(([s,n])=>(s+" "+n).toLowerCase().includes(q.toLowerCase())&&(!favOnly||S.fav.includes(s)));
if(!R.length)return `<div class="empty m">${t("nm")}</div>`;
return `<div class="w"><table><thead><tr><th></th><th>${t("stk")}</th><th>${t("px")}</th><th>${t("chg")}</th><th></th><th></th></tr></thead><tbody>${R.map(([s,n])=>{const c=chgp(s);return `<tr><td><button class="st" aria-label="${t("fav")} ${s}" onclick="fv('${s}')">${S.fav.includes(s)?"★":"☆"}</button></td><td class="sy">${s}<small class="m">${n}</small></td><td>${nf(last(s))} TND</td><td><span class="b ${c>=0?"u":"d"}">${c>=0?"+":""}${nf(c,2)} %</span></td><td>${spark(s)}</td><td><button class="p" onclick="op('${s}')">${t("trd")}</button></td></tr>`}).join("")}</tbody></table></div>`}
function fv(s){const i=S.fav.indexOf(s);i<0?S.fav.push(s):S.fav.splice(i,1);save();$("lst").innerHTML=lst()}
function tv(){return Object.entries(S.pos).reduce((a,[s,p])=>a+p.q*last(s),0)}
function mkt(){return `<div class="row" style="margin-bottom:.7rem"><input style="max-width:280px" type="search" placeholder="${t("srch")}" value="${q.replace(/"/g,"")}" oninput="q=this.value;$('lst').innerHTML=lst()" aria-label="${t("srch")}"><button class="${favOnly?"on":""}" aria-pressed="${favOnly}" onclick="favOnly=!favOnly;draw()">☆ ${t("fav")}</button></div><div class="c" id="lst">${lst()}</div>`}
function pfo(){const P=Object.entries(S.pos).filter(([,p])=>p.q>0),T2=tv(),inv=P.reduce((a,[,p])=>a+p.q*p.avg,0),pl=T2-inv;
return `<div class="g"><div class="c"><small>${t("tot")}</small><span class="big">${nf(S.cash+T2)} TND</span></div><div class="c"><small>${t("cash")}</small><span class="big">${nf(S.cash)} TND</span><button class="p" style="margin-top:.5rem" onclick="fd()">${t("fund")}</button></div><div class="c"><small>${t("c1")} · ${t("pl")}</small><span class="big ${pl>=0?"u":"d"}">${pl>=0?"+":""}${nf(pl)} TND</span></div></div>
<div class="c" style="margin-top:.7rem"><b>${t("pos")}</b>${P.length?`<div class="w"><table><thead><tr><th>${t("stk")}</th><th>${t("qty")}</th><th>${t("avg")}</th><th>${t("px")}</th><th>${t("val")}</th><th>${t("pl")}</th></tr></thead><tbody>${P.map(([s,p])=>{const g=(last(s)-p.avg)*p.q;return `<tr><td class="sy">${s}</td><td>${p.q}</td><td>${nf(p.avg)}</td><td>${nf(last(s))}</td><td>${nf(p.q*last(s))}</td><td class="${g>=0?"u":"d"}">${g>=0?"+":""}${nf(g)}</td></tr>`}).join("")}</tbody></table></div>`:`<div class="empty m">${t("nopos")}</div>`}</div>`}
function ords(){return `<div class="c">${S.ord.length?`<div class="w"><table><thead><tr><th>${t("dt")}</th><th>${t("ty")}</th><th>${t("dl")}</th><th>${t("stt")}</th></tr></thead><tbody>${S.ord.map(o=>`<tr><td>${new Date(o.t).toLocaleString(S.lang=="ar"?"ar-TN":"fr-TN")}</td><td>${o.k=="dep"?t("dep"):t(o.k)}</td><td>${o.k=="dep"?nf(o.a)+" TND":o.q+" × "+o.s+" @ "+nf(o.p)}</td><td><span class="b u">${t("done")}</span></td></tr>`).join("")}</tbody></table></div>`:`<div class="empty m">${t("noord")}</div>`}</div>`}
let side="buy",sym="BIAT";
function op(s){sym=s||sym;side="buy";odr("")}
function odr(err){const q0=$("oq")?$("oq").value:"10",d=$("dg");d.innerHTML=`<b>${t("trd")}</b><div class="row" style="margin-top:.6rem"><button class="${side=="buy"?"on":""}" onclick="side='buy';odr('')">${t("buy")}</button><button class="${side=="sell"?"on":""}" onclick="side='sell';odr('')">${t("sell")}</button></div>
<label for="os">${t("stk")}</label><select id="os" onchange="sym=this.value;es()">${ST.map(([s,n])=>`<option value="${s}" ${s==sym?"selected":""}>${s} · ${n}</option>`).join("")}</select>
<label for="oq">${t("qty")}</label><input id="oq" type="number" min="1" step="1" value="${q0}" oninput="es()"><p>${t("est")} : <b id="oe"></b></p><div class="e" role="alert" id="oer">${err}</div>
<div class="row"><button class="p" onclick="go()">${t("ok")}</button><button onclick="$('dg').close()">${t("no")}</button></div>`;es();if(!d.open)d.showModal()}
function es(){const n=Number($("oq").value);$("oe").textContent=n>0?nf(n*last(sym))+" TND":"— TND"}
function go(){const n=Number($("oq").value),p=last(sym);if(!Number.isInteger(n)||n<1)return odr(t("e1"));if(n>1e6)return odr(t("e5"));const c=n*p,h=(S.pos[sym]||{q:0}).q;
if(side=="buy"){if(c>S.cash)return odr(t("e2")+nf(c-S.cash)+" TND");const o=S.pos[sym]||{q:0,avg:0};S.pos[sym]={q:o.q+n,avg:(o.q*o.avg+c)/(o.q+n)};S.cash-=c}
else{if(n>h)return odr(t("e3")+h+" "+sym);S.pos[sym].q-=n;S.cash+=c}
S.ord.unshift({t:Date.now(),k:side,s:sym,q:n,p});save();$("dg").close();tab="od";draw()}
function fd(){$("dg").innerHTML=`<b>${t("fund")}</b><p class="m">${t("card")}</p><label for="fa">${t("amt")}</label><input id="fa" type="number" min="10" max="5000" step="any" value="500"><p class="m">${t("cn")}</p><div class="e" role="alert" id="fe"></div><div class="row"><button class="p" onclick="fok()">${t("conf")}</button><button onclick="$('dg').close()">${t("no")}</button></div>`;$("dg").showModal()}
function fok(){const a=Number($("fa").value);if(!isFinite(a)||a<10||a>5000)return $("fe").textContent=t("e4");S.cash+=a;S.ord.unshift({t:Date.now(),k:"dep",a});save();$("dg").close();draw()}
function draw(){const l=S.lang;document.documentElement.lang=l;document.documentElement.dir=l=="ar"?"rtl":"ltr";$("ban").textContent=t("demo");$("bt").textContent=t("tick");$("br2").textContent=t("rst");$("ft").textContent=t("ft");
$("nav").innerHTML=[["mk","mk"],["pf","pf"],["od","od"]].map(([k,x])=>`<button class="${tab==k?"on":""}" onclick="tab='${k}';draw()">${t(x)}</button>`).join("");
$("app").innerHTML=tab=="mk"?mkt():tab=="pf"?pfo():ords()}
load();draw();
</script></body></html>

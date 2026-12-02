<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Homes</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css">
<style>
:root{--bg:#EEF3F0;--sf:#fff;--ink:#10281F;--mu:#5B6F66;--ln:#D3DED8;--br:#0F5C43;--bi:#fff;--ac:#FFC727;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0C1713;--sf:#14241D;--ink:#E8F1EC;--mu:#9BB0A6;--ln:#26392F;--br:#3DBB8A;--bi:#052016;color-scheme:dark}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.45 system-ui,sans-serif}
header{display:flex;align-items:center;gap:8px;padding:10px 14px;background:var(--br);color:var(--bi);position:sticky;top:0}
header b{font-size:22px;flex:1}button{font:inherit;cursor:pointer}
.hb{background:none;border:1.5px solid currentColor;color:inherit;border-radius:99px;padding:5px 12px;font-weight:600}
.hb.on{background:var(--ac);border-color:var(--ac);color:#2A2100}
main{max-width:640px;margin:0 auto;padding:14px}
.card{display:flex;gap:12px;background:var(--sf);border:1px solid var(--ln);border-radius:14px;padding:10px;margin-bottom:10px}
.card img{width:88px;height:88px;object-fit:cover;border-radius:10px}
.price{font-weight:700}.mu{color:var(--mu);font-size:13px}
.seg{display:flex;gap:6px;margin-bottom:12px}
input,select{width:100%;padding:11px;border:1.5px solid var(--ln);border-radius:10px;background:var(--sf);color:var(--ink);font:inherit;margin:4px 0 10px}
label{font-weight:600;font-size:13px}
.btn{width:100%;border:0;border-radius:12px;padding:13px;font-weight:700;background:var(--br);color:var(--bi);margin-top:6px}
.btn.alt{background:var(--ac);color:#2A2100}
#map{height:300px;border-radius:14px;margin-bottom:12px;z-index:0}#pm{height:240px;border-radius:14px;margin-bottom:12px;z-index:0}
.pin{background:#FFC727;color:#2A2100;font-weight:700;padding:3px 9px;border-radius:99px;border:2px solid #fff;white-space:nowrap;transform:translate(-50%,-100%);box-shadow:0 1px 4px rgba(0,0,0,.4)}
.pinG{background:#FFC727;color:#2A2100;font-weight:700;padding:3px 9px;border-radius:99px;border:2px solid #fff;white-space:nowrap;box-shadow:0 1px 4px rgba(0,0,0,.4)}
.modal{position:fixed;inset:0;background:rgba(0,0,0,.5);display:none;align-items:flex-end;justify-content:center;z-index:1000}.modal.open{display:flex}
.panel{background:var(--sf);width:100%;max-width:560px;max-height:90%;overflow:auto;border-radius:20px 20px 0 0;padding:18px}
.panel h2{margin:0 0 4px}.x{float:right;border:0;background:var(--bg);color:var(--ink);width:36px;height:36px;border-radius:50%}
.gal{display:flex;gap:8px;overflow-x:auto;scroll-snap-type:x mandatory;margin:10px 0}.gal img{width:85%;max-width:340px;height:200px;object-fit:cover;border-radius:12px;scroll-snap-align:start;flex:none}
.tag{display:inline-block;border-radius:6px;padding:1px 8px;font-size:12px;font-weight:600;margin:4px 4px 0 0;background:var(--bg)}
.msgs{height:40vh;overflow:auto;display:flex;flex-direction:column;gap:6px;margin:10px 0}.m{align-self:flex-start;background:var(--bg);padding:8px 12px;border-radius:14px;max-width:80%}.m.me{align-self:flex-end;background:var(--br);color:var(--bi)}
.sm{width:auto;padding:8px 14px;margin:6px 6px 0 0}
#toast{position:fixed;left:50%;bottom:24px;transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:12px;display:none;max-width:90%}
</style></head><body>
<header><b>Homes</b><button class="hb on" data-v="ex">Explore</button><button class="hb" data-v="ho">Host</button><button class="hb" data-v="in">Inbox</button><button class="hb" id="au">Log in</button></header>
<main id="v"></main><div class="modal" id="md"><div class="panel" id="pn"></div></div><div id="toast"></div>
<!-- supabase-js v2; if this script fails to load, tell me and I will change the version -->
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.58.0/dist/umd/supabase.js"></script>
<script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
const sb=supabase.createClient('https://kzakyzmayzfjhzxetzit.supabase.co','sb_publishable_Z7uJ3Fgr9wfqeDanZtZkaA_J9znVUgR');
const $=s=>document.querySelector(s),esc=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const kes=p=>'KES '+Number(p).toLocaleString('en-KE');
const fk=p=>p>=1e6?(p/1e6).toFixed(1).replace('.0','')+'M':p>=1000?(p/1000).toFixed(1).replace('.0','')+'k':p;
const tiles=()=>L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'&copy; OpenStreetMap contributors'});
let M=null,DOT=null,PINS=[],GP=null,GM=null,WID=null,LAST=null;
const GKEY=''; /* Paste your Google Maps API key between the quotes. Empty = free OpenStreetMap map. */
window.gm_authFailure=()=>toast('Google Maps rejected the key. Check the key and its allowed websites.');
function gLoad(){return GP||(GP=new Promise((res,rej)=>{window.gmReady=res;const s=document.createElement('script');s.src='https://maps.googleapis.com/maps/api/js?key='+encodeURIComponent(GKEY)+'&loading=async&v=weekly&callback=gmReady';s.onerror=rej;document.head.appendChild(s)}))}
const hv=(a,b)=>{const r=Math.PI/180,x=(b[1]-a[1])*r*Math.cos((a[0]+b[0])*r/2),y=(b[0]-a[0])*r;return 6371*Math.hypot(x,y)};
let U=null,view='ex',T='bnb',me=[-1.2864,36.8172],PIN=null;
function toast(m){const e=$('#toast');e.textContent=m;e.style.display='block';clearTimeout(toast.h);toast.h=setTimeout(()=>e.style.display='none',4000)}

sb.auth.onAuthStateChange((_e,s)=>{U=s?.user||null;$('#au').textContent=U?'Log out':'Log in';show()});
$('#au').onclick=()=>U?sb.auth.signOut():go('ho');
document.querySelectorAll('[data-v]').forEach(b=>b.onclick=()=>go(b.dataset.v));
function go(v){view=v;document.querySelectorAll('[data-v]').forEach(b=>b.classList.toggle('on',b.dataset.v===v));show()}
function show(){view==='ex'?explore():view==='in'?inbox():host()}

/* ---------- Explore: real listings near you ---------- */
function explore(){
  $('#v').innerHTML=`<div class="seg">${[['bnb','Stays'],['rent','Rent'],['buy','Buy']].map(([k,n])=>`<button class="hb ${T===k?'on':''}" style="color:var(--ink)" data-t="${k}">${n}</button>`).join('')}<button class="hb" id="lc" style="color:var(--ink)">\u{1F4CD} Near me</button></div><div id="map"></div><div id="ls"></div>`;
  document.querySelectorAll('[data-t]').forEach(b=>b.onclick=()=>{T=b.dataset.t;document.querySelectorAll('[data-t]').forEach(x=>x.classList.toggle('on',x===b));load()});
  $('#lc').onclick=()=>navigator.geolocation?.getCurrentPosition(p=>{me=[p.coords.latitude,p.coords.longitude];load()},()=>toast('Allow location access to see homes near you.'));
  load();track();
}
async function load(){
  const el=$('#ls');el.textContent='Loading\u2026';
  const {data,error}=await sb.rpc('nearby_listings',{lat:me[0],lng:me[1],radius_km:15,ltype:T});
  drawMap(error?[]:data);
  if(error)return el.textContent='Could not load homes: '+error.message;
  if(!data.length)return el.innerHTML='<p class="mu">No approved homes within 15 km yet. Add one from the Host tab, then approve it in Supabase.</p>';
  const {data:ph}=await sb.from('listing_media').select('listing_id,storage_path').in('listing_id',data.map(d=>d.id)).eq('kind','photo').order('sort');
  const pic={};(ph||[]).forEach(p=>{if(!pic[p.listing_id])pic[p.listing_id]=sb.storage.from('listing-photos').getPublicUrl(p.storage_path).data.publicUrl});
  el.innerHTML=data.map(l=>`<div class="card" onclick="openL('${l.id}')" style="cursor:pointer">${pic[l.id]?`<img src="${pic[l.id]}" alt="">`:''}<div><b>${esc(l.title)}</b><div class="price">${kes(l.price_kes)}</div><div class="mu">${l.distance_km.toFixed(1)} km \u00b7 ${l.vacant?'Vacant now':'Occupied'}${l.verified?' \u00b7 Verified':''}</div></div></div>`).join('');
}

function drawMap(rows){
  if(GKEY)return drawG(rows);
  if(!window.L){$('#map').innerHTML='<p class="mu" style="padding:12px">The map could not load. Check your internet connection.</p>';return}
  if(M)M.remove();
  M=L.map('map').setView(me,13);tiles().addTo(M);
  DOT=L.circleMarker(me,{radius:8,color:'#fff',weight:3,fillColor:'#2F7BEA',fillOpacity:1}).addTo(M).bindTooltip('You');
  const pts=[me];
  rows.forEach(l=>{const p=[l.latitude,l.longitude];pts.push(p);
    L.marker(p,{icon:L.divIcon({className:'',html:'<div class="pin">'+fk(l.price_kes)+'</div>',iconSize:[0,0]})}).addTo(M).bindPopup('<b>'+esc(l.title)+'</b><br>'+kes(l.price_kes)+'<br><a href="#" onclick="openL(\''+l.id+'\');return false">View details</a>')});
  if(rows.length)M.fitBounds(pts,{padding:[30,30],maxZoom:15});
}

async function drawG(rows){
  try{await gLoad();const {AdvancedMarkerElement}=await google.maps.importLibrary('marker'),c={lat:me[0],lng:me[1]};
    if(!GM||!GM.getDiv().isConnected){GM=new google.maps.Map($('#map'),{center:c,zoom:14,mapId:'DEMO_MAP_ID',clickableIcons:false});DOT=null;PINS=[]}
    PINS.forEach(m=>{m.map=null});PINS=[];
    if(DOT)DOT.position=c;else{const d=document.createElement('div');d.style.cssText='width:16px;height:16px;border-radius:50%;background:#2F7BEA;border:3px solid #fff;box-shadow:0 0 0 3px rgba(47,123,234,.35)';DOT=new AdvancedMarkerElement({map:GM,position:c,content:d,title:'You'})}
    const b=new google.maps.LatLngBounds(c,c),iw=new google.maps.InfoWindow();
    rows.forEach(l=>{const q={lat:l.latitude,lng:l.longitude},e=document.createElement('div');e.className='pinG';e.textContent=fk(l.price_kes);
      const m=new AdvancedMarkerElement({map:GM,position:q,content:e,title:l.title});
      m.addListener('click',()=>{iw.setContent('<b>'+esc(l.title)+'</b><br>'+kes(l.price_kes)+'<br><a href="#" onclick="openL(\''+l.id+'\');return false">View details</a>');iw.open({map:GM,anchor:m})});PINS.push(m);b.extend(q)});
    if(rows.length)GM.fitBounds(b,40);else GM.setCenter(c);
  }catch(e){$('#map').innerHTML='<p class="mu" style="padding:12px">Google Maps could not load. Check the key.</p>'}
}
async function hostG(){
  try{await gLoad();const {AdvancedMarkerElement}=await google.maps.importLibrary('marker'),c=PIN?{lat:PIN.lat,lng:PIN.lng}:{lat:me[0],lng:me[1]};
    const map=new google.maps.Map($('#pm'),{center:c,zoom:PIN?18:15,mapId:'DEMO_MAP_ID',clickableIcons:false});let mk=null;
    const set=ll=>{PIN={lat:ll.lat,lng:ll.lng};$('#ps').textContent='Pinned: '+PIN.lat.toFixed(5)+', '+PIN.lng.toFixed(5);
      if(mk)mk.position=ll;else{mk=new AdvancedMarkerElement({map,position:ll,gmpDraggable:true});mk.addListener('dragend',e=>set({lat:e.latLng.lat(),lng:e.latLng.lng()}))}};
    if(PIN)set(c);map.addListener('click',e=>set({lat:e.latLng.lat(),lng:e.latLng.lng()}));
    window.setPin=ll=>{set(ll);map.setCenter(ll);map.setZoom(18)};
  }catch(e){$('#pm').innerHTML='<p class="mu" style="padding:12px">Google Maps could not load. Check the key.</p>'}
}
/* Live location: the blue dot follows you; homes reload after you move about 300 m */
function stopTrack(){if(WID!=null){navigator.geolocation.clearWatch(WID);WID=null}}
function track(){stopTrack();LAST=null;if(!navigator.geolocation)return;
  WID=navigator.geolocation.watchPosition(p=>{const n=[p.coords.latitude,p.coords.longitude];
    if(!LAST||hv(LAST,n)>.3){me=n;LAST=n;load()}
    else{me=n;if(DOT){if(GKEY)DOT.position={lat:n[0],lng:n[1]};else DOT.setLatLng(n)}}},
    ()=>toast('Allow location access so the map can follow you.'),{enableHighAccuracy:true,maximumAge:10000,timeout:20000})}

/* ---------- Host: log in, then add a listing ---------- */
function host(){stopTrack();
  if(!U)return $('#v').innerHTML=`<h2>Log in to list a home</h2><label for="em">Email</label><input id="em" type="email" autocomplete="email"><label for="pw">Password (6+ characters)</label><input id="pw" type="password" autocomplete="current-password"><button class="btn" id="li">Log in</button><button class="btn alt" id="su">Create account</button>`,
    $('#li').onclick=async()=>{const {error}=await sb.auth.signInWithPassword({email:$('#em').value.trim(),password:$('#pw').value});if(error)toast(error.message)},
    $('#su').onclick=async()=>{const {data,error}=await sb.auth.signUp({email:$('#em').value.trim(),password:$('#pw').value});if(error)return toast(error.message);toast(data.session?'Account created.':'Check your email to confirm your account, then log in.')};
  $('#v').innerHTML=`<h2>List a home</h2><label for="ty">Type</label><select id="ty"><option value="bnb">BnB (per night)</option><option value="rent">Rent (per month)</option><option value="buy">For sale</option></select>
<label for="ti">Title</label><input id="ti" placeholder="e.g. Bright 1BR near the stage"><label for="ar">Area</label><input id="ar" placeholder="e.g. Kilimani">
<label for="pr">Price (KES)</label><input id="pr" type="number" inputmode="numeric"><label for="bd">Bedrooms (0 = studio)</label><input id="bd" type="number" value="1" min="0">
<label for="lm">Landmark and directions</label><input id="lm" placeholder="e.g. Behind Naivas, 5 min from the stage">
<label>Location</label><button class="btn alt" id="pn" type="button">\u{1F4CD} Pin my current location</button><div class="mu" id="ps" style="margin:6px 0 10px">${PIN?'Pinned: '+PIN.lat.toFixed(5)+', '+PIN.lng.toFixed(5):'Stand at the house, tap the button, or tap the map to place the pin.'}</div><div id="pm"></div>
<label for="ph">Photos (up to 5)</label><input id="ph" type="file" accept="image/*" multiple><button class="btn" id="sb">Submit listing</button><h2>Your listings</h2><div id="my"></div>`;
  window.setPin=null;
  if(GKEY)hostG();else if(window.L){if(M)M.remove();const c=PIN?[PIN.lat,PIN.lng]:me;M=L.map('pm').setView(c,PIN?17:13);tiles().addTo(M);let mk=null;
    const set=ll=>{PIN={lat:ll.lat,lng:ll.lng};$('#ps').textContent='Pinned: '+PIN.lat.toFixed(5)+', '+PIN.lng.toFixed(5);
      if(mk)mk.setLatLng(ll);else{mk=L.marker(ll,{draggable:true}).addTo(M);mk.on('dragend',()=>set(mk.getLatLng()))}};
    if(PIN)set({lat:PIN.lat,lng:PIN.lng});M.on('click',e=>set(e.latlng));window.setPin=set}
  $('#pn').onclick=()=>navigator.geolocation?.getCurrentPosition(p=>{PIN={lat:p.coords.latitude,lng:p.coords.longitude};if(window.setPin){setPin(PIN);if(M&&M.setView)M.setView([PIN.lat,PIN.lng],17)}$('#ps').textContent='Pinned: '+PIN.lat.toFixed(5)+', '+PIN.lng.toFixed(5)+' (\u00b1'+Math.round(p.coords.accuracy)+' m)'},()=>$('#ps').textContent='Allow location access to pin the home.',{enableHighAccuracy:true,timeout:15000});
  $('#sb').onclick=submit;mine();
}
async function mine(){const {data}=await sb.from('listings').select('title,status,price_kes').eq('host_id',U.id).order('created_at',{ascending:false});
  $('#my').innerHTML=(data||[]).map(l=>`<div class="card"><div><b>${esc(l.title)}</b><div class="mu">${kes(l.price_kes)} \u00b7 ${l.status}</div></div></div>`).join('')||'<p class="mu">Nothing listed yet.</p>'}
const shrink=f=>new Promise(r=>{const fr=new FileReader();fr.onload=()=>{const im=new Image();im.onload=()=>{const k=Math.min(1,1000/Math.max(im.width,im.height)),c=document.createElement('canvas');c.width=im.width*k;c.height=im.height*k;c.getContext('2d').drawImage(im,0,0,c.width,c.height);c.toBlob(r,'image/jpeg',.75)};im.src=fr.result};fr.readAsDataURL(f)});
async function submit(){
  const title=$('#ti').value.trim(),price=+$('#pr').value;
  if(!title||!price)return toast('Add a title and a price.');
  if(!PIN)return toast('Pin the home\u2019s location first.');
  $('#sb').disabled=true;
  await sb.from('profiles').update({is_host:true}).eq('id',U.id);
  const {data:l,error}=await sb.from('listings').insert({host_id:U.id,type:$('#ty').value,title,area:$('#ar').value.trim()||'Nairobi',landmark:$('#lm').value.trim(),price_kes:price,bedrooms:+$('#bd').value,location:`SRID=4326;POINT(${PIN.lng} ${PIN.lat})`,location_pinned:true}).select('id').single();
  if(error){$('#sb').disabled=false;return toast('Could not save: '+error.message)}
  let i=0;for(const f of [...$('#ph').files].slice(0,5)){const path=`${U.id}/${l.id}/${i}.jpg`,up=await sb.storage.from('listing-photos').upload(path,await shrink(f),{contentType:'image/jpeg'});
    if(up.error)toast('Photo upload failed: '+up.error.message);else await sb.from('listing_media').insert({listing_id:l.id,kind:'photo',storage_path:path,sort:i});i++}
  PIN=null;toast('Submitted. It goes live after approval.');host();
}
/* ---------- Listing page, chat, booking requests, inbox ---------- */
let CV=null,CT=null;
const openM=html=>{$('#pn').innerHTML=html;$('#md').classList.add('open')};
function closeM(){$('#md').classList.remove('open');clearInterval(CT);CV=null}
$('#md').onclick=e=>{if(e.target.id==='md')closeM()};
function need(){if(U)return true;closeM();go('ho');toast('Log in first.');return false}

async function openL(id){
  openM('<p class="mu">Loading\u2026</p>');
  const {data:l,error}=await sb.from('listings').select('id,host_id,type,title,description,area,landmark,price_kes,deposit_kes,charges_note,bedrooms,amenities,vacant,verified').eq('id',id).single();
  if(error)return openM('<button class="x" onclick="closeM()">\u2715</button><p>Could not open this home: '+esc(error.message)+'</p>');
  const [{data:ph},{data:ct}]=await Promise.all([sb.from('listing_media').select('storage_path').eq('listing_id',id).eq('kind','photo').order('sort'),sb.from('listing_contacts').select('whatsapp').eq('listing_id',id).maybeSingle()]);
  const imgs=(ph||[]).map(x=>sb.storage.from('listing-photos').getPublicUrl(x.storage_path).data.publicUrl),own=U&&U.id===l.host_id,unit=l.type==='bnb'?' / night':l.type==='rent'?' / month':'';
  const wa=ct&&ct.whatsapp?`<a class="btn" style="display:block;text-align:center;text-decoration:none;background:#25D366;color:#073B1A" href="https://wa.me/${ct.whatsapp}?text=${encodeURIComponent('Hi, I found "'+l.title+'" on Homes. Can we do a video call so I can see the house?')}" target="_blank" rel="noopener">Video call on WhatsApp</a>`:'<p class="mu">The host\u2019s WhatsApp number is shown to ID-verified guests.</p>';
  openM(`<button class="x" onclick="closeM()" aria-label="Close">\u2715</button><h2>${esc(l.title)}</h2>
  <div class="gal">${imgs.map(s=>`<img src="${s}" alt="">`).join('')||'<p class="mu">No photos yet.</p>'}</div>
  <div class="price" style="font-size:18px">${kes(l.price_kes)}${unit}</div>
  <div class="mu">${esc(l.area)} \u00b7 ${l.bedrooms?l.bedrooms+' bedroom(s)':'Studio'} \u00b7 ${l.vacant?'Vacant now':'Occupied'}${l.verified?' \u00b7 Verified':''}</div>
  ${l.landmark?`<p>\u{1F4CD} ${esc(l.landmark)}</p>`:''}${l.description?`<p>${esc(l.description)}</p>`:''}
  ${l.type==='rent'&&l.deposit_kes?`<p class="mu">Deposit: ${kes(l.deposit_kes)}${l.charges_note?' \u00b7 '+esc(l.charges_note):''}</p>`:''}
  <div>${(l.amenities||[]).map(a=>`<span class="tag">${esc(a)}</span>`).join('')}</div>
  ${own?'<p class="mu">This is your listing.</p>':`<button class="btn" onclick="openChat('${id}')">Chat with host</button><button class="btn" style="background:#FFC727;color:#2A2100" onclick="openBook('${id}')">${l.type==='bnb'?'Request to book':'Request a viewing'}</button>${wa}`}`);
}

async function openChat(lid){
  if(!need())return;
  let {data:c}=await sb.from('conversations').select('id').eq('listing_id',lid).eq('seeker_id',U.id).maybeSingle();
  if(!c){const {data:h}=await sb.from('listings').select('host_id').eq('id',lid).single();
    const r=await sb.from('conversations').insert({listing_id:lid,seeker_id:U.id,host_id:h.host_id}).select('id').single();
    if(r.error)return toast(r.error.message);c=r.data}
  chatView(c.id);
}
function chatView(cid){
  CV=cid;openM('<button class="x" onclick="closeM()" aria-label="Close">\u2715</button><h2>Chat</h2><div id="msgs" class="msgs"></div><div style="display:flex;gap:6px"><input id="cm" placeholder="Type a message" style="margin:0"><button class="btn" id="cs" style="width:auto;margin:0;padding:0 18px">Send</button></div><p class="mu">Messages refresh every few seconds.</p>');
  $('#cs').onclick=sendMsg;$('#cm').onkeydown=e=>{if(e.key==='Enter')sendMsg()};pollMsgs();clearInterval(CT);CT=setInterval(pollMsgs,4000);
}
async function pollMsgs(){
  const el=$('#msgs');if(!CV||!el)return;
  const {data}=await sb.from('messages').select('sender_id,body').eq('conversation_id',CV).order('created_at');
  const end=el.scrollTop+el.clientHeight>=el.scrollHeight-20;
  el.innerHTML=(data||[]).map(m=>`<div class="m ${m.sender_id===U.id?'me':''}">${esc(m.body)}</div>`).join('')||'<p class="mu">Say hello.</p>';if(end)el.scrollTop=el.scrollHeight;
}
async function sendMsg(){
  const t=$('#cm').value.trim();if(!t)return;$('#cm').value='';
  const {error}=await sb.from('messages').insert({conversation_id:CV,sender_id:U.id,body:t});if(error)toast(error.message);pollMsgs();
}

async function openBook(id){
  if(!need())return;
  const {data:l}=await sb.from('listings').select('type,title,price_kes,accepted_payments').eq('id',id).single();
  const bnb=l.type==='bnb',cash=(l.accepted_payments||[]).includes('cash');
  openM(`<button class="x" onclick="closeM()" aria-label="Close">\u2715</button><h2>${bnb?'Request to book':'Request a viewing'}</h2><div class="mu">${esc(l.title)}</div>
  ${bnb?`<label for="b1">Check-in date</label><input id="b1" type="date" min="${new Date().toISOString().slice(0,10)}"><label for="b2">Nights</label><input id="b2" type="number" min="1" max="30" value="1">`:`<label for="b1">Viewing date and time</label><input id="b1" type="datetime-local">`}
  <label for="bn">Guest name</label><input id="bn"><label for="bp">Guest phone</label><input id="bp" inputmode="tel" maxlength="10" placeholder="0712345678">
  <label style="display:flex;gap:8px;align-items:center;font-weight:400"><input type="checkbox" id="bm" style="width:auto;margin:0">The guest is under 18. You stay responsible as the booker.</label>
  <p class="mu">${cash?'Payment: cash, at '+(bnb?'check-in':'the viewing')+'. M-Pesa is coming soon.':'This host accepts M-Pesa only, which is not available yet.'}</p>
  <button class="btn" id="bs" ${cash?'':'disabled'}>Send request</button>`);
  $('#bs').onclick=async()=>{
    const d=$('#b1').value,n=+(($('#b2')||{}).value||0),name=$('#bn').value.trim(),ph=$('#bp').value.trim();
    if(!d)return toast('Choose a date.');if(!name||!/^(07|01)\d{8}$/.test(ph))return toast('Add the guest\u2019s name and a phone number like 0712345678.');
    if(bnb&&(n<1||n>30))return toast('Choose 1 to 30 nights.');
    const row={listing_id:id,booker_id:U.id,kind:bnb?'stay':'viewing',guest_name:name,guest_phone:ph,guest_is_minor:$('#bm').checked,payment_method:'cash',amount_kes:bnb?l.price_kes*n:0};
    if(bnb){row.check_in=d;row.nights=n}else row.viewing_at=new Date(d).toISOString();
    $('#bs').disabled=true;const {error}=await sb.from('bookings').insert(row);
    if(error){$('#bs').disabled=false;return toast(/row-level security|42501/i.test(error.code+' '+error.message)?'Your ID isn\u2019t verified yet. Booking needs a verified account.':error.message)}
    closeM();toast('Request sent. The host will confirm.');go('in');
  };
}

async function inbox(){
  stopTrack();
  if(!U)return $('#v').innerHTML='<h2>Inbox</h2><p class="mu">Log in from the Host tab to see your messages and requests.</p>';
  $('#v').innerHTML='<h2>Inbox</h2><p class="mu">Loading\u2026</p>';
  const [b,c]=await Promise.all([sb.from('bookings').select('id,kind,status,guest_name,guest_phone,guest_is_minor,check_in,nights,viewing_at,amount_kes,booker_id,listings(title)').order('created_at',{ascending:false}),sb.from('conversations').select('id,seeker_id,listings(title)')]);
  const rows=b.data||[],when=x=>x.kind==='stay'?x.check_in+', '+x.nights+' night(s)':new Date(x.viewing_at).toLocaleString('en-KE'),
  card=(x,host)=>`<div class="card"><div style="flex:1"><b>${esc(x.listings?.title||'Home')}</b><div class="mu">${x.kind==='stay'?'Booking':'Viewing'} \u00b7 ${esc(when(x))}${x.amount_kes?' \u00b7 '+kes(x.amount_kes)+' cash':''}</div><div class="mu">Guest: ${esc(x.guest_name||'')}${host?' \u00b7 '+esc(x.guest_phone||''):''}${x.guest_is_minor?' (under 18)':''}</div><span class="tag">${x.status}</span>${host&&x.status==='requested'?`<div><button class="btn sm" onclick="setSt('${x.id}','confirmed')">Accept</button><button class="btn sm alt" onclick="setSt('${x.id}','declined')">Decline</button></div>`:''}</div></div>`,
  hostRows=rows.filter(x=>x.booker_id!==U.id),mineRows=rows.filter(x=>x.booker_id===U.id);
  $('#v').innerHTML=`<h2>Inbox</h2><h3>Requests on your homes</h3>${hostRows.map(x=>card(x,true)).join('')||'<p class="mu">None yet.</p>'}<h3>Your requests</h3>${mineRows.map(x=>card(x,false)).join('')||'<p class="mu">None yet.</p>'}<h3>Chats</h3>${(c.data||[]).map(x=>`<div class="card" style="cursor:pointer" onclick="chatView('${x.id}')"><div><b>${esc(x.listings?.title||'Home')}</b><div class="mu">${x.seeker_id===U.id?'Chat with the host':'A guest messaged you'}</div></div></div>`).join('')||'<p class="mu">No chats yet.</p>'}`;
}
async function setSt(id,status){const {error}=await sb.from('bookings').update({status}).eq('id',id);if(error)toast(error.message);inbox()}

show();
</script></body></html>

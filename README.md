<!doctype html><html lang="id"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover"><title>Acak Kosakata</title><meta name="description" content="Tulis daftar kata, lalu tekan Acak. Tanpa database."><link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@600;800&family=Atkinson+Hyperlegible:wght@400;700&display=swap"><style>
:root{--bg:#eef2fb;--card:#fff;--fg:#17204a;--muted:#59628a;--line:#c9d1ea;--accent:#3346d3;--on:#fff}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#10142b;--card:#1a2042;--fg:#eef0ff;--muted:#a6aed6;--line:#353e70;--accent:#93a2ff;--on:#10142b;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#10142b;--card:#1a2042;--fg:#eef0ff;--muted:#a6aed6;--line:#353e70;--accent:#93a2ff;--on:#10142b;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.5 "Atkinson Hyperlegible",system-ui,sans-serif;padding-left:max(12px,env(safe-area-inset-left,0px));padding-right:max(12px,env(safe-area-inset-right,0px));padding-block:16px}
main{width:100%;max-width:960px;margin:auto;display:grid;gap:14px}
header{padding-inline:2px}
h1,h2{font-family:"Bricolage Grotesque",system-ui,sans-serif;margin:0;line-height:1.15}
h1{font-size:1.6rem;font-weight:800}
h2{font-size:1.05rem;font-weight:600}
p{margin:0}
.muted{color:var(--muted);font-size:.875rem}
section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px;min-width:0;display:grid;gap:12px;align-content:start}
.stage{text-align:center;justify-items:center}
.stage h2{width:100%;text-align:left}
.daftar-wrap{display:flex;height:280px;min-height:220px;width:100%;resize:vertical;overflow:hidden;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
.daftar-wrap:focus-within{outline:3px solid var(--accent);outline-offset:2px}
#nomor{user-select:none;overflow:hidden;border-right:1px solid var(--line);padding:8px;text-align:right;font-size:16px;line-height:24px;color:var(--muted);font-variant-numeric:tabular-nums}
#nomor::after{content:"";display:block;height:16px}
#daftar{flex:1;min-width:0;height:100%;resize:none;overflow:auto;white-space:pre;border:0;background:transparent;padding:8px 10px;font:inherit;font-size:16px;line-height:24px;color:var(--fg);outline:none}
.opts{display:flex;width:100%;flex-direction:column;align-items:flex-start;gap:10px;font-size:.875rem}
.opts label{display:flex;align-items:center;gap:8px;text-align:left}
.opts label.check{cursor:pointer}
input[type=number]{width:5rem;min-height:40px;font:inherit;font-size:16px;color:var(--fg);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:6px 10px}
input[type=checkbox]{width:16px;height:16px;flex-shrink:0;accent-color:var(--accent)}
.btns{display:flex;width:100%;flex-direction:column;gap:10px}
.btns-sub{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:center}
button{font:700 .95rem "Atkinson Hyperlegible",system-ui,sans-serif;min-height:44px;border:1.5px solid var(--accent);background:transparent;color:var(--accent);border-radius:8px;padding:10px 12px;cursor:pointer}
button.utama{width:100%;min-height:48px;background:var(--accent);color:var(--on);font-size:1.15rem;padding:12px 34px}
button.full-sm{width:100%}
button:disabled{opacity:.5;cursor:default}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
#hasil{min-height:130px;width:100%;display:flex;flex-direction:column;gap:6px;align-items:center;justify-content:center;padding-block:8px}
.kata{font:800 clamp(1.25rem,3.5vw,1.85rem)/1.35 "Bricolage Grotesque",system-ui,sans-serif;color:var(--fg);overflow-wrap:anywhere;max-width:100%}
#hasil.satu .kata{font-size:clamp(2rem,10vw,4.5rem);line-height:1.2}
ol{margin:0;padding-left:2rem;max-height:220px;overflow:auto;overflow-wrap:anywhere}
@media (min-width:640px){
  body{padding-left:max(20px,env(safe-area-inset-left,0px));padding-right:max(20px,env(safe-area-inset-right,0px));padding-block:28px}
  main{gap:18px}
  h1{font-size:2.1rem}
  h2{font-size:1.15rem}
  .muted{font-size:.9rem}
  section{padding:20px}
  .daftar-wrap{height:380px}
  #nomor{padding:8px 10px}
  .opts{flex-direction:row;flex-wrap:wrap;align-items:center;justify-content:center;gap:16px;font-size:1rem}
  .btns{flex-direction:row;flex-wrap:wrap;align-items:center;justify-content:center}
  .btns-sub{display:contents}
  button{font-size:1rem;padding:10px 16px}
  button.utama{width:auto;font-size:1.2rem}
  button.full-sm{width:auto}
  #hasil{min-height:170px}
  ol{max-height:260px;padding-left:2.2rem}
}
@media (min-width:1024px){
  .daftar-wrap{height:420px}
}
</style></head><body>
<main>
  <header>
    <h1>Acak Kosakata</h1>
    <p class="muted">Tulis daftar kata, lalu tekan Acak. Tanpa database.</p>
  </header>

  <section>
    <h2>Daftar kata</h2>
    <label class="muted" for="daftar">Satu kata per baris, atau pisahkan dengan koma. Isi awal hanya contoh.</label>
    <div class="daftar-wrap">
      <div id="nomor" aria-hidden="true"></div>
      <textarea id="daftar" spellcheck="false">apel
buku
cahaya
danau
elang
fajar
gunung
harapan
ikan
jendela
kereta
langit
matahari
nelayan
ombak
pelangi
rumah
sepeda
taman
udara</textarea>
    </div>
    <div class="row"><button class="full-sm" id="kosong" type="button">Kosongkan daftar</button></div>
  </section>

  <section class="stage">
    <h2>Hasil acakan</h2>
    <div class="opts">
      <label>Jumlah kata <input id="jumlah" type="number" min="1" value="1"></label>
      <label class="check"><input id="unik" type="checkbox"> <span>Jangan ulangi kata sebelum semua keluar</span></label>
    </div>
    <div class="btns">
      <button class="utama" id="acak" type="button">Acak</button>
      <div class="btns-sub">
        <button id="urut" type="button">Acak urutan semua</button>
        <button id="salin" type="button">Salin hasil</button>
      </div>
    </div>
    <p id="info" class="muted"></p>
    <div id="hasil" class="satu" aria-live="polite"><div class="kata">Siap?</div></div>
  </section>

  <section>
    <h2>Sudah keluar</h2>
    <ol id="riwayat"></ol>
    <div class="row"><button class="full-sm" id="reset" type="button">Ulang dari awal</button></div>
  </section>
</main>
<script>
const $=id=>document.getElementById(id);
let keluar=[], terakhir=[], sibuk=false;
try{const s=localStorage.getItem('daftar'); if(s!==null) $('daftar').value=s;}catch(e){}

const semua=()=>[...new Set($('daftar').value.split(/[\n,;]+/).map(k=>k.trim()).filter(Boolean))];
const sisa=()=>$('unik').checked?semua().filter(k=>!keluar.includes(k)):semua();
function kocok(a){a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}
function tampil(list){
  $('hasil').className=list.length===1?'satu':'';
  $('hasil').replaceChildren(...list.map(k=>{const d=document.createElement('div');d.className='kata';d.textContent=k;return d;}));
}
function segarkanNomor(){
  const n=Math.max(1,$('daftar').value.split('\n').length);
  const frag=document.createDocumentFragment();
  for(let i=1;i<=n;i++){const d=document.createElement('div');d.textContent=i;frag.appendChild(d);}
  $('nomor').replaceChildren(frag);
  $('nomor').scrollTop=$('daftar').scrollTop;
}
function segarkan(msg){
  const list=semua();
  $('info').textContent=msg||($('unik').checked
    ?list.length+' kata di daftar, '+sisa().length+' tersisa di putaran ini'
    :list.length+' kata di daftar, siap diacak terus');
  $('riwayat').replaceChildren(...keluar.map(k=>{const li=document.createElement('li');li.textContent=k;return li;}));
  segarkanNomor();
}
function kunci(v){sibuk=v;['acak','urut','reset','kosong'].forEach(i=>$(i).disabled=v);$('daftar').readOnly=v;}
$('acak').onclick=()=>{
  const all=semua();
  if(!all.length){$('info').textContent='Daftar masih kosong. Tulis kata dulu.';return;}
  const n=Math.min(Math.max(parseInt($('jumlah').value,10)||1,1),all.length);
  const unik=$('unik').checked;
  const selesai=()=>{
    const remaining=unik?all.filter(k=>!keluar.includes(k)):all;
    let picked,nextKeluar,cycleReset=false;
    if(!unik){
      picked=kocok(all).slice(0,n);
      nextKeluar=[...keluar,...picked];
    }else if(remaining.length>=n){
      picked=kocok(remaining).slice(0,n);
      nextKeluar=[...keluar,...picked];
    }else{
      const firstPart=kocok(remaining);
      const needed=n-firstPart.length;
      const refillPool=all.filter(k=>!firstPart.includes(k));
      const secondPart=kocok(refillPool).slice(0,needed);
      picked=[...firstPart,...secondPart];
      nextKeluar=remaining.length===0?[...picked]:[...secondPart];
      cycleReset=true;
    }
    terakhir=picked;keluar=nextKeluar;
    tampil(terakhir);kunci(false);
    segarkan(cycleReset?'Semua kata sudah keluar, putaran baru dimulai otomatis.':null);
  };
  if(matchMedia('(prefers-reduced-motion: reduce)').matches) return selesai();
  const curSisa=sisa();
  const previewPool=unik&&curSisa.length>=n?curSisa:all;
  kunci(true);let i=0;
  const t=setInterval(()=>{tampil(kocok(previewPool).slice(0,n));if(++i>=14){clearInterval(t);selesai();}},70);
};
$('urut').onclick=()=>{
  const a=kocok(semua());
  if(!a.length){$('info').textContent='Daftar masih kosong. Tulis kata dulu.';return;}
  terakhir=a;tampil(a);
};
$('salin').onclick=async()=>{
  if(!terakhir.length){$('info').textContent='Belum ada hasil untuk disalin.';return;}
  try{await navigator.clipboard.writeText(terakhir.join('\n'));$('info').textContent='Hasil disalin.';}
  catch(e){const r=document.createRange();r.selectNodeContents($('hasil'));getSelection().removeAllRanges();getSelection().addRange(r);$('info').textContent='Hasil sudah ditandai, salin secara manual.';}
};
function reset(){keluar=[];terakhir=[];tampil(['Siap?']);segarkan();}
$('reset').onclick=reset;
$('kosong').onclick=()=>{$('daftar').value='';simpan();reset();$('daftar').focus();};
function simpan(){try{localStorage.setItem('daftar',$('daftar').value);}catch(e){}}
$('daftar').oninput=()=>{simpan();segarkan();};
$('daftar').onscroll=()=>{$('nomor').scrollTop=$('daftar').scrollTop;};
$('unik').onchange=()=>segarkan();
segarkan();
</script>
</body></html>

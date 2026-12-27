<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Stempel Dokumen</title>
<style>
:root{--bg:#f1effa;--panel:#fff;--text:#1f1747;--muted:#665f86;--line:#d5d0ea;--brand:#43358f;--accent:#f6c945;color-scheme:light}
@media (prefers-color-scheme:dark){:root{--bg:#18112f;--panel:#241b45;--text:#f3f0ff;--muted:#b7b0d8;--line:#43397a;--brand:#6b59c9;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.5 system-ui,sans-serif}
main{max-width:640px;margin:0 auto;padding:20px 16px 40px}
h1{font:900 2.1rem/1.05 Impact,"Arial Narrow",system-ui,sans-serif;margin:0 0 6px}
p{margin:0 0 16px;color:var(--muted)}
label{display:block;font-weight:600;margin:14px 0 4px}
input,select{width:100%;font:inherit;color:var(--text);background:var(--panel);border:1px solid var(--line);border-radius:8px;padding:10px}
input[type=range],input[type=color]{padding:2px;accent-color:var(--brand)}
input[type=color]{height:42px}
.dua{display:grid;grid-template-columns:1fr 1fr;gap:12px}
canvas{display:block;max-width:100%;margin:18px auto;border-radius:8px;border:1px solid var(--line)}
button{width:100%;font:700 1rem system-ui,sans-serif;background:var(--accent);color:#1f1747;border:0;border-radius:10px;padding:14px;cursor:pointer}
button:disabled{opacity:.45;cursor:default}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
#status{margin-top:10px}
</style>
</head>
<body>
<main>
<h1>Jangan kirim dokumen polosan</h1>
<p>Stempel foto KTP, KK, atau dokumen lain sebelum dikirim. File diproses di perangkat Anda dan tidak diunggah.</p>

<label for="file">Foto atau scan dokumen (JPG/PNG)</label>
<input type="file" id="file" accept="image/*">

<label for="perlu">Keperluan</label>
<input id="perlu" value="SEWA KOS">
<label for="untuk">Ditujukan kepada</label>
<input id="untuk" value="KOS MELATI">
<label for="tgl">Tanggal</label>
<input type="date" id="tgl">

<div class="dua">
<div><label for="warna">Warna</label><input type="color" id="warna" value="#c62828"></div>
<div><label for="alpha">Ketebalan warna</label><input type="range" id="alpha" min="15" max="90" value="45"></div>
<div><label for="ukuran">Ukuran tulisan</label><input type="range" id="ukuran" min="20" max="60" value="34"></div>
<div><label for="jarak">Jarak antarbaris</label><input type="range" id="jarak" min="18" max="50" value="28"></div>
</div>

<canvas id="c" aria-label="Pratinjau dokumen berstempel"></canvas>
<button id="simpan" disabled>Simpan gambar</button>
<p id="status" role="status">Pratinjau memakai kartu contoh. Pilih file untuk menyimpan.</p>
</main>
<script>
const $=id=>document.getElementById(id), c=$('c'), x=c.getContext('2d');
let img=null;
const now=new Date();
$('tgl').value=new Date(now-now.getTimezoneOffset()*60000).toISOString().slice(0,10);

function contoh(){
  c.width=1200;c.height=800;
  x.fillStyle='#c99b62';x.fillRect(0,0,1200,800);
  x.fillStyle='#fdf8ea';x.fillRect(100,120,1000,560);
  x.fillStyle='#43358f';x.fillRect(100,120,1000,120);
  x.fillStyle='#fff';x.font='bold 56px sans-serif';x.fillText('KARTU CONTOH',140,200);
  x.fillStyle='#f6c945';x.fillRect(140,290,260,320);
  x.fillStyle='#1f1747';x.font='bold 42px sans-serif';
  ['0000 0000 0000 0000','BUDI CONTOH','KOTA CONTOH, 01-01-2000','JL. MISALNYA NO. 1','KARYAWAN'].forEach((t,i)=>x.fillText(t,450,330+i*65));
}

function gambar(){
  if(img){
    const s=Math.min(1,2400/Math.max(img.width,img.height));
    c.width=Math.round(img.width*s);c.height=Math.round(img.height*s);
    x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);
    x.drawImage(img,0,0,c.width,c.height);
  }else contoh();

  const tanggal=$('tgl').value?new Date($('tgl').value+'T00:00').toLocaleDateString('id-ID',{day:'numeric',month:'long',year:'numeric'}):'';
  const teks=[$('perlu').value.trim().toUpperCase(),$('untuk').value.trim().toUpperCase(),tanggal].filter(Boolean).join('  •  ');
  if(!teks)return;
  const W=c.width,H=c.height,fs=Math.max(10,W*$('ukuran').value/1200);
  const d=Math.hypot(W,H),baris=fs*$('jarak').value/10;
  x.save();
  x.translate(W/2,H/2);x.rotate(-22*Math.PI/180);
  x.font=`bold ${fs}px Arial, sans-serif`;x.textBaseline='middle';
  x.fillStyle=$('warna').value;x.globalAlpha=$('alpha').value/100;
  const unit=teks+'  •  ',lebar=x.measureText(unit).width;
  let n=0;
  for(let y=-d/2;y<=d/2;y+=baris,n++){
    for(let px=-d/2-((n*lebar*.37)%lebar);px<d/2;px+=lebar)x.fillText(unit,px,y);
  }
  x.restore();
}

$('file').onchange=e=>{
  const f=e.target.files[0];if(!f)return;
  const url=URL.createObjectURL(f),i=new Image();
  i.onload=()=>{img=i;gambar();$('simpan').disabled=false;$('status').textContent='Periksa pratinjau, lalu simpan.';URL.revokeObjectURL(url)};
  i.onerror=()=>{img=null;gambar();$('simpan').disabled=true;$('status').textContent='File tidak bisa dibuka. Gunakan gambar JPG atau PNG.';URL.revokeObjectURL(url)};
  i.src=url;
};
['perlu','untuk','tgl','warna','alpha','ukuran','jarak'].forEach(id=>$(id).oninput=gambar);

$('simpan').onclick=()=>c.toBlob(async b=>{
  const f=new File([b],'dokumen-berstempel.jpg',{type:'image/jpeg'});
  if(/Android|iPhone|iPad/i.test(navigator.userAgent)&&navigator.canShare&&navigator.canShare({files:[f]})){
    try{await navigator.share({files:[f]});return}catch(e){if(e.name==='AbortError')return}
  }
  const a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=f.name;a.click();
  setTimeout(()=>URL.revokeObjectURL(a.href),1000);
  $('status').textContent='Gambar diunduh. Jika tidak muncul, buka file aplikasi ini di browser.';
},'image/jpeg',.92);

gambar();
</script>
</body>
</html>

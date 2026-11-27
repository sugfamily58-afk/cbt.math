Cbt.html  
  
<!DOCTYPE html>  
<html lang="id">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>CBT Bahasa Indonesia Kelas 5</title>  
<style>  
    body { font-family: Arial, sans-serif; background: #f0f4f8; margin: 0; padding: 16px; color: #333; }  
    .top { background: #1e3a8a; color: #fff; padding: 16px; border-radius: 12px; display: flex; justify-content: space-between; align-items: center; font-weight: bold; }  
    .card { background: #fff; padding: 18px; border-radius: 16px; margin-top: 14px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); }  
    .opt { display: block; width: 100%; text-align: left; padding: 12px; margin: 8px 0; border: 2px solid #ddd; border-radius: 12px; background: #fff; font-size: 16px; cursor: pointer; transition: all 0.2s; }  
    .opt:hover { background: #f8fafc; border-color: #cbd5e1; }  
    .opt.sel { background: #dbeafe; border-color: #2563eb; color: #1e40af; font-weight: bold; }  
    input { width: 100%; padding: 10px 12px; border: 2px solid #ddd; border-radius: 10px; margin: 6px 0; font-size: 16px; box-sizing: border-box; }  
    button.submit-btn { background: #16a34a; color: #fff; border: 0; padding: 14px 20px; border-radius: 12px; font-size: 18px; width: 100%; cursor: pointer; font-weight: bold; }  
    button.submit-btn:hover { background: #15803d; }  
    #hasil { font-size: 20px; font-weight: bold; text-align: center; margin-top: 15px; }  
    .grid { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 10px; }  
    .grid button { width: 42px; height: 42px; padding: 0; border: 2px solid #cbd5e1; border-radius: 8px; background: #fff; color: #0f172a; font-size: 14px; font-weight: bold; cursor: pointer; }  
    .grid button.done { background: #22c55e; color: #fff; border-color: #16a34a; }  
    .grid button.active { border-color: #2563eb; background: #eff6ff; }  
    .nav-container { display: flex; justify-content: space-between; margin-top: 15px; gap: 10px; }  
    .nav-btn { flex: 1; padding: 10px; background: #3b82f6; color: white; border: none; border-radius: 10px; font-size: 16px; cursor: pointer; font-weight: bold; }  
    .nav-btn:hover { background: #2563eb; }  
    .nav-btn:disabled { background: #94a3b8; cursor: not-allowed; }  
    .soal-text { font-size: 18px; font-weight: bold; margin-bottom: 15px; color: #1e293b; }  
</style>  
</head>  
<body>  
  
<div class="top">  
    <span>CBT - BAHASA INDONESIA KELAS 5 SD</span>  
    <span id="timer">60:00</span>  
</div>  
  
<div class="card">  
    <label>Nama Lengkap:</label>  
    <input id="nama" placeholder="Tulis namamu...">  
    <label>Kelas:</label>  
    <input id="kelas" placeholder="Contoh: V-A">  
</div>  
  
<div class="card">  
    <b>DAFTAR NOMOR SOAL</b>  
    <div class="grid" id="grid"></div>  
</div>  
  
<div class="card" id="kotak-soal">  
    <div id="soal"></div>  
    <div class="nav-container">  
        <button class="nav-btn" id="prev-btn" onclick="ubahSoal(-1)">Soal Sebelumnya</button>  
        <button class="nav-btn" id="next-btn" onclick="ubahSoal(1)">Soal Berikutnya</button>  
    </div>  
</div>  
  
<div class="card">  
    <button class="submit-btn" onclick="kumpul()">KUMPULKAN & LIHAT NILAI</button>  
    <div id="hasil"></div>  
</div>  
  
<script>  
const pg = [  
    {q:"Daun-daun kelapa itu melambai-lambai tertiup angin pantai. Majasnya?", o:["metafora","personifikasi","hiperbola","asosiasi"], k:1},  
    {q:"Suara tangisan adik menggelegar hingga membelah langit. Majasnya?", o:["hiperbola","personifikasi","metafora","perbandingan"], k:0},  
    {q:"Raja siang mulai bersinar terang. Raja siang termasuk majas?", o:["personifikasi","hiperbola","metafora","sindiran"], k:2},  
    {q:"Alarm di kamarku berteriak membangunkanku. Majasnya?", o:["metafora","hiperbola","personifikasi","ironi"], k:2},  
    {q:"Contoh majas hiperbola adalah?", o:["Bunga mawar tersenyum","Tubuhnya kurus tinggal tulang berbalut kulit","Rina adalah bintang kelas","Ombak berkejar-kejaran"], k:1},  
    {q:"Contoh majas metafora adalah?", o:["Hujan turun deras","Pena menari-nari","Dodi dijuluki kutu buku","Air mata mengalir"], k:2},  
    {q:"Kalimat personifikasi adalah?", o:["Angin malam berbisik lembut","Harga cabai meroket ke langit","Dewi malam menerangi jalan","Ayah banting tulang"], k:0},  
    {q:"Paragraf bersepeda: Ide pokok biasanya terletak di kalimat...?", o:["Utama / Awal paragraf (1)","Penjelas (2)","Penjelas (3)","Akhir paragraf (4)"], k:0},  
    {q:"Ide pendukung yang sesuai untuk paragraf tentang bersepeda adalah?", o:["Sepeda itu mahal","Bersepeda membuat otot kaki kuat","Semua wajib punya sepeda baru","Hanya boleh pagi hari"], k:1},  
    {q:"Ide pokok paragraf tentang sampah plastik umumnya membahas tentang...", o:["Cara daur ulang kreatif","Penyebab banjir bandang","Sampah plastik berbahaya bagi lingkungan","Jenis kantong plastik minimarket"], k:2},  
    {q:"Yang BUKAN merupakan ide pendukung dari bahaya sampah plastik adalah?", o:["Sulit membusuk di dalam tanah","Bisa sebabkan saluran air tersumbat","Bisa dijual sangat mahal seperti emas","Perlu dibatasi penggunaannya"], k:2},  
    {q:"Arti ungkapan 'rendah hati' adalah?", o:["tidak sombong","mudah sedih","pemalu","suka menolong"], k:0},  
    {q:"Arti ungkapan 'banting tulang' adalah?", o:["berolahraga keras","bekerja keras","sering sakit","mudah menyerah"], k:1},  
    {q:"Arti ungkapan 'buah tangan' adalah?", o:["buah segar ranum","kerajinan tangan","oleh-oleh","mainan anak"], k:2},  
    {q:"Arti istilah 'reboisasi' adalah?", o:["penebangan hutan secara liar","penanaman kembali hutan yang gundul","menyiram tanaman hias","membersihkan sampah di hutan"], k:1},  
    {q:"Makna istilah 'irigasi' dalam pertanian adalah?", o:["pengairan sawah","pembasmian hama padi","pemupukan padi organik","panen hasil kebun"], k:0},  
    {q:"Contoh kalimat bermakna denotasi (sebenarnya) adalah?", o:["Adik memetik bunga mawar merah di taman","Lani adalah bunga desa yang disukai","Kakak menjadi tangan kanan ayah","Pencuri itu akhirnya dibawa ke meja hijau"], k:0},  
    {q:"Contoh kalimat bermakna konotasi (kiasan) adalah?", o:["Ibu membeli kambing hitam untuk syukuran","Andi selalu dijadikan kambing hitam dalam masalah itu","Kucing lebat tidur di atas kursi","Adik makan apel merah yang manis"], k:1},  
    {q:"Perhatikan: (1) Tangan kanan Budi sakit terkena bola. (2) Ia adalah tangan kanan bos perusahaan. Analisis makna yang tepat adalah...", o:["(1) konotasi, (2) denotasi","(1) denotasi, (2) konotasi","Keduanya denotasi","Keduanya konotasi"], k:1},  
    {q:"Dalam sebuah teks prosedur langkah-langkah, bagian awal biasanya berisi tentang...", o:["Tujuan atau pengantar pembuatan/melakukan sesuatu","Kesimpulan akhir","Penutup dan saran","Biodata penulis teks"], k:0}  
];  
  
let aktifSoal = 0;  
let jawabanSiswa = new Array(pg.length).fill(null);  
  
// Timer 60 menit mundur  
let waktu = 60 * 60;  
const timerInterval = setInterval(() => {  
    let m = Math.floor(waktu / 60);  
    let s = waktu % 60;  
    document.getElementById("timer").innerText = `${m.toString().padStart(2,'0')}:${s.toString().padStart(2,'0')}`;  
    if (waktu > 0) {  
        waktu--;  
    } else {  
        clearInterval(timerInterval);  
        alert("Waktu habis!");  
        kumpul();  
    }  
}, 1000);  
  
function buatGrid() {  
    const grid = document.getElementById("grid");  
    grid.innerHTML = "";  
    pg.forEach((_, i) => {  
        let btn = document.createElement("button");  
        btn.innerText = i + 1;  
        btn.id = `grid-btn-${i}`;  
        if (jawabanSiswa[i] !== null) btn.classList.add("done");  
        if (i === aktifSoal) btn.classList.add("active");  
        btn.onclick = () => { aktifSoal = i; muatSoal(); };  
        grid.appendChild(btn);  
    });  
}  
  
function muatSoal() {  
    const s = pg[aktifSoal];  
    let html = `<div class="soal-text">Soal ${aktifSoal + 1} dari ${pg.length}<br><br>${s.q}</div>`;  
    s.o.forEach((opsi, idx) => {  
        let selClass = jawabanSiswa[aktifSoal] === idx ? "sel" : "";  
        html += `<button class="opt ${selClass}" onclick="pilih(${idx})">${String.fromCharCode(65 + idx)}. ${opsi}</button>`;  
    });  
    document.getElementById("soal").innerHTML = html;  
  
    // Tombol Navigasi Prev/Next  
    document.getElementById("prev-btn").disabled = aktifSoal === 0;  
    document.getElementById("next-btn").disabled = aktifSoal === pg.length - 1;  
  
    buatGrid();  
}  
  
function pilih(idx) {  
    jawabanSiswa[aktifSoal] = idx;  
    muatSoal();  
}  
  
function ubahSoal(dir) {  
    aktifSoal += dir;  
    if (aktifSoal < 0) aktifSoal = 0;  
    if (aktifSoal >= pg.length) aktifSoal = pg.length - 1;  
    muatSoal();  
}  
  
function kumpul() {  
    let nama = document.getElementById("nama").value.trim();  
    let kelas = document.getElementById("kelas").value.trim();  
  
    if (!nama || !kelas) {  
        alert("Mohon isi Nama dan Kelas terlebih dahulu!");  
        return;  
    }  
  
    let belumJawab = jawabanSiswa.filter(j => j === null).length;  
    if (belumJawab > 0) {  
        let konfirmasi = confirm(`Masih ada ${belumJawab} soal yang belum dijawab. Yakin ingin mengumpulkan?`);  
        if (!konfirmasi) return;  
    }  
  
    clearInterval(timerInterval);  
  
    let benar = 0;  
    pg.forEach((s, i) => {  
        if (jawabanSiswa[i] === s.k) benar++;  
    });  
  
    let nilai = Math.round((benar / pg.length) * 100);  
  
    let hasilDiv = document.getElementById("hasil");  
    hasilDiv.innerHTML = `  
        <div style="background:#f8fafc; padding:20px; border-radius:12px; border:2px solid #cbd5e1; margin-top:15px;">  
            <h3>Hasil Ujian CBT</h3>  
            <p>Nama: ${nama} (${kelas})</p>  
            <p>Jawaban Benar: ${benar} dari ${pg.length}</p>  
            <p style="font-size:24px; color:#16a34a;">Nilai Akhir: ${nilai}</p>  
        </div>  
    `;  
    window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });  
}  
  
// Inisialisasi awal saat halaman dibuka  
muatSoal();  
</script>  
  
</body>  
</html>  

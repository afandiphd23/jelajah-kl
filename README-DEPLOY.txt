JELAJAH KL DARI UDARA v1.2 — ARAHAN DEPLOY (cPanel File Manager)
drfendi studio
================================================================

Fail yang perlu diupload: jelajah-kl-v1.2.zip
(Zip mengandungi index.html dan .htaccess di aras atas zip —
tiada folder tambahan. Saiz zip 25,088 bait, ringan untuk
hosting yang hampir penuh.)

LANGKAH-LANGKAH
---------------
1. Log masuk cPanel, buka File Manager.
2. Masuk folder public_html/jelajah-kl/ (sudah wujud sejak v1.1).
3. Upload jelajah-kl-v1.2.zip ke dalam folder tersebut.
4. Klik kanan zip > Extract, destinasi public_html/jelajah-kl/.
   Fail index.html dan .htaccess lama akan ditindih versi v1.2.
   (Jika .htaccess tidak kelihatan, hidupkan "Show Hidden Files".)
5. Semak kebenaran: folder jelajah-kl 0755, index.html 0644,
   .htaccess 0644.
6. Padam jelajah-kl-v1.2.zip dari hosting selepas extract.
7. Buka Microsoft Edge: https://kliacustoms.net/jelajah-kl/
   Tekan Ctrl+F5 jika paparan lama muncul.
8. Uji: lencana v1.2 pada menu, 6 cuaca (Cerah, Mendung, Hujan,
   Ribut Petir, Kabus, Senja), Mula Terbang, HUD/minimap/gelang,
   tukar cuaca semasa terbang, radio tekan Main (Suria FM lalai),
   tukar stesen, kelantangan, Berhenti.

APA YANG LEBIH REALISTIK DALAM v1.2
----------------------------------
- Fasad kaca prosedural: mullion, slab lantai, pantulan langit
  pepenjuru, tingkap menyala berasingan (emissive) waktu
  senja/hujan/ribut/kabus; 8 palet warna x 3 kelas ketinggian.
- Bumbung bertekstur konkrit + bilik loji/tangki/antena, podium
  dan setback bertingkat pada menara tinggi.
- Skyline lebih padat: ~430 bangunan kluster KLCC/Bukit
  Bintang/KL Sentral + 130 blok rendah pinggir.
- Mercu tanda: Petronas berusuk keluli + skybridge kaki V,
  Merdeka 118 berfaset berlian + spire, Menara KL atas Bukit
  Nanas, TRX Exchange 106, Dayabumi gerbang putih, Telekom
  layar, Troika 3 menara, Four Seasons, Masjid Jamek berkubah,
  Dataran Merdeka + Jalur Gemilang berkibar, neon Bukit
  Bintang, KL Sentral; label nama terapung setiap mercu tanda.
- Jalan asfalt bertekstur dengan garisan lorong, jalan
  pepenjuru + lingkar, kereta bergerak dengan lampu hadapan,
  monorel bertingkat bergerak, lampu jalan menyala ikut cuaca.
- Sungai Klang berliku + tasik KLCC berkilau (specular),
  taman KLCC, ~450 pokok instanced, banjaran Titiwangsa
  bergerigi semula jadi.
- Langit kecerunan shader, matahari berpendar, awan hanyut,
  kabus atmosfera/jarak, bayang matahari lembut (PCFSoft),
  tone mapping ACES, vignette. Senja: matahari rendah oren,
  bayang panjang, lampu kota/tingkap/neon menyala.
- Kapal terbang lebih terperinci: kanopi kaca, stripe, winglet,
  kipas berputar + cakera blur.

KEKAL SAMA
----------
- Misi 8 gelang biru, skor/bonus masa, HUD, minimap, 3 kamera,
  WASD/anak panah/Shift/Ctrl/R/F/C, kayu ria + pendikit telefon.
- 6 cuaca pilihan, tukar semasa terbang; ribut ada kilat+guruh
  +gelora, hujan berzarah ikut kapal.
- Radio live 51 stesen Malaysia, autoplay MATI, Main/Berhenti,
  kelantangan, label Menyambung/Menimbal/LIVE/Gagal.
- Rekod terbaik localStorage pelayar sahaja, dilabel
  "Rekod terbaik (pelayar ini)".

NOTA JUJUR
----------
- Model KL 3D prosedural anggaran susun atur mercu tanda —
  BUKAN peta satelit/Google Earth.
- Satu-satunya panggilan luar: Three.js r128 dari cdnjs +
  stream radio pihak ketiga. Jika CDN/WebGL gagal, mesej
  ralat BM dipaparkan dan butang mula dinyahaktifkan.
- Kualiti adaptif: jika FPS < 24, resolusi diturunkan dan
  bayang dimatikan automatik supaya kekal lancar di telefon.

drfendi studio • Jelajah KL Dari Udara v1.2

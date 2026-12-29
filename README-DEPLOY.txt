JELAJAH KL DARI UDARA v1.0 — ARAHAN DEPLOY (cPanel File Manager)
drfendi studio
================================================================

Fail yang perlu diupload: jelajah-kl-v1.0.zip
(Zip ini mengandungi index.html dan .htaccess di aras atas zip —
tiada folder tambahan di dalamnya.)

LANGKAH-LANGKAH
---------------
1. Log masuk cPanel, kemudian buka File Manager.
2. Masuk ke folder public_html.
3. Cipta folder baharu bernama: jelajah-kl
   (hasilnya: public_html/jelajah-kl/)
4. Masuk ke dalam folder public_html/jelajah-kl/ itu.
5. Klik Upload dan muat naik fail jelajah-kl-v1.0.zip ke dalam
   folder tersebut.
6. Kembali ke File Manager, klik kanan pada jelajah-kl-v1.0.zip
   dan pilih Extract. Sahkan destinasi extract ialah
   public_html/jelajah-kl/ — selepas extract mesti ada dua fail:
   index.html dan .htaccess.
   (Jika .htaccess tidak kelihatan, hidupkan pilihan
   "Show Hidden Files" dalam Settings File Manager.)
7. Semak kebenaran (permissions):
   - Folder jelajah-kl : 0755
   - Fail index.html   : 0644
   - Fail .htaccess    : 0644
   (Klik kanan > Change Permissions jika perlu dibetulkan.)
8. Padam fail jelajah-kl-v1.0.zip dari folder public_html/jelajah-kl/
   selepas extract selesai (jangan tinggalkan zip di server).
9. Buka pelayar Microsoft Edge dan layari:
   https://kliacustoms.net/jelajah-kl/
   Jika paparan lama muncul, tekan Ctrl+F5 untuk muat semula penuh.
10. Uji permainan:
    - Skrin menu memaparkan tajuk "Jelajah KL Dari Udara" dan
      lencana "v1.0".
    - Cuba setiap pilihan cuaca: Cerah, Mendung, Hujan,
      Ribut Petir, Kabus dan Senja.
    - Klik butang "Mula Terbang" dan pastikan kapal terbang
      bergerak, HUD (kelajuan / ketinggian / arah / skor) hidup,
      minimap dipaparkan, dan gelang biru pertama di Menara
      Berkembar Petronas boleh dilalui.
    - Semasa terbang, tukar cuaca melalui butang cuaca di HUD
      dan tukar kamera dengan kekunci C (atau butang Kamera).

NOTA
----
- Game ini satu fail statik (index.html). Tiada pangkalan data,
  tiada login, tiada kunci API.
- Satu-satunya panggilan luar ialah pustaka Three.js dari CDN
  cdnjs. Jika CDN atau WebGL gagal, game memaparkan mesej
  ralat dalam Bahasa Melayu dan butang mula dinyahaktifkan.
- Rekod terbaik disimpan dalam localStorage pelayar masing-masing
  sahaja ("Rekod terbaik (pelayar ini)"), bukan di server.
- Kuala Lumpur dalam game ini ialah model 3D prosedural
  (anggaran susun atur mercu tanda), bukan peta satelit/Google Earth.

drfendi studio • Jelajah KL Dari Udara v1.0

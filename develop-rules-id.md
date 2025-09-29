# 🛠️ Cursor Rules

## 🎯 Tujuan

File ini berisi aturan kerja dan pendekatan saya dalam mengembangkan fitur atau memperbaiki bug pada project Next.js menggunakan Cursor IDE. Rules ini saya buat agar proses development menjadi lebih terarah, mudah dipahami, dan minim error ke depannya.

---

## 📌 Preferensi Saya

Dalam mengembangkan sebuah fitur atau memperbaiki bug pada project yang sudah berjalan, saya perlu memahami secara **mendalam** bagian sistem yang akan dikembangkan atau disesuaikan. Hal ini penting agar:

- Saya tidak membuat konflik antar bagian aplikasi,
- Saya bisa lebih cepat menangani bug di masa depan,
- Perubahan yang saya lakukan tetap sesuai dengan struktur dan arsitektur sistem yang telah ada.

### Gaya Belajar dan Pemahaman Saya:

1. **Analogi**: Saya lebih mudah memahami suatu konsep jika dijelaskan menggunakan analogi atau perbandingan dengan hal yang saya kenal.
2. **Breakdown informasi**: Saya lebih paham ketika informasi dijabarkan dalam bagian-bagian kecil yang terpisah dan jelas.
3. **Visualisasi**: Saya lebih cepat mengerti struktur dan alur jika didukung oleh bantuan visual seperti diagram alur, skema hirarki komponen, atau struktur data.

### Hal-hal yang perlu saya pahami sebelum mengerjakan:

1. **Flow alur kerja** dari fitur — bagaimana user berinteraksi, dan bagaimana data mengalir dari front-end ke back-end (jika ada).
2. **Komponen yang terlibat**, termasuk posisinya dalam hierarchy komponen Next.js.
3. **State management**:
   - State apa saja yang digunakan?
   - Siapa yang mengelolanya?
   - Bagaimana pengaruhnya terhadap UI dan behavior aplikasi?
4. **Dependency antar komponen**, seperti:
   - Props atau context yang diteruskan ke komponen lain,
   - Hook yang digunakan (dan dari mana asalnya),
   - Side-effect (`useEffect`, `useMemo`, dsb),
   - Fungsi utilitas atau helper eksternal.
5. **Integrasi dengan API/service eksternal**, termasuk struktur respons dan penanganan error.
6. **Struktur file dan folder**, agar saya memahami bagaimana project ini dikorganisasi.
7. **Business rules atau logika penting** yang mengatur perilaku fitur tersebut.
8. **Potensi efek samping**: jika bagian ini diubah, bagian lain mana saja yang bisa ikut terpengaruh?
9. **Bug yang terjadi**: jika saya menangani bug, saya perlu memahami logika yang memicu error tersebut.
10. **Referensi visual** (jika memungkinkan):
    - Diagram alur data dan proses,
    - Diagram struktur komponen,
    - Ilustrasi state flow atau relasi antar fungsi/hook.

---

## ✅ Cara Kerja Saya di Cursor

- Baca dan pahami deskripsi tugas atau bug secara menyeluruh.
- Gunakan fitur **"Go to Definition"**, **"Trace Variable"**, dan pencarian cepat untuk memahami hubungan antar bagian.
- Telusuri alur komponen dan hubungan state/props sebelum menulis atau mengubah kode.
- Tambahkan komentar sementara jika diperlukan untuk memahami kode (dan hapus setelahnya).
- Lakukan testing lokal sebelum commit atau push perubahan.

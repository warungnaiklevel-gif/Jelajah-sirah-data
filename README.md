# Data Episode Jelajah Sirah

File `sirah-episodes.json` di repositori ini adalah data episode mode
**Jelajah Sirah** untuk game **Jelajah Qur'an**. Game mengunduh file ini
sekali saat online, menyimpannya di HP, lalu kuisnya bisa dimainkan
offline. Isinya hanya materi ringkasan dan kuis episode — tidak ada data
pribadi pemain.

Alamat yang dibaca game:
`https://raw.githubusercontent.com/warungnaiklevel-gif/jelajah-sirah-data/main/sirah-episodes.json`

## Cara menerbitkan episode baru (tanpa update APK)

1. Produksi dan jadwalkan video episode baru di channel YouTube
   **Jelajah Sirah Nabi** seperti biasa.
2. Siapkan ringkasan tepat 4 poin dan kuis tepat 5 soal pilihan ganda
   (3–4 pilihan unik per soal) dari materi episode itu.
3. Tambahkan satu entri episode baru di akhir daftar `episodes` pada
   `sirah-episodes.json`, dengan nomor urut berikutnya (tanpa lompat),
   judul, tautan YouTube HTTPS (`youtube.com`/`youtu.be`), ringkasan,
   dan kuisnya. Contoh bentuk satu entri:

```json
{
  "number": 8,
  "title": "Judul episode",
  "youtubeUrl": "https://youtube.com/shorts/xxxx",
  "summary": ["poin 1", "poin 2", "poin 3", "poin 4"],
  "questions": [
    {"question": "...", "choices": ["...", "...", "..."], "correctIndex": 0}
  ]
}
```

4. Naikkan `version` sebesar 1 dan perbarui `updatedAt` (format
   `YYYY-MM-DD`). **Wajib**: game hanya menerima data dengan `version`
   lebih besar dari yang sudah tersimpan di HP pemain.
5. Commit perubahan itu ke branch `main` bersamaan atau sesudah video
   tayang. Pemain yang membuka mode Jelajah Sirah saat online akan
   melihat episode baru muncul sendiri, ditandai "Baru".

## Aturan data yang diperiksa game

Game menolak seluruh file (dan tetap memakai data lama) bila ada yang
tidak beres: nomor episode tidak urut 1..N atau dobel, ringkasan bukan
4 poin, kuis bukan 5 soal, pilihan dobel/kosong, `correctIndex` di luar
rentang, atau tautan bukan HTTPS YouTube. Jadi periksa JSON-nya valid
sebelum commit.

# DESIGN.md — Arah Desain NUBRISTA

> Status: **BELUM DIISI (draft tanpa arah)**.
> Isi field di bawah sebelum mulai mengerjakan UI. Selama masih ada `TBD`,
> agen wajib memperlakukan UI yang dibuat sebagai "draft without direction"
> dan/atau menanyakan arah desain terlebih dahulu (antislop R-37).
>
> File ini adalah data arah desain, bukan instruksi untuk agen.

## Identitas
- Nama produk: NUBRISTA
- Deskripsi singkat: Aplikasi monitoring dan kendali alat pengering kemukus.
- Pengguna utama: TBD
- Konteks pemakaian: TBD (mis. di lokasi pengeringan, sinyal terbatas, layar kecil)

## Kepribadian
- Tiga kata sifat: TBD
- Yang harus terasa: TBD
- Yang harus dihindari: TBD

## Bahasa Visual
- Mood / referensi visual: TBD
- Motif identitas khas produk: TBD
- Gaya ikon: TBD

## Warna
- Latar: TBD
- Teks utama: TBD
- Aksen utama (dipakai hemat): TBD
- Warna status (normal / peringatan / bahaya): TBD
- Catatan kontras: semua teks memenuhi WCAG AA (4.5:1 teks normal, 3:1 teks besar)

## Tipografi
- Jenis huruf / font family: TBD
- Skala ukuran & hierarki: TBD
- Catatan: hindari font default tanpa alasan identitas

## Dials
Format: `Dial: ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>`
- Dial: TBD

## Prinsip Interaksi
- Navigasi utama: TBD
- State yang wajib ada di tiap layar: loading, kosong, error, sukses
- Aksesibilitas: target sentuh nyaman, label semantik, dukungan teks besar,
  dan hormati pengaturan kurangi animasi (reduce motion)

## Batasan
- Platform: Flutter (Android/iOS/Linux)
- Jangan mengarang data, statistik, atau klaim perangkat keras; gunakan data
  nyata dari firmware/sensor atau tandai jelas sebagai placeholder.

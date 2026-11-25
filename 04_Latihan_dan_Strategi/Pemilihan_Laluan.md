---
title: "Pemilihan Laluan (Route Choice)"
tags:
  - orienteering
  - strategi
  - route-choice
  - navigasi
category: "04_Latihan_dan_Strategi"
source_urls:
  - "https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQEJVa25QzDOweddcqSltoMUSIpHVWA7WPrtqlZ-B20mYRvLBn16JfqS6NNi5gDZCd_J4vLeBBXsZlfeHcpN2cU8k87t1tpC6BsK3ADDQ0Y2TuchQ3vP2zdofsWuvEnZNM3gtSfBlBF4TgIRFrs1-gQvC8exXR-GMHyTeOtsrs4igQtz8hJ98PJQeln2rphBI8aR5EEicKzdFm0sousBvhNRrd1JhkXbTYH37TRsFQMMne8Vx1emD9SEFeE1yg6ggZz2ZIRxNGQVcW8o"
  - "https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQGsdwcvn2Kub4wLlFFoai4Qu1qqjs8I1v7_k_7CULE_ogPyp0obsTXlvIYX9Gb0O0BzVgefbzqTUnHPnLYF0QHG3tthKNCWwzb82bRMc60o1yX8XtKBoYVpBzfXKiF3OcM3KQ8NXWc="
  - "https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQFthdkvGaI-_cLVHTU9j1lV9rhUWwSSch3denhrgohjRDyoCC6IT9xWc6BZIR_RG1WhuAd7v4ghGFCeI1ta2nOsmAI9qPn8pHe8dqo10tB3LdUiwUqFFdiR2GQnOK_BPQ0hDy9z1oo="
  - "https://vertexaisearch.cloud.google.com/grounding-api-redirect/AUZIYQG5VIeWjTka40nUj6im5qxAAv3o-lFv3pKY9Ll3HIGtzLlyqX_UgwlL40gk1TxyNLm43EQnq7KDwFRwmgNUfgsmMRwwIq5wVfXUWUUJ--xR5yHCuJ0NeeLGpw04BsD4C5hjni5QK887v4jArEtBZJqu9a3ue7mvyKSpIDHfKiKlwlICXPeve_YVdSKlT5Q="
created: 2026-11-25
---

# Pemilihan Laluan (*Route Choice*)

Dalam orienteering, garisan lurus pada peta jarang sekali menjadi pilihan terpantas. **Pemilihan Laluan** ialah proses menilai keseimbangan antara jarak, pendakian, kebolehlariaan rupa bumi (*runnability*), dan risiko kesilapan navigasi untuk memilih laluan dengan jumlah masa paling singkat.

## 1. Peraturan Kesetaraan Ketinggian vs. Jarak (*Climb Equivalence Rule*)

Perancangan laluan dan analisis *route choice* (seperti panduan *British Orienteering*) menggunakan peraturan praktikal bahawa **setiap 10 meter pendakian bersamaan kira-kira 100 meter (0.1 km) jarak mendatar tambahan** (nisbah **1:10**; anggaran gaya Naismith lain berada sekitar 1:8 hingga 1:10).

- **Contoh Pengiraan:**
  - **Pilihan A (Terus Merentas Bukit):** Jarak mendatar 400 m, tetapi perlu mendaki 40 m (= 8 garisan kontur 5 m). Jarak setara = $400 + (4 \times 100) = \mathbf{800\text{ m}}$.
  - **Pilihan B (Mengikut Kontur / Mengelilingi Lereng):** Jarak mendatar 650 m dengan pendakian 5 m sahaja. Jarak setara = $650 + 50 = \mathbf{700\text{ m}}$.
  - **Kesimpulan:** Laluan mengelilingi lereng (Pilihan B) lebih pantas dan menjimatkan tenaga kaki untuk baki perlumbaan.

## 2. Pertimbangan Kebolehlariaan (*Runnability*) vs. Jarak

Selain ketinggian, nilai warna dan simbol pada [[Simbol_Peta_ISOM|peta ISOM]]:
- Kawasan **Putih** dan **Kuning** atau denai membenarkan kelajuan ~80–100%.
- Kawasan **Hijau Muda (406)** mengurangkan kelajuan kepada ~60–80%, **Hijau Sederhana (408)** kepada ~20–60%, manakala **Hijau Gelap (410)** (*fight*) boleh memperlambatkan larian di bawah 20%.
- Laluan lencongan yang 25–35% lebih panjang di atas denai atau hutan putih hampir selalu menewaskan laluan terus yang membelah paya dalam atau hijau tebal.

## 3. Sudut Keluar & Masuk (*Exit & Entry Angles*) dan Sistem Lampu Isyarat

### Sudut Keluar & Sudut Masuk
- **Sudut Keluar (*Exit Angle*):** Arah larian ketika meninggalkan titik kawalan. Sebelum *punch*, tentukan arah keluar anda supaya anda meninggalkan kawalan pada bearing yang betul tanpa kehilangan momentum. (Perancang laluan mengelakkan pusingan V tajam atau *dog-leg* bagi mengelak pelari bertembung dan mendedahkan lokasi kawalan).
- **Sudut Masuk (*Entry Angle*):** Arah anda menghampiri *[[Attack_Point|Attack Point]]* dan bulatan kawalan. Sudut masuk yang menyebelahi *[[Handrails_dan_Catching_Features|catching feature]]* besar jauh lebih selamat berbanding menyerang dari kawasan kosong.

### Kawalan Kelajuan "Lampu Isyarat" (*Traffic Light System*)
Konsep daripada *Better Orienteering* membahagikan setiap kaki laluan kepada tiga zon kelajuan dan ketelitian:
- **Hijau (*Green* — Laju Maksimum):** Larian penuh di atas denai, jalan, atau padang lapang menuju ke ciri besar tanpa risiko navigasi tinggi.
- **Kuning (*Amber* — Berwaspada / Sederhana):** Apabila meninggalkan *handrail*, memasuki hutan terbuka, atau menuruni lereng menuju kawasan umum kawalan; fokus aktif pada kompas dan bacaan kontur kasar.
- **Merah (*Red* — Perlahan / Berjalan / Berhenti):** Kawasan berhampiran kawalan dengan kontur rumit, medan batu, atau hijau tebal; perlahankan kelajuan untuk membaca mikro-kontur, jarak langkah, dan [[Simbol_Penerangan_Kawalan_IOF|penerangan kawalan]] dengan jitu.

## 4. Disiplin Perlaksanaan: Jangan Tukar Laluan di Tengah Jalan

Salah satu kesilapan paling mahal ialah menukar rancangan secara teragak-agak di pertengahan kaki laluan (*mid-leg indecision*), yang sering menggabungkan bahagian terburuk daripada dua pilihan. Buat keputusan secara tegas sebelum atau sejurus keluar dari kawalan, kemudian komited dan laksanakan dengan yakin.

## Nota Berkaitan

- [[00_MOC_Orienteering|Peta Kandungan (MOC) Orienteering]]
- [[Garisan_Kontur|Garisan Kontur]]
- [[Simbol_Peta_ISOM|Simbol Peta ISOM (Hutan)]]
- [[Attack_Point|Titik Serangan (Attack Point)]]
- [[Handrails_dan_Catching_Features|Handrails dan Catching Features]]
- [[Strategi_Perlumbaan_Mengikut_Format|Strategi Perlumbaan Mengikut Format]]

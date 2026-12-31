# Mengapa laporan menampilkan 0 padahal nilainya Rp250.000?

[Buka WorkBuddy](https://www.workbuddy.ai/?fromSource=intl.26223164.26223164.26223164&utm_medium=social&utm_id=intl.26223164.26223164.26223164) · Tautan produk dari tim pengelola pustaka

| Field | Details |
| --- | --- |
| Product or service | WorkBuddy |
| Creator and GitHub handle | Naza ([@nazaa-arch](https://github.com/nazaa-arch)) |
| Entry type | Builder-submitted |
| Original project or demo | [Indonesian OpenCLI & Browser-MCP Site Adapters](https://github.com/nazaa-arch/indonesian-opencli-site-adapters) |
| Developer task | Membedakan nilai nol yang sah dari data yang hilang saat format respons berubah |
| Domain or industry (optional) | Pengujian adaptor dan validasi laporan |
| Result status | Creator-reported · Pengamatan Naza di WorkBuddy dan pengujian Python lokal oleh tim Tencent Cloud |
| Last updated | 2026-12-31 |

## What I built or did

Saya mencoba dua respons fiktif di WorkBuddy. Keduanya memuat angka yang sama, tetapi laporan untuk respons kedua menampilkan 0. Apa yang berubah?

| Respons | Data yang diterima adaptor | Hasil jika laporan memakai `row.get("nilai_pajak", 0)` |
| --- | --- | --- |
| A | `{"nilai_pajak": 250000}` | 250000 |
| B | `{"jumlah_pajak": 250000}` | 0 |

Laporan masih mencari `nilai_pajak`. Ketika kolom itu hilang, laporan memakai nilai bawaan 0. Akibatnya, pembaca tidak bisa membedakan data yang hilang dari angka nol yang sah.

Saya menyarankan agar adaptor langsung menghentikan pemrosesan baris yang bermasalah. Laporan juga perlu memeriksa nilai yang diterimanya sebagai langkah pengaman jika pemeriksaan pertama terlewat.

## What readers can inspect or try

**Coba di WorkBuddy.** Salin perintah berikut ke percakapan baru.

> Bandingkan dua respons fiktif A = `{"nilai_pajak": 250000}` dan B = `{"jumlah_pajak": 250000}`. Laporan membaca `row.get("nilai_pajak", 0)`. Tunjukkan hasilnya dalam tabel dan jelaskan mengapa B menghasilkan 0. Bandingkan dengan `{"nilai_pajak": 0}`, `{"nilai_pajak": null}` dan `{}`. Kapan angka 0 boleh ditampilkan? Usulkan pemeriksaan di adaptor dan di laporan. Gunakan data ini saja, tanpa mengakses layanan eksternal.

**Periksa hasilnya.** Dalam contoh ini, nilai yang sah berupa bilangan bulat dalam rupiah.

| Masukan | Tindakan yang diharapkan |
| --- | --- |
| `{"nilai_pajak": 250000}` | Tampilkan 250000. |
| `{"nilai_pajak": 0}` | Tampilkan 0. |
| `{"jumlah_pajak": 250000}` | Hentikan pemrosesan baris dan periksa apakah nama kolom berubah. |
| `{"nilai_pajak": null}` | Tandai bahwa kolom ada tetapi nilainya null. |
| `{}` | Tandai bahwa kolom tidak ditemukan. |
| `{"nilai_pajak": "250000"}` | Tandai bahwa tipe nilai tidak sesuai (bukan bilangan bulat). |

**Jalankan pengujian lokal.** Simpan kode ini sebagai `test_adapter.py`, lalu jalankan `python3 test_adapter.py -v` dengan Python 3.10 atau versi yang lebih baru. Kode ini hanya memakai pustaka standar Python. Uji `test_report_guard` memeriksa apa yang terjadi jika `None` langsung masuk ke laporan.

```python
import unittest


class InvalidField(ValueError):
    pass


def read_amount(row):
    if "nilai_pajak" not in row:
        unexpected = sorted(k for k in row if k != "nilai_pajak")
        if unexpected:
            raise InvalidField(
                f"Periksa kemungkinan perubahan nama kolom: {', '.join(unexpected)}"
            )
        raise InvalidField("Kolom nilai_pajak tidak ditemukan")
    amount = row["nilai_pajak"]
    if amount is None:
        raise InvalidField("Nilai null")
    if type(amount) is not int:
        raise InvalidField("Tipe nilai tidak sesuai")
    return amount


def report(amount):
    if type(amount) is not int:
        return "Perlu ditinjau"
    return str(amount)


class AdapterTest(unittest.TestCase):
    def test_original(self):
        self.assertEqual(report(read_amount({"nilai_pajak": 250000})), "250000")

    def test_valid_zero(self):
        self.assertEqual(report(read_amount({"nilai_pajak": 0})), "0")

    def test_possible_rename(self):
        with self.assertRaisesRegex(InvalidField, "perubahan nama.*jumlah_pajak"):
            read_amount({"jumlah_pajak": 250000})
        with self.assertRaisesRegex(InvalidField, "perubahan nama.*total_pajak"):
            read_amount({"total_pajak": 250000})

    def test_null(self):
        with self.assertRaisesRegex(InvalidField, "null"):
            read_amount({"nilai_pajak": None})

    def test_missing(self):
        with self.assertRaisesRegex(InvalidField, "tidak ditemukan"):
            read_amount({})

    def test_invalid_type(self):
        with self.assertRaisesRegex(InvalidField, "Tipe nilai tidak sesuai"):
            read_amount({"nilai_pajak": "250000"})
        with self.assertRaisesRegex(InvalidField, "Tipe nilai tidak sesuai"):
            read_amount({"nilai_pajak": True})

    def test_report_guard(self):
        self.assertEqual(report(None), "Perlu ditinjau")


if __name__ == "__main__":
    unittest.main()
```

## Results and limitations

Saat saya mencoba contoh awal, WorkBuddy menjelaskan dalam bahasa Indonesia mengapa laporan menampilkan angka 0. Tabel yang dihasilkannya membantu saya membedakan kolom yang hilang dari nilai nol yang sah. Saya juga ingin langsung mencoba pengujian yang bisa membedakan nilai null, kolom yang hilang, dan kemungkinan perubahan nama kolom. Dari situ muncul contoh Python di atas.

Enam pengujian awal dijalankan secara lokal oleh tim Tencent Cloud dan lulus; pengujian ketujuh (`test_invalid_type`) serta deteksi kolom asing yang lebih umum ditambahkan oleh Naza dan seluruh tujuh pengujian lulus secara lokal. Jika `None` langsung masuk ke laporan, hasilnya adalah “Perlu ditinjau”.

Adanya kolom asing seperti `jumlah_pajak` hanya memberi petunjuk bahwa nama kolom mungkin berubah. Konfirmasikan maknanya dengan pemilik skema sebelum mengubah pemetaan. Contoh ini menggunakan data fiktif dan tidak terhubung ke Coretax. Nama kolom dalam simulasi ini tidak mewakili skema resmi Coretax.

## Credit and reuse

Naza ([@nazaa-arch](https://github.com/nazaa-arch)) menguji contoh awal di WorkBuddy dan mengusulkan pemeriksaan di adaptor serta di laporan. [Proyek adaptor Naza](https://github.com/nazaa-arch/indonesian-opencli-site-adapters) (yang dirancang dengan prinsip zero-PII tanpa menyimpan data pajak asli) menjadi inspirasi untuk simulasi ini. Tim Tencent Cloud menulis kode pengujian ini untuk dipublikasikan bersama studi kasus ini dan dicoba secara lokal dengan data fiktif. Kode ini dijalankan secara terpisah dari proyek adaptor Naza.
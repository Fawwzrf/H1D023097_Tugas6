
# Proyek Flutter: H1D023097_Tugas6

Proyek ini adalah aplikasi Flutter sederhana yang mendemonstrasikan cara membuat form input dan mengirimkan (passing) data dari satu layar (screen) ke layar lainnya.

## Alur Aplikasi

1.  Pengguna membuka aplikasi dan melihat layar **Input Data** (`form_data.dart`).
2.  Pengguna mengisi form (Nama, NIM, Tahun Lahir) dan menekan tombol "Tampilkan Perkenalan".
3.  Aplikasi menghitung umur berdasarkan tahun lahir.
4.  Aplikasi berpindah (navigasi) ke layar **Perkenalan** (`tampil_data.dart`).
5.  Layar Perkenalan menerima data (Nama, NIM, dan Umur) lalu menampilkannya sebagai kalimat perkenalan.

## Proses Passing Data (Dari Form ke Tampilan)

Proses pengiriman data dari `form_data.dart` ke `tampil_data.dart` menggunakan metode **Navigasi Bernama (Named Navigation)** dengan **argumen**.

Berikut adalah penjelasan langkah demi langkah:

### Langkah 1: Pengaturan Rute di `main.dart`

Pertama, kita mendaftarkan kedua layar kita sebagai rute di `MaterialApp` agar bisa dipanggil menggunakan nama.

```dart
// lib/main.dart
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => const FormDataScreen(),      // Rute untuk Form
    '/tampil': (context) => const TampilDataScreen(), // Rute untuk Tampilan Hasil
  },
)
````

### Langkah 2: Pengiriman Data dari `form_data.dart`

Di layar form, saat tombol ditekan, kita mengeksekusi fungsi `_kirimData`.

1.  **Mengambil Data:** Data diambil dari `TextEditingController`.
2.  **Mengolah Data:** Kita menghitung umur dari tahun lahir.
3.  **Mengirim Data:** Kita menggunakan `Navigator.pushNamed` untuk berpindah layar. Data yang ingin kita kirim dimasukkan ke dalam parameter `arguments`.

Cara terbaik untuk mengirim banyak data adalah menggunakan `Map<String, dynamic>`.

```dart
// lib/ui/form_data.dart

void _kirimData() {
  // ... (validasi form) ...

  // 1. Ambil data
  final String nama = _namaController.text;
  final String nim = _nimController.text;
  final String tahunLahir = _tahunLahirController.text;

  // 2. Olah data (hitung umur)
  int umur = 0;
  final int? tahun = int.tryParse(tahunLahir);
  if (tahun != null) {
    umur = DateTime.now().year - tahun;
  }

  // 3. Navigasi dan kirim data menggunakan 'arguments'
  Navigator.pushNamed(
    context,
    '/tampil', // Nama rute tujuan
    arguments: {
      'nama': nama,
      'nim': nim,
      'umur': umur,
    },
  );
}
```


### Langkah 3: Penerimaan Data di `tampil_data.dart`

Di layar tampilan, data yang dikirim melalui `arguments` tadi harus kita "tangkap" kembali.

1.  **Mengakses Argumen:** Kita menggunakan `ModalRoute.of(context)!.settings.arguments` untuk mendapatkan data yang dikirim.
2.  **Casting Data:** Data yang diterima masih bertipe `Object?`. Kita perlu melakukan *casting* (mengubah tipe) kembali menjadi `Map<String, dynamic>`.
3.  **Menggunakan Data:** Setelah di-cast, kita bisa mengakses data di dalam Map menggunakan *key* yang sudah kita tentukan di Langkah 2 (yaitu 'nama', 'nim', 'umur').

<!-- end list -->

```dart
// lib/ui/tampil_data.dart

@override
Widget build(BuildContext context) {
  // 1. Ambil data yang dikirim dari rute sebelumnya
  // 2. Lakukan casting dari Object? menjadi Map<String, dynamic>
  final Map<String, dynamic> data =
      ModalRoute.of(context)!.settings.arguments as Map<String, dynamic>;

  // 3. Ekstrak data ke variabel lokal
  final String nama = data['nama'];
  final String nim = data['nim'];
  final int umur = data['umur'];

  return Scaffold(
    appBar: AppBar(title: const Text('Perkenalan')),
    body: Center(
      // 4. Tampilkan data di Text widget
      child: Text(
        'Nama saya $nama, NIM $nim, dan umur saya adalah $umur tahun.',
        textAlign: TextAlign.center,
        style: const TextStyle(
          fontSize: 20.0,
          height: 1.5,
          fontWeight: FontWeight.w500,
        ),
      ),
    ),
  );
}
```

## Screenshot

*Tampilan aplikasi sesuai dengan contoh yang diberikan.*

**Layar Input Data**

![WhatsApp Image 2025-11-10 at 22 40 46_6e9201fb](https://github.com/user-attachments/assets/8b9602f4-704f-401f-be21-964900c5f2a4)

**Layar Tampil Data**

![WhatsApp Image 2025-11-10 at 22 40 46_34294ed4](https://github.com/user-attachments/assets/6bd7a07b-aa9a-40bf-9102-f7eb458cf92e)


```
```

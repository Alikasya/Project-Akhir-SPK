# SPK Beasiswa Python (Revised)

Sistem Pendukung Keputusan (SPK) Penerima Beasiswa menggunakan AHP + SAW.

## Cara Menjalankan

```bash
pip install -r requirements.txt
python app.py
```

Buka browser: http://127.0.0.1:5000

## Format CSV yang Didukung

Upload CSV mendukung berbagai nama kolom:

| Kolom | Nama Alternatif yang Didukung |
|-------|-------------------------------|
| Student ID | `student_id`, `studentid`, `id`, `nim` |
| Nama | `nama_mahasiswa`, `nama`, `name`, `student_name` |
| GPA/IPK | `gpa`, `ipk`, `ip`, `nilai_ipk` |
| Status Sosial | `socioeconomic_status`, `status_sosio_ekonomi`, `status_sosial_ekonomi`, `sosial` |
| Kehadiran | `attendance_rate`, `tingkat_kehadiran`, `kehadiran`, `attendance` |
| Ekskul | `extracurricular_activities`, `aktivitas_ekstrakurikuler`, `ekskul`, `extracurricular` |

Nilai `socioeconomic_status` bisa diisi: `Low`, `Medium`, `High` (atau `1`, `2`, `3`).
# SPK_Project
# SPK_Project
# Project-Akhir-SPK

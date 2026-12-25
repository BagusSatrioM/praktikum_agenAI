# Praktikum 4 — Eksperimen Aturan Bisnis Tanpa Coding

## Tujuan

Praktikum 4: bisa ubah aturan perpustakaan tanpa repot redeploy kode. File `.md` aja, agen baca pakai RAG BM25 setiap request.

## Aturan Aktual

### `data/policy/aturan_buku.md` (sekarang)

- Max 3 buku sekaligus
- Durasi pinjam **7 hari**
- Denda Rp2.000/buku/hari
- Perpanjang 1x saja
- Denda > 0 → perlu approval pustakawan

### `data/policy/aturan_ruang.md` (sekarang)

- Jam bukaan 08:00–20:00
- Max 50 orang per ruang
- Booking ≤ 2 jam → auto approve
- Booking > 2 jam → perlu approval (HITL)

## Eksperimen 1: Ubah Durasi Pinjam

**Edit** `data/policy/aturan_buku.md`:

```markdown
Durasi peminjaman standar adalah **14 hari kalender** (extend 7→14).
Perpanjangan dapat dilakukan **2 kali** (extend 1x→2x).
```

**Test manual:**
1. Chat: "Berapa lama boleh pinjam buku?"
2. Agen jawab: "14 hari" (sudah update, nggak perlu restart server)
3. Chat: "Pinjam buku BK-001"
4. Agen proses 14 hari otomatis, tan nggak butuh approval karena denda Rp0

**Verifikasi di browser:** Response beda antara sebelumnya (7 hari) & sekarang (14 hari).

## Eksperimen 2: Kurangi Threshold HITL Booking

**Edit** `data/policy/aturan_ruang.md`:

```markdown
Booking durasi ≤ 1.5 jam → approve otomatis.
Booking durasi > 1.5 jam → wajib persetujuan Pustakawan.
```

**Test manual:**
1. Chat: "Booking RM-B besok 15:00–17:00 (2 jam)"
2. Agen: Masuk queue approval → muncul `approval_id`
3. Chat: "Booking RM-B besok 15:00–16:00 (1 jam)"
4. Agen: Approve otomatis → PDF bukti langsung diterbitkan tanpa interaksi manapun

## Eksperimen 3: Ubah Batas Denda (Guardrail Update)

**Edit** `data/policy/aturan_buku.md`:

```markdown
Peminjaman baru diproses otomatis kalau denda < Rp5.000.
Apabila denda ≥ Rp5.000 → wajib persetujuan Pustakawan.
```

**Update** `app/agent/guardrails.py`:

```python
def evaluate_borrow_guardrail(member_data, borrow_data):
    if member_data['fine_amount'] >= 5000:
        return True, "Denda ≥ Rp5.000. Perlu persetujuan Pustakawan"
    return False, ""
```

**Test manual:**
1. Member denda Rp2.000 → pinjam baru langsung approve (denda < 5000)
2. Member denda Rp7.000 → pinjam perlu approval

**Catatan:** Ini satu-satunya aturan yang butuh sedikit edit kode (threshold), tapi masih jauh lebih mudah daripada mengganti seluruh logika.

## Eksperimen 4: Kategori Buku Baru

Tambah di `data/policy/aturan_buku.md`:

```markdown
Kategori tersedia: Pemrograman, AI & ML, Sistem & DB, Desain & UX, Bisnis & Entrepreneurship
```

Tambah sedikit di `app/db/seed.py` (bisa lewat CLI Python):

```python
# Jalankan di terminal:
python -c "from app.db.seed import seed_categories; seed_categories(['Bisnis & Entrepreneurship'])"
```

**Test:**
1. Chat: "Buku tentang startup"
2. Agen match kategori "Bisnis & Entrepreneurship" kalau udah di-seed

## Yang Bisa vs Bisa Tidak

| Aturan | File | Ganti tanpa edit kode? |
|---|---|---|
| Durasi pinjam | `aturan_buku.md` | ✅ Ya |
| Threshold denda | `aturan_buku.md` + `guardrails.py` | ⚠️ Setengah |
| Jam bukaan ruang | `aturan_ruang.md` | ✅ Ya |
| Threshold HITL booking | `aturan_ruang.md` + `guardrails.py` | ⚠️ Setengah |
| Kategori baru | `seed.py` + `.md` | ⚠️ Setengah (run script) |
| Tool baru | `schemas.py`, `mcp_server`, `services` | ❌ Butuh coding |

## Learning Outcome

1. **RBM25 so important:** Policy file `.md` → agent baca terus tiap request. Nggak perlu redeploy.
2. **Admin-friendly:** Non-technical bisa edit aturan, jadi operasi perpustakaan lebih fleksibel.
3. **Guardrail ≠ Policy:** Aturan deskripsi di `.md` vs threshold di guardrail harus selalu sinkron.
4. **Path depan:** Dari sini gampang maju ke Praktikum 5 (admin dashboard UI buat edit aturan).

## Checkpoint

Setelah prak 4 ini, pengguna (dosen/admin) bisa:
- Ubah durasi pinjam 7→14 hari lewat file `.md`
- Kurangi threshold HITL dari 2 jam → 1.5 jam
- Ubah batas denda supaya anggota denda sedikit tetap bisa pinjam baru
- Tambah kategori baru buat kolaborasi akademik

# Praktikum 2 — Bedah Tech Stack LibFlow

## Kenapa nggak pakai while loop biasa

Modul 1 (10 slide) jelasin konsep agentic AI. Di praktikum ini lihat implementasi aslinya. Kalau bikin chatbot tool-calling manual, biasanya `while True` + `json.loads`. LibFlow nggak pakai itu:

| Komponen | Cara sederhana | Dipakai di LibFlow |
|---|---|---|
| Loop agen | `while True` | LangGraph `StateGraph` (conditional routing + batas step) |
| Tool | Fungsi random di 1 file | MCP (`app/mcp_server/server.py`) |
| Input tool | `json.loads` mentah | Pydantic v2 (`app/agent/schemas.py`) |
| Aturan kampus | Hardcode string panjang | RAG BM25从 `data/policy/*.md` |
| Double transaksi | Nggak dijaga | Idempotency key SHA-256 di SQLite |
| API 503/504 | Aplikasi crash | Retry + fallback jujur |
| Aksi berisiko | Langsung jalan | Antrian approval Pustakawan (HITL) |
| Tracking biaya | `print()` | ExecutionTracer (+ opsional Langfuse) |
| Bukti | Cuma teks chat | PDF ReportLab berlogo UHN |

## 3 file yang dibuka dosen

### 1. `app/agent/llm.py`
Cuma bikin `OpenAI(api_key=..., base_url=settings.sumopod_base_url)`.

Kenapa penting: SDK OpenAI standar, jadi nggak terikat SumoPod. Ganti model cukup edit `.env` (`DEEPSEEK_MODEL`), kode agen nggak berubah.

### 2. `app/mcp_server/server.py`
Semua aksi perpustakaan diekspos lewat MCP:

- `search_books`, `suggest_alternative_books`
- `get_member_status`, `borrow_book`, `renew_book_loan`
- `check_room_availability`, `book_meeting_room`

Tiap tool punya nama, deskripsi, schema parameter. LLM baca ini buat mutusin panggil yang mana.

### 3. `app/agent/graph.py`
Inti siklusnya: `retrieve_policy → llm_reason → execute_tools → observe`.

- `retrieve_policy_node`: cari aturan relevan pakai BM25 dari folder policy, plus muat 16 chat terakhir dari tabel SQLite `chat_messages`. Dua-duanya diinject ke prompt.
- `llm_reason_node`: DeepSeek baca konteks itu, lalu pilih tool + isi argumennya (atau langsung jawab kalau nggak perlu tool).
- `execute_tools_node`: argumen divalidasi Pydantic dulu, baru dieksekusi. Kalau tool balas 503/504, retry otomatis.

Routing cabangnya: kalau hasilnya masuk kategori berisiko (denda > 0 atau booking > 2 jam), nggak langsung commit — masuk `pending_approvals` dulu.

## Guardrail (`app/agent/guardrails.py`)

Dua aturan dicek kode, bukan cuma dipercaya ke prompt:

```python
def evaluate_borrow_guardrail(member_data, borrow_data):
    if member_data['fine_amount'] > 0:
        return True, "Anggota punya tunggakan. Perlu persetujuan Pustakawan"
    return False, ""

def evaluate_booking_guardrail(member_data, start_hour, end_hour):
    if (end_hour - start_hour) > 2:
        return True, "Durasi booking > 2 jam. Wajib persetujuan Pustakawan"
    return False, ""
```

Ini yang bikin Skenario D kemarin keluar `approval_id` dan bukan langsung booking.

## Output

`app/services/pdf_service.py` bikin PDF bukti resmi (logo UHN + TTD Kaprodi Dyah Apriliani, S.T., M.Kom.). Aturan bisnisnya sendiri ditaruh di `data/policy/aturan_buku.md` dan `aturan_ruang.md`, jadi nggak nyangkut di kode.

## Catatan

Yang paling ngebantu dari arsitektur ini: aturan bisa diedit terpisah dari kode, tool diekspos standar MCP, dan tiap keputusan agen bisa dilacak lewat tracer. Buat tugas selanjutnya gampang tinggal tambah tool di tempat yang sama.

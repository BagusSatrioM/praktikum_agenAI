# Praktikum 3 — Tambah Tool list_my_loans

## Task

Extend LibFlow dengan tool baru: `list_my_loans`. User minta daftar buku sedang dipinjam (NIM tertentu). Tool ini akses DB, return list pinjaman aktif.

## Dikerjain

### 1. Tambah schema input di `app/agent/schemas.py`

```python
class ListMyLoansInput(BaseModel):
    nim: str = Field(description="NIM mahasiswa")
```

### 2. Buat handler di `app/agent/graph.py` (di _dispatch_tool)

```python
elif name == "list_my_loans":
    args = ListMyLoansInput.model_validate(parsed_json)
    result = library_service.list_loans(args.nim)
    return {"status": "success", "loans": result}
```

### 3. Tambah function `library_service.list_loans(nim)` di `app/services/library_service.py`

```python
def list_loans(nim: str) -> list:
    conn = get_db_connection()
    cursor = conn.cursor()
    query = """
    SELECT loan_id, book_id, borrow_date, return_date, status
    FROM loans
    WHERE member_nim = ? AND status = 'ACTIVE'
    ORDER BY borrow_date DESC
    """
    cursor.execute(query, (nim,))
    rows = cursor.fetchall()
    result = [
        {"loan_id": row[0], "book_id": row[1], "borrow_date": row[2], "return_date": row[3], "status": row[4]}
        for row in rows
    ]
    conn.close()
    return result
```

### 4. Daftar tool ke MCP `app/mcp_server/server.py`

```python
{
    "type": "function",
    "function": {
        "name": "list_my_loans",
        "description": "Ambil daftar buku pinjam aktif",
        "parameters": ListMyLoansInput.model_json_schema()
    }
}
```

## Test

Unit test:

```bash
uv run pytest tests/test_library_service.py::test_list_loans -v
```

Manual via browser:
1. User chat: "Daftar pinjaman saya"
2. Agen panggil `list_my_loans` -> return tabel pinjaman aktif

## Catatan

- **Read-only:** Tool ini cuma baca DB, nggak ada side effect → nggak perlu idempotency key.
- **Guardrail:** Cuma validasi NIM valid via Pydantic.
- **Query bisa lambat:** Kalau banyak pinjaman, add index `loans(member_nim, status)` nanti.

## Workflow Tool Extension (ulang)

1. Buat schema (validasi input)
2. Buat service function (bisnis logic)
3. Buat handler di graph (call service)
4. Daftar ke MCP (expose ke LLM)
5. Test (unit + manual browser)

Simple dan repeatable buat tool baru lain.

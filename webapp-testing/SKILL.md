---
name: webapp-testing
description: Toolkit for interacting with and testing local web applications using Playwright. Supports verifying frontend functionality, debugging UI behavior, capturing browser screenshots, and viewing browser logs.
license: Complete terms in LICENSE.txt
---

## Adaptasi Muse

Pemicu: dipakai saat pengguna meminta menguji aplikasi web secara fungsional: memverifikasi fitur berjalan, men-debug perilaku UI, memeriksa hasil interaksi, atau menangkap bukti tampilan.

PENGGANTI PLAYWRIGHT: di Muse, seluruh langkah yang di naskah asli memakai Playwright dan script helper DIGANTI alur browser Muse. Tidak ada Playwright yang dipasang dan tidak ada script yang dijalankan. Pengujian dilakukan dengan membuka aplikasi web di browser Muse (browser cloud, tab panel samping, atau Chrome pengguna lewat ekstensi, mengikuti konteks tugasnya), menavigasi halaman, mengisi form uji, memeriksa hasil, dan menangkap bukti tampilan. Pola pikir pengujiannya dipertahankan penuh dari naskah asli: definisikan skenario uji dulu, jalankan per skenario, catat lulus atau gagal beserta buktinya, dan jangan menyatakan selesai sebelum semua skenario terverifikasi. Pola reconnaissance-then-action di bawah berlaku juga: amati dulu keadaan halaman yang sudah ter-render (elemen, tombol, form, pesan error) sebelum bertindak, dan tunggu halaman selesai dimuat sebelum memeriksa.

Script asal TIDAK terpasang: scripts/with_server.py hanya dibaca untuk review saat pemasangan (helper siklus hidup server lokal yang menjalankan perintah shell lewat subprocess, memang dirancang untuk mesin pengembang lokal), tidak disalin dan tidak dijalankan. File di examples/ disalin apa adanya atas keputusan eksplisit pengguna sebagai referensi pola upstream; contoh-contoh itu adalah kode Playwright dan tidak dijalankan di Muse, pola interaksinya diterjemahkan ke alur browser Muse.

Batasan izin: hanya untuk aplikasi milik pengguna sendiri atau yang pemiliknya meminta diuji, termasuk Parkir Bandung milik temannya yang memang ditugaskan untuk diuji. Bukan untuk menyerang, membebani, atau menguji sistem pihak lain tanpa izin pemiliknya.

Urutan pakai: pengujian aplikasi web fungsional memakai skill ini; audit keamanan sistem berjalan tetap cyber_security; audit kode sumber tetap security-audit; pemodelan ancaman pada tahap desain memakai security-threat-model; pengisian data massal lewat form browser tetap long_browser_form_entry.

token-saver tetap berlaku penuh, termasuk aturan gaya output tanpa em dash.

## Web Application Testing

To test local web applications, write native Python Playwright scripts.

**Helper Scripts Available**:

- `scripts/with_server.py` - Manages server lifecycle (supports multiple servers)

**Always run scripts with `--help` first** to see usage. DO NOT read the source until you try running the script first and find that a customized solution is absolutely necessary. These scripts can be very large and thus pollute your context window. They exist to be called directly as black-box scripts rather than ingested into your context window.

## Decision Tree: Choosing Your Approach

```
User task → Is it static HTML?
    ├─ Yes → Read HTML file directly to identify selectors
    │         ├─ Success → Write Playwright script using selectors
    │         └─ Fails/Incomplete → Treat as dynamic (below)
    │
    └─ No (dynamic webapp) → Is the server already running?
        ├─ No → Run: python scripts/with_server.py --help
        │        Then use the helper + write simplified Playwright script
        │
        └─ Yes → Reconnaissance-then-action:
            1. Navigate and wait for networkidle
            2. Take screenshot or inspect DOM
            3. Identify selectors from rendered state
            4. Execute actions with discovered selectors
```

## Example: Using with_server.py

To start a server, run `--help` first, then use the helper:

**Single server:**

```
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**Multiple servers (e.g., backend + frontend):**

```
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

To create an automation script, include only Playwright logic (servers are managed automatically):

```
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # Always launch chromium in headless mode
    page = browser.new_page()
    page.goto('http://localhost:5173') # Server already running and ready
    page.wait_for_load_state('networkidle') # CRITICAL: Wait for JS to execute

    # ... your automation logic

    browser.close()
```

## Reconnaissance-Then-Action Pattern

1. **Inspect rendered DOM**:
   ```
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```
2. **Identify selectors** from inspection results
3. **Execute actions** using discovered selectors

## Common Pitfall

❌ **Don't** inspect the DOM before waiting for `networkidle` on dynamic apps

✅ **Do** wait for `page.wait_for_load_state('networkidle')` before inspection

## Best Practices

- **Use bundled scripts as black boxes** - To accomplish a task, consider whether one of the scripts available in `scripts/` can help. These scripts handle common, complex workflows reliably without cluttering the context window. Use `--help` to see usage, then invoke directly.
- Use `sync_playwright()` for synchronous scripts
- Always close the browser when done
- Use descriptive selectors: `text=`, `role=`, CSS selectors, or IDs
- Add appropriate waits: `page.wait_for_selector()` or `page.wait_for_timeout()`

## Reference Files

- **examples/** - Examples showing common patterns:
  - `element_discovery.py` - Discovering buttons, links, and inputs on a page
  - `static_html_automation.py` - Using file:// URLs for local HTML
  - `console_logging.py` - Capturing console logs during automation

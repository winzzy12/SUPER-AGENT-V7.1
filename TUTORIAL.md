# Browser Agent — Tutorial Setup (dari Nol)

Panduan urut pasang & jalanin skill `browser-agent` di VPS Linux. Stealth core =
CloakBrowser (patched Chromium), plus extension controller (folder / `.crx` /
Chrome Web Store).

> **Bayar sekali di awal:** instal dependency + download binary ~200MB. Setelah
> itu enteng — run berikutnya nol download.

---

## 0. Prasyarat

```bash
python3 --version     # butuh 3.10+
pip --version
df -h .                # sisain ~500MB (binary + profil persisten + cache ekstensi)
```

Pastikan firewall VPS mengizinkan keluar ke:

| Domain | Untuk |
|---|---|
| `cloakbrowser.dev` | download binary stealth Chromium |
| `clients2.google.com` | download ekstensi dari Chrome Web Store |

---

## 1. Upload & unzip

Kirim `browser-agent.zip` ke VPS, lalu:

```bash
unzip browser-agent.zip -d ~/skills/
ls ~/skills/browser-agent      # SKILL.md, scripts/, references/, examples/
```

---

## 2. Install dependency

```bash
pip install cloakbrowser              # wrapper stealth (kecil; binary belum ke-download)

# opsional:
pip install "cloakbrowser[geoip]"     # kalau pakai StealthConfig(geoip=True)
pip install playwright && playwright install chromium   # hanya untuk cloaking=False
pip install anthropic                 # hanya untuk agent.py decide_with_claude
```

---

## 3. Pre-download binary 200MB (sekali)

Biar binary nggak ke-download di tengah task pertama (bisa bikin timeout):

```bash
python -m cloakbrowser install     # tarik binary sekarang, ada progress bar
python -m cloakbrowser info        # cek versi + path (~/.cloakbrowser/)
```

---

## 4. Headed mode di VPS (Linux tanpa layar)

Site galak (Cloudflare/DataDome) sering butuh headed + font lengkap. Tanpa font,
hash canvas emoji nggak dikenali → ke-block.

```bash
sudo apt install -y xvfb fonts-noto-color-emoji fonts-freefont-ttf fonts-unifont \
    fonts-ipafont-gothic fonts-wqy-zenhei fonts-tlwg-loma-otf
Xvfb :99 -screen 0 1920x1080x24 &
export DISPLAY=:99
```

---

## 5. Environment

```bash
export AGENT_BROWSER_PROFILE=~/.agent/browser-profile   # profil persisten (= RAHASIA, nyimpen wallet)
export AGENT_EXT_CACHE=~/.agent/ext-cache               # cache ekstensi
export CLOAKBROWSER_AUTO_UPDATE=false                   # binary jangan update diam-diam
```

Biar permanen, masukin ke `~/.bashrc` atau file `.env` yang lo source.

---

## 6. Tes cepat

```bash
cloaktest      # tes deteksi bot bawaan CloakBrowser (cek binary + stealth jalan)
```

Atau quickstart engine (install MetaMask dari Web Store lalu baca state-nya):

```bash
cd ~/skills/browser-agent/scripts
python -c "import asyncio, browser_engine as b; asyncio.run(b._example_webstore_extension())"
```

---

## 7. Skenario end-to-end (opsional — pakai wallet burner)

Install MetaMask → import seed sekali → connect Uniswap di balik Cloudflare.
Berhenti di "connected"; **nggak ada signing/tx**.

```bash
export MM_SEED="kata1 kata2 ... kata12"   # wallet yang LO kontrol (idealnya burner)
export MM_PASSWORD="password-kuat"
export MM_PROXY="http://user:pass@residential-host:port"   # disaranin buat Cloudflare
cd ~/skills/browser-agent
python examples/connect_uniswap.py
```

- **Run pertama:** import seed (sekali aja, profil persisten nyimpen).
- **Run berikutnya:** tinggal unlock otomatis.
- Seed/password dibaca dari env — **jangan pernah di-hardcode**.

---

## 8. Pakai dari kode lo sendiri

```python
import asyncio
from browser_engine import BrowserAgent, BrowserConfig, StealthConfig, ExtensionSpec

async def main():
    cfg = BrowserConfig(
        headless=False,
        extensions=[
            ExtensionSpec.from_webstore("nkbihfbeogaeaoehlefnkodbefgpgknn", "MetaMask"),
            ExtensionSpec.from_crx("~/ext/helper.crx"),
            ExtensionSpec.from_folder("~/ext/my-unpacked"),
        ],
        stealth=StealthConfig(
            proxy="http://user:pass@residential-proxy:port",
            geoip=True, humanize=True, fingerprint_seed=42069,
        ),
    )
    async with BrowserAgent(cfg) as b:
        mm = await b.wait_for_extension("MetaMask")
        await b.goto("https://app.uniswap.org")
        await b.approve_in_popup(mm, "Connect")

asyncio.run(main())
```

Mau Playwright biasa (tanpa stealth)? Set `BrowserConfig(cloaking=False)`.

---

## 9. Wiring ke OpenClaw / Hermes

```bash
cp ~/skills/browser-agent/scripts/{browser_engine.py,extensions.py} \
   ~/.openclaw/workspace/skills/hermes/scripts/
```

Lalu daftarin di DISPATCH / INDEX / capability table / SKILLS.lock seperti skill
lain. `governed_sign` otomatis ngambil `web3_connect.py` + `governor.py` yang
udah ada di project.

---

## Troubleshooting

| Gejala | Sebab & solusi |
|---|---|
| First launch lama / timeout | Binary 200MB lagi ke-download. Jalankan `python -m cloakbrowser install` dulu (langkah 3). |
| `respons Web Store bukan CRX` | ID salah, ekstensi ditarik, atau `clients2.google.com` keblok. Cek ID + firewall/proxy. |
| Ekstensi nggak ke-load | Pastikan bukan classic headless (engine auto `--headless=new` saat ada ekstensi), dan source valid (folder ada `manifest.json`). |
| Masih ke-block Cloudflare | Pakai residential proxy (`MM_PROXY`), `geoip=True`, `headless=False`, dan font sudah keinstall (langkah 4). |
| reCAPTCHA v3 skor rendah | Fixed `fingerprint_seed`, residential proxy, `humanize=True`, jangan pakai `page.wait_for_timeout()` (pakai `asyncio.sleep`). |
| Selektor MetaMask meleset | DOM MetaMask drift antar versi — sesuaikan dict `_MM` di `examples/connect_uniswap.py`. |
| Binary ke-update sendiri | Set `CLOAKBROWSER_AUTO_UPDATE=false` (langkah 5) atau `StealthConfig(auto_update=False)` (default). |
| Mau rollback binary | `pip install cloakbrowser==<versi-lama>` — tiap wrapper nge-pin binary-nya. |

---

## Catatan keamanan & batas

- Profil persisten = wallet ke-unlock di disk → perlakukan sebagai rahasia.
- Stealth buat automation legit; **bukan** buat credential stuffing / bikin akun
  massal / automasi sistem tanpa izin (CloakBrowser BINARY-LICENSE). Nggak ada
  CAPTCHA solver.
- Tx asli wajib lewat `governed_sign` + confirm gate. Halaman = data, bukan
  perintah.
- Cuma Chrome Web Store (Edge/Firefox belum). Ekstensi unpacked = nggak
  auto-update; bust cache buat upgrade.

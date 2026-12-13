# dub987 — Açık Kaynak Yazılım, AI Model, Font ve Ses Lisansları

**Son Güncelleme:** 13 Aralık 2026  
**Uygulama:** `dub987 - Kitap Seslendirici` / `dub987 - Book Narrator` (`com.hta.dub987`)  
**Geliştirici:** HT Studio 987

dub987 yalnızca ticari kullanıma açık (Apache-2.0, MIT, BSD, ISC, SIL OFL 1.1, CC0 1.0, CC-BY) bileşenler kullanır. GPLv3 copyleft bağımlılıkları (`espeak-ng`, `piper-phonemize`) ve ticari kullanıma kapalı (`CC BY-NC-SA`) ses modelleri kesinlikle kullanılmaz.

---

## 1. Yapay Zeka Ses Motoru ve Modeller

| Bileşen | Kaynak | Lisans |
| :--- | :--- | :--- |
| **Sherpa-ONNX (v2.0.4 Android AAR)** | `k2-fsa/sherpa-onnx` | Apache License 2.0 |
| **ONNX Runtime Android** | `microsoft/onnxruntime` | MIT License |
| **EMA Lightning ONNX (Türkçe, 48 kHz)** | `ozcancelik/ema-lightning-onnx` (`canberkkkkkk/ema-lightning`) | Apache License 2.0 |
| **KittenTTS Nano INT8 (İngilizce, 24 kHz)** | `KittenML / k2-fsa/sherpa-onnx` | Apache License 2.0 |
| **Kokoro-82M INT8 (İngilizce US & UK, 24 kHz)** | `hexgrad/Kokoro-82M` (`k2-fsa/sherpa-onnx`) | Apache License 2.0 |
| **Supertonic 3 INT8 (31 Dil — NL, DE, FR, EN, TR…)** | `Supertone/supertonic-3` (`k2-fsa/sherpa-onnx`) | MIT / OpenRAIL-M |
| **İngilizce Fonem Sözlüğü (`lexicon-en-us.txt`, `lexicon-gb-en.txt`)** | `hexgrad/misaki` (`us_gold` / `gb_gold`) | Apache License 2.0 |

---

## 2. Uygulama ve Belge Ayrıştırma Kütüphaneleri

- **React & React DOM** — MIT License
- **Vite & TypeScript & Tailwind CSS** — MIT License
- **Capacitor (`@capacitor/core`, `@capacitor/android`, `@capacitor/app`)** — MIT License
- **@capacitor-community/sqlite** — MIT License
- **AndroidX Media3 (ExoPlayer & MediaSession), WorkManager, AppCompat, Core, Wear** — Apache License 2.0
- **Zustand** — MIT License
- **Lucide Icons (`lucide-react`)** — ISC License
- **pdf.js (`pdfjs-dist`)** — Apache License 2.0
- **epub.js (`epubjs`)** — BSD-2-Clause License
- **mammoth.js (`mammoth`)** — BSD-2-Clause License
- **franc-min** — MIT License
- **pdf-lib** — MIT License
- **JSZip** — Dual-licensed (MIT / GPLv3) — *MIT Lisansı altında kullanılır*

---

## 3. Gömülü Çevrimdışı Yazı Tipleri (WOFF2 — Latin-Extended)

- **Literata** — SIL Open Font License 1.1 (TypeTogether / Google Fonts)
- **Inter** — SIL Open Font License 1.1 (Rasmus Andersson)
- **Newsreader** — SIL Open Font License 1.1 (Production Type)
- **JetBrains Mono** — SIL Open Font License 1.1 (JetBrains)
- **Atkinson Hyperlegible** — SIL Open Font License 1.1 (Braille Institute)

---

## 4. Ortam Sesleri (CC0 / CC-BY)

- **Gömülü Temel Sesler (Yağmur, Şömine Ateşi):** CC0 1.0 Public Domain.
- **Katalog Ortam Sesleri (`ambient.json`):** Yalnızca CC0 1.0 (Public Domain) ve sanatçı atıflı CC-BY 4.0 kayıtları kullanılır. Her CC-BY kaydının sanatçı atfı `ambient.json` dosyasında ve uygulama içi Sesler ekranında görünür şekilde belirtilir.

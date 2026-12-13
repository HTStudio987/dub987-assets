# dub987-assets

**dub987 – Offline AI Book Reader** (`com.htstudio987.dub987` / `com.htstudio987.dub987.lite`) için resmi hukuki metinler, katalog tanımları, ses önizleme klipleri, ortam sesleri ve açık ticari AI ses paketleri deposu.

## GitHub Pages Kalıcı Bağlantıları

GitHub Pages (`Settings → Pages → Branch: main / root`) etkinleştirildiğinde aşağıdaki kalıcı bağlantılar yayına girer:

- **Gizlilik Politikası (Play Console & Meta App ID):** `https://htstudio987.github.io/dub987-assets/privacy.html`
- **Kullanım Koşulları:** `https://htstudio987.github.io/dub987-assets/terms.html`
- **Açık Kaynak & CC-BY Lisansları:** `https://htstudio987.github.io/dub987-assets/licenses.md`
- **AI Ses Kataloğu:** `https://htstudio987.github.io/dub987-assets/voices.json`
- **Ortam Sesleri Kataloğu:** `https://htstudio987.github.io/dub987-assets/ambient.json`

---

## Depo Klasör Yapısı (`main` Branch — GitHub Pages)

```text
dub987-assets/
├── README.md
├── privacy.html
├── terms.html
├── licenses.md
├── voices.json
├── ambient.json
├── previews/                   # 5 saniyelik .opus ses önizleme klipleri (~25 KB/adet)
│   ├── tr-ema-lightning-fp32.opus
│   ├── en-kitten-nano-int8.opus
│   └── en-kokoro-82m-int8.opus
├── ambient/                    # 2–3 dk dikişsiz CC0 / CC-BY .opus ortam sesleri (~1–1.5 MB/adet)
│   ├── forest-wind.opus
│   ├── ocean-waves.opus
│   ├── night-crickets.opus
│   ├── cafe-murmur.opus
│   ├── library-hush.opus
│   ├── train-journey.opus
│   ├── handpan-calm.opus
│   ├── three-string-saz.opus
│   ├── soft-bagpipe.opus
│   └── piano-classic.opus
└── samples/                    # (Opsiyonel) Telifsiz örnek EPUB/TXT kitaplar
```

> **Not:** `ambient/` içine yüklediğin her CC-BY ses kaydı için `ambient.json` içindeki `attribution` alanını gerçek sanatçı adıyla güncellemeyi unutma.

---

## Büyük AI Ses Modelleri (GitHub Releases — Etiket: `voices-v1`)

Git normal branch'i 100 MB üzerindeki dosyaları kabul etmez. Bu yüzden `.onnx`, `.bin` ve `lexicon` dosyaları **`voices-v1`** etiketli GitHub Release içine aşağıdaki **birebir dosya adlarıyla** yüklenir (dosya başı 2 GB ücretsiz limit):

### 1. Türkçe — `tr-ema-lightning-fp32` (Apache-2.0, ~33.3 MB)
Kaynak: `https://huggingface.co/ozcancelik/ema-lightning-onnx`
- `tr-ema-lightning-fp32__meta.json`
- `tr-ema-lightning-fp32__text.onnx`
- `tr-ema-lightning-fp32__sound.onnx`
- `tr-ema-lightning-fp32__decoder.onnx`

### 2. İngilizce (Hafif / Düşük RAM) — `en-kitten-nano-int8` (Apache-2.0, ~29.8 MB)
Kaynak: `k2-fsa/sherpa-onnx` Releases (`kitten-nano-en-v0_8-int8` + Misaki `lexicon-en-us.txt`)
- `en-kitten-nano-int8__model.int8.onnx`
- `en-kitten-nano-int8__voices.bin`
- `en-kitten-nano-int8__tokens.txt`
- `en-kitten-nano-int8__lexicon-en-us.txt`

### 3. İngilizce (Stüdyo Kalitesi) — `en-kokoro-82m-int8` (Apache-2.0, ~139.5 MB)
Kaynak: `k2-fsa/sherpa-onnx` Releases (`kokoro-int8-en-v0_19` + Misaki `lexicon-en-us.txt`)
- `en-kokoro-82m-int8__model.int8.onnx`
- `en-kokoro-82m-int8__voices.bin`
- `en-kokoro-82m-int8__tokens.txt`
- `en-kokoro-82m-int8__lexicon-en-us.txt`

*(Uygulama indirirken `<voiceId>__` ön ekini otomatik temizleyip yerel klasöre orijinal dosya adıyla kaydeder.)*

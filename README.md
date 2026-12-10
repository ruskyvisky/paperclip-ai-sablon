# Paperclip AI · 4 Ajanlık İçerik Operasyonu Şablonu

**[Paperclip AI Kurulumu: Kendi AI Şirketini Kur](https://www.youtube.com/@Ruskyvisky)** videosunda kurulan ve canlı test edilen 4 ajanlık ekip mimarisi, 5 maddelik ortak kural dosyası şablonu ve haftalık rutin ayarları.

> Resmi Paperclip AI reposu: https://github.com/paperclipai/paperclip

---

## Bu Depoda Ne Var?

```text
paperclip-ai-sablon/
├── README.md                              # Kurulum ve uyarlama rehberi
├── kural-sablonu/
│   ├── IS-OZET-sablon.md                  # Kendi işine uyarlayacağın 5 maddelik boş şablon
│   └── KANAL-OZET-ornek.md                # Videoda kullanılan gerçek 5 maddelik kural dosyası
├── ajanlar/
│   ├── 01-ceo.md                          # CEO · koordinasyon ve görev dağıtımı
│   ├── 02-trend-avcisi.md                 # Trend Avcısı · kaynaklı 5 ham konu adayı
│   ├── 03-paket-yazari.md                 # Paket Yazarı · başlık, kapak ve video omurgası
│   └── 04-denetci.md                      # Denetçi · eleme kotası (2 ele, 3 onayla) + rapor
├── rutinler/
│   └── pazartesi-0900-rutini.md           # Haftalık rutin ve Heartbeat ayarları
└── .gitignore
```

---

## 1. Hızlı Kurulum

### Paperclip AI'ı Başlatma

```bash
npx paperclipai onboard --yes
```

> **Windows notu:** Sisteminde farklı bir Node.js sürümü varsa izole bir **Node 24** klasörüyle başlatabilirsin. Giriş ekranında tarayıcı/terminal oturumu kapanırsa mevcut Claude/Gemini CLI oturumunu seçerek veya kurulumu doğrudan kullandığın AI kodlama aracına (`github.com/paperclipai/paperclip` bağlantısını vererek) yaptırarak ilerleyebilirsin.

---

## 2. Sistemi Dağılmadan Çalıştıran 3 Kural

1. **Tek kısa kural dosyası (5 madde):** 10 sayfalık şirket anayasası yerine 4 ajanın da işe başlarken okuduğu tek sayfalık ortak özet (`kural-sablonu/IS-OZET-sablon.md`).
2. **Net rol ve kesin sınırlar:** CEO kendi içerik üretmez, yalnız işi böler ve devreder; Trend Avcısı başlık yazmaz; Denetçi her şeyi onaylamaz, **zorunlu eleme kotasıyla** çalışır.
3. **Standart çıktı formatı:** Her ajan bir sonraki ajanın doğrudan okuyabileceği net formatta görev kartına not düşer; son çıktı tarihli tek bir Markdown raporu olarak kaydedilir.

---

## 3. Hangi Ajana Hangi Model?

Tek bir pahalı modeli bütün ekibe bağlamak yerine koltuğun istediği muhakemeye göre karma model kullan:

| Rol Grubu | Örnek Ajan | Önerilen Model | Neden? |
|---|---|---|---|
| **Karar & Eleştiri** | CEO, Denetçi | Claude Sonnet / Claude Opus | Zayıf fikirleri gerçekten eleyebilmek ve sınırları korumak için güçlü muhakeme gerekir. |
| **Tarama & Taslak** | Trend Avcısı, Paket Yazarı | Claude Sonnet · Claude Haiku · Gemini Flash | Hızlı araştırma, liste çıkarma ve ilk taslakta bütçeyi yormaz. |
| **Hassas Veri (Yerel)** | Sözleşme / Fatura / Müşteri Verisi | Ollama + Qwen (yerel) | Veri dışarı çıkmadan hibrit şirket kurulabilir. |

---

## 4. Kendi İşine Nasıl Uyarlarsın? (5 Dakika)

1. Bilgisayarında boş bir çalışma klasörü aç (ör. `ai-operasyon/`) ve içine `raporlar/` alt klasörü ekle.
2. `kural-sablonu/IS-OZET-sablon.md` dosyasını çalışma klasörüne kopyala, kendi hedef kitlene ve kurallarına göre 5 maddeyi doldur.
3. Paperclip panelinde çalışma klasörünü şirkete bağla.
4. `ajanlar/` klasöründeki 4 rol talimatını (`01-ceo.md` → `04-denetci.md`) sırayla ajanlara ver ve org şemasını kur (`CEO` üstte, 3 uzman altında).
5. `rutinler/pazartesi-0900-rutini.md` içindeki cron ve tetik metnini **Routines** sekmesine ekle.
6. Kritik aksiyonlar (dışa gönderim, dosya silme, yayın) için **İnsan Onay Kapısı** (`Önce bana sor`) ve her ajan için **aylık bütçe tavanı (hard stop)** belirle.

---

## Sorumluluk Notu

Bu şablon yalnızca **haftalık/günlük tekrarlayan iş akışları** için tasarlanmıştır. Tek seferlik kısa görevler için doğrudan sohbet ekranı daha hızlıdır. Gerçek müşteri verisi, ödeme veya canlı yayın adımlarında insan onay kapısını açık bırakmanız önerilir.

---

**Lisans:** MIT · **Kanal:** [Ruskyvisky](https://www.youtube.com/@Ruskyvisky)

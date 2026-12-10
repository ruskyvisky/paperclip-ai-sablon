# Haftalık Rutin · Her Pazartesi 09:00

Paperclip panelinde **Routines** sekmesinden yeni bir rutin açıp aşağıdaki ayarları uygula:

- **Ad:** `Haftalık İçerik Paketi`
- **Atanan Ajan:** `CEO`
- **Zamanlama (Cron):** `0 9 * * 1`
- **Saat Dilimi:** `Europe/Istanbul`
- **Çakışma Kuralı:** `Önceki haftanın görevi kapanmadıysa yenisini açma` *(Skip if open)*

## Rutin Tetik Metni

```text
Haftalık içerik operasyonu turunu başlat:
1. Trend Avcısı'ndan bu hafta için 5 güncel, kaynaklı ve Türkçe boşluğu net konu adayı iste.
2. Paket Yazarı'na bu 5 aday için başlık, kapak fikri ve 4 adımlı video omurgası hazırlat.
3. Denetçi'ye `KANAL-OZET.md` kurallarına göre en zayıf 2 paketi eletip en sağlam 3 paketi `raporlar/YYYY-MM-DD-haftalik-paket.md` dosyasına kaydettir.
```

> **Heartbeat notu:** Ajanlar 24 saat boyunca sürekli çalışmaz. Yalnızca bu rutin tetiklendiğinde, bir görev atandığında veya takip yorumu geldiğinde uyanır; iş bitince tekrar uykuya geçer.

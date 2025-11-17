Blackmagic Design - Misc projects
=================================

## Film Print Emulation DCTL

`film_print_emulation.dctl`, DaVinci Resolve Color page'de kullanılmak üzere hazırlanmış parametrik bir film baskısı emülasyonudur. S-curve tabanlı ton eşleme, split-toning ve halation karışımı için ayrı kontrol sunar.

### Kurulum
1. Resolve'da **Project Settings ▸ Color Management ▸ Lookup Tables ▸ Open LUT Folder** yolunu izleyin ve açılan klasörde `film_print_emulation.dctl` dosyasını `DCTL` klasörüne kopyalayın.
2. Resolve'u yeniden başlatın veya LUT listesini yenileyin.
3. Color page'de bir **DCTL** node'u ekleyin ve listeden **Film Print Emulation** efektini seçin.

### Parametreler
- **Exposure** – Giriş sinyalini genel olarak çarpar; log/RAW kliplerde temel poz ayarı sağlar.
- **Contrast** – Luma merkezli kontrast karışımı; filmik eğriye geçmeden önce uygulanır.
- **Saturation** – Filmik tondan sonra renk yoğunluğu.
- **Toe Strength / Shoulder Strength** – Karanlık ve parlak bölgelerin sıkıştırma eğimini belirleyen film eğrisi kontrolü.
- **Split Balance** – Split-toning geçişinin orta noktasını (-1 gölgeler, +1 parlak bölgeler) kaydırır.
- **Shadow Warmth / Highlight Coolness** – Gölgeleri ısıtan, parlak bölgeleri soğutan ton karışımları.
- **Halation Mix** – Parlak bölgelerde kırmızıya kayan halation karışımı.

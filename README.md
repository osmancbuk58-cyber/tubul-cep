# Tübül · Cep Kılavuzu

Pediatrik tübüler fonksiyon hesap aracı. Cep Kılavuzu PDF'inin canlı sürümü — formülleri yerine koyduğunda klinik yorumla birlikte sonuç verir.

Tek HTML dosyası. Build yok, dependency yok. GitHub Pages'a doğrudan deploy.

## Modüller

| Modül | Ne işe yarar |
| --- | --- |
| **FE** | Fraksiyonel atılım — Na, Üre, K, Mg (2× düzeltmeli), P, Ca, UA için. Klinik eşiklere göre prerenal/renal/Fankoni/FHH yorumu. |
| **TmP/GFR** | TRP + Bijvoet iki-formül yöntemi. Yaş grubuna göre (bebek/çocuk/erişkin) referans. |
| **Schwartz** | Bedside 2009 (k=0.413). KDIGO evrelemesi. <1 yaş uyarısı. |
| **UAG** | İdrar anyon açığı. NH₄⁺ atılımı — distal RTA / ishal ayrımı. |
| **TTKG** | Halperin geri çekti uyarılı. Yazılı sınav için. |
| **Spot Oran** | Protein/Cre, Albümin/Cre, Ca/Cre, UA/Cre, Mg/Cre — yaşa göre referans. |
| **Referans** | 24-saatlik idrar eşikleri, β2-mikroglobülin notları, ilaç → tübül hasarı tablosu. |
| **Tuzaklar** | 8 sık unutulan tuzak + "hangi soru → hangi parametre" refleksleri. |

## Kullanım

```bash
git clone https://github.com/<kullanıcı>/tubul-cep.git
cd tubul-cep
# index.html'i çift tıkla — tarayıcıda açılır
```

Tek tıkla çalışır. Sunucu gerekmez.

## GitHub Pages'a Deploy

1. Repo oluştur (`tubul-cep` veya istediğin isim).
2. Bu dosyaları (`index.html`, `manifest.json`, `README.md`) repoya yükle:
   ```bash
   git init
   git add .
   git commit -m "ilk sürüm"
   git branch -M main
   git remote add origin https://github.com/<kullanıcı>/tubul-cep.git
   git push -u origin main
   ```
3. GitHub repo sayfasında → **Settings** → **Pages** → Source: `Deploy from a branch` → Branch: `main` / `(root)` → **Save**.
4. 1–2 dakika sonra `https://<kullanıcı>.github.io/tubul-cep/` aktif.

## Telefona Kurma (PWA)

1. `https://<kullanıcı>.github.io/tubul-cep/` adresini telefonun tarayıcısında aç.
2. **iOS Safari:** Paylaş → Ana Ekrana Ekle.
3. **Android Chrome:** Menü → Ana ekrana ekle / Uygulamayı yükle.

Ana ekrandan açıldığında tarayıcı çubuğu olmadan tam ekran çalışır. Çevrimdışı çalışmaz (gerekiyorsa service worker eklenebilir — şimdilik yok).

## Formüller (tek bakışta)

```
FE_X       = (U_X × P_Cre) / (P_X × U_Cre) × 100        [Mg için ×2]
TRP        = 1 − FeP
TmP/GFR    = TRP > 0.86 ? TRP × P_P                     (düz)
             : [0.3·TRP / (1 − 0.8·TRP)] × P_P          (Bijvoet)
Schwartz   = 0.413 × boy(cm) / Cre(mg/dL)
UAG        = (U_Na + U_K) − U_Cl
TTKG       = (U_K × P_osm) / (U_osm × P_K)
```

## Sorumluluk

Karar destek aracı. Klinik kararın yerine geçmez. Eşikler PDF Cep Kılavuzu'nda referans gösterilen kaynaklarla uyumludur; lokal protokol ve hasta bağlamı esastır.

## Geliştirme Notları

- Vanilla JS, dış kütüphane yok.
- `JetBrains Mono` + `IBM Plex Sans` (Google Fonts).
- CSS değişkenleri ile tek temadan tüm renkler.
- Yeni modül eklemek: header'a tab → `<section class="panel">` → JS fonksiyonu.

## v0.1 → İleride

- [ ] Service worker (offline)
- [ ] Hesap geçmişi (localStorage)
- [ ] Birim dönüştürücü (mmol ↔ mg/dL)
- [ ] PDF export (hasta dosyasına yapıştırılabilir özet)
- [ ] Açık tema seçeneği

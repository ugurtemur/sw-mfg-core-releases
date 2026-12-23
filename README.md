<div align="center">

<img src="assets/app_logo.png" alt="SWCore AI Logo" width="124" />

# SWCore AI

**Yerleşik SOLIDWORKS Eklentisi (Native 64-bit Add-In) · 54 Araçlı Claude Desktop MCP · Canlı Maliyet, DFM & ISO 7200 Teknik Resim Stüdyosu**

[![Release](https://img.shields.io/badge/Sürüm-v3.1.0-1f6feb?style=for-the-badge)](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)
[![Add-In](https://img.shields.io/badge/SOLIDWORKS-Native%2064--bit%20Add--In-D9232E?style=for-the-badge)](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0078D6?style=for-the-badge&logo=windows)](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)
[![MCP](https://img.shields.io/badge/Claude%20MCP-54%20Araç-CC785C?style=for-the-badge)](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)

<br />

**[⬇️ SWCore AI v3.1.0 İndir (Windows Kurulum — SOLIDWORKS Eklentisi Dahil, Python Gerektirmez)](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)**

</div>

---

## Neden SWCore AI?

**SWCore AI v3.1.0**, SOLIDWORKS üzerinde tasarım yapan mühendisler ve imalat atölyeleri için tek bir Windows kurulumunda üç bileşeni yerel olarak birleştirir:

- **Yerleşik SOLIDWORKS Eklentisi (`SWCoreAI.AddIn.dll`):** Üst şeritte (**CommandManager**) `SWCore AI` sekmesi, sağ **Task Pane** paneli ve canlı aktif model takibi (`ActiveDocChangeNotify`) ile doğrudan SOLIDWORKS arayüzüne yerleşir. Üretim paneli bağlı pencere (`--sw-hwnd`) mimarisiyle 3D çalışma sırasında arkaya düşmez ve ayrı süreçte çalışarak SOLIDWORKS'ü asla dondurmaz.
- **Atölye & İmalat Stüdyosu (`SWCoreAI.exe`):** Açık parça veya montajı tarayarak BOM Excel’i, hammadde + işçilik teklif tablosu, deterministik DFM tasarruf raporu, sac metal DXF açınımları, 1D profil kesim planı ve **3D gölgeli izometrikli A3/A4 ISO 7200 teknik resim paketini** tek tıkla üretir.
- **Claude Desktop AI Motoru (`SWCoreAI-MCP.exe`):** Python, sanal ortam veya terminal kurulumu olmadan Claude Desktop’a otomatik bağlanan **54 araçlı** yerel MCP sunucusuyla modelinizi doğal dille inceleyin, maliyetlendirin ve yönetin.

<div align="center">
  <img src="assets/preview_sw_addin.png" alt="SWCore AI Native SOLIDWORKS Add-In ve Üretim Paneli" width="98%" />
  <br />
  <sub><em>SWCore AI v3.1.0 — SOLIDWORKS 2025 içine yerleşik CommandManager sekmesi, sağ Task Pane canlı model takibi ve bağlı üretim/DFM paneli</em></sub>
</div>

---

## Temel Yetenekler

| Modül | Öne Çıkan Özellikler |
| :--- | :--- |
| **Yerleşik SOLIDWORKS Add-In (v3.1.0)** | 64-bit yerel COM eklentisi (`ISwAddin`), CommandManager `SWCore AI` sekmesi, sağ Task Pane, canlı belge takibi, tek tıkla 2 sn Hızlı Maliyet & DFM (`--auto-quick`) ve bağlı pencere (`--sw-hwnd`) desteği |
| **Otomatik ISO 7200 Teknik Resim** | 1. sayfada **3D Gölgeli + Kenarlı** Genel Montaj Kapağı & vektörel BOM tablosu; devamında tüm imalat parçaları için otomatik ölçekli A3/A4 teknik resimler, sağ üstte 3D gölgeli izometrik görünüş, sayfa referansları (`S.2..S.N` / `S.A`) ve özelleştirilebilir kurumsal antet |
| **Canlı Maliyet & Teklif Motoru** | CNC freze, torna, sac metal lazer/büküm, profil kesim ve satın alma kalemleri için düzenlenebilir TL/kg, saatlik tezgâh, montaj/çapak, kâr ve KDV hesaplaması (formüllü Excel çıktısı) |
| **Deterministik DFM Analizi** | Yüksek talaş/fire oranı (Buy-to-Fly), blok frezeleme yerine hazır lama/lazer kesim fırsatları, Pareto maliyet yoğunlaşması ve tekil setup yükü için TL bazlı somut tasarruf önerileri |
| **54 Araçlı Claude Desktop MCP** | **49 CAD & FEA aracı** (geometri okuma, eksik tanımlı sketch/çakışma kontrolü, izometrik görünüm, parametrik düzenleme) + **5 İmalat aracı** (`mfg_*`) ile sohbetten doğrudan atölye paketi üretimi |
| **Sac Metal & Profil Üretimi** | Sac metal parçalar için otomatik 1:1 lazer DXF açınımı, profil parçalar için 1D boy kesim optimizasyonu (nesting) ve tüm çıktıları tek `.zip` paketinde toplama |

---
## Otomatik ISO 7200 & 3D Gölgeli Teknik Resim Çıktıları

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview_iso_cover.png" alt="3D Gölgeli Genel Montaj Kapağı ve BOM" />
      <br />
      <strong>1. Sayfa: 3D Gölgeli Genel Montaj Kapağı &amp; Vektörel BOM</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/preview_iso_part.png" alt="3D Gölgeli İzometrikli Parça Teknik Resmi" />
      <br />
      <strong>İmalat Parçası: Çoklu Görünüş, Ölçülendirme &amp; 3D İzometrik</strong>
    </td>
  </tr>
</table>

<!-- BENCHMARK_START -->
---

## Gerçek Montaj Kıyaslaması (8.7 sn vs 3–5 Saat) & Örnek Çıktılar

Kurulum yapmadan önce çıktıları bizzat incelemek isteyen mühendisler ve imalat atölyeleri için **16 benzersiz kalem / 40 parça** içeren gerçek bir elektromekanik gimbal montajının (`beta_v2` — 7 özel imalat, 9 satın alma, **3.23 kg net / 11.57 kg ham ağırlık**) doğrudan **SWCore AI v3.1.0** ile üretilmiş verileri:

| İşlem / Metrik | SWCore AI v3.1.0 | Manuel Mühendislik Süreci |
| :--- | :--- | :--- |
| **BOM + Canlı Maliyet Excel + DFM Raporu** | **8.7 saniye** | ~1.5 – 2.5 saat |
| **8 Sayfa A3 ISO 7200 3D Gölgeli Teknik Resim Paketi** | **~1 – 2 dakika** | ~2 – 3 saat |
| **Toplam Ön Hazırlık Süresi** | **~2 dakika** | **3 – 5 saat** |
| **Tespit Edilen Somut Tasarruf Fırsatı** | **%17.9 – %27.5** *(2,341 – 3,599 TL / 7 bulgu)* | Genellikle üretime geçildikten sonra fark edilir |

**Örnek DFM Bulgularından Öne Çıkanlar:**
* **Yüksek Talaş / Fire (`Cradle`):** 1.555 kg ham kütükten 0.206 kg net parça (**7.5x Buy-to-Fly**, %86.7 talaş) → ~426–666 TL tasarruf fırsatı.
* **Hazır Lama / Çubuk Fırsatı (`Lama` × 6):** Blok CNC freze yerine standart çekme lama kesimi → ~441–636 TL tasarruf fırsatı.
* **Plaka İmalat Yöntemi (`Şasi_Izolator`):** 10 mm düz plakada blok freze yerine lazer / su jeti kesim → ~365–545 TL tasarruf fırsatı.

> *Not: Deterministik DFM tespitleri mühendisin onayını ikame etmez; tekrarlayan tablo, stok hesabı ve taslak teknik resim yükünü saniyelere indirerek mühendisin asıl GD&T tolerans ve yapısal doğrulama döngüsüne odaklanmasını sağlar.*

### İndirilebilir Örnek Çıktı Paketi (`sample_outputs/`)

* 📦 **[SW-AI-CORE_Sample_Output_beta_v2.zip](https://github.com/ugurtemur/sw-mfg-core-releases/raw/main/sample_outputs/SW-AI-CORE_Sample_Output_beta_v2.zip)** — Tüm örnek çıktılar tek pakette (Excel + 8 Sayfa A3 PDF)
* 📊 **[01_BOM_Hammadde_beta_v2.xlsx](https://github.com/ugurtemur/sw-mfg-core-releases/raw/main/sample_outputs/01_BOM_Hammadde_beta_v2.xlsx)** — Hammadde, net/ham ağırlık ve satın alma sınıflandırmalı BOM Excel'i
* 💰 **[02_Maliyet_Teklif_DFM_beta_v2.xlsx](https://github.com/ugurtemur/sw-mfg-core-releases/raw/main/sample_outputs/02_Maliyet_Teklif_DFM_beta_v2.xlsx)** — Canlı formüllü CNC/Torna/Lazer maliyet, teklif ve DFM tasarruf raporu
* 📐 **[03_ISO7200_3D_Atolye_Paketi_beta_v2.pdf](sample_outputs/03_ISO7200_3D_Atolye_Paketi_beta_v2.pdf)** — 8 sayfalık A3 ISO 7200 teknik resim paketi (1. sayfa 3D Gölgeli Montaj Kapağı + BOM)
<!-- BENCHMARK_END -->
---

## Arayüz, Maliyet & Claude AI Entegrasyonu

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview_ai_tab.png" alt="Claude Desktop MCP Bağlantı Paneli" />
      <br />
      <strong>Tek Tık Claude Desktop MCP Bağlantısı (54 Araç · Güvenli Mod)</strong>
    </td>
    <td align="center" width="50%">
      <img src="assets/preview_pricing.png" alt="Fiyat ve Tezgâh Oran Ayarları" />
      <br />
      <strong>Özelleştirilebilir Hammadde, Tezgâh &amp; Teklif Tarifeleri</strong>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="assets/preview_antet.jpg" alt="ISO 7200 Teknik Resim ve Antet Ayarları" width="75%" />
      <br />
      <strong>ISO 7200 Kurumsal Antet, Şeffaf Logo &amp; Tolerans Ayarları</strong>
    </td>
  </tr>
</table>

---

## 30 Saniyede Kurulum

1. **[Releases](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest)** sayfasından **`SWCoreAI_Setup_v3.1.0.exe`** dosyasını indirin.
2. Kurulum sihirbazını çalıştırın ve **"Claude Desktop'a otomatik bağla"** kutucuğunu işaretli bırakın *(hem klasik hem Microsoft Store / MSIX Claude Desktop kurulumlarını otomatik tanır)*.
3. Claude Desktop açıksa sistem tepsisinden tamamen kapatıp (**Quit**) yeniden başlatın.
4. SOLIDWORKS’te herhangi bir parça veya montaj açın — ister **SWCore AI** arayüzünden tek tıkla üretim paketi alın, ister Claude Desktop’a *"Açık modelin maliyet ve DFM analizini çıkar"* yazın.

> **Sistem Gereksinimleri:** Windows 10 / 11 (64-bit) · Kurulu SOLIDWORKS (COM API) · AI asistanı için isteğe bağlı Claude Desktop.

---

## Gizlilik & Güvenlik

* **%100 Yerel Çalışma:** Tüm CAD taraması, maliyet hesabı, DXF ve PDF üretimi tamamen kendi bilgisayarınızda gerçekleşir; `.SLDPRT` / `.SLDASM` dosyalarınız hiçbir harici sunucuya yüklenmez.
* **Güvenli Mod (`--safe-mode`):** Claude Desktop bağlantısı varsayılan olarak güvenli modda açılır; kontrolsüz sistem komutlarını engeller.

---

## Geri Bildirim & Destek

Hata bildirimleri, yeni özellik talepleri veya kurumsal özelleştirme (özel antet, ERP/fiyat entegrasyonu) için **[Issues](https://github.com/ugurtemur/sw-mfg-core-releases/issues)** sekmesinden kayıt açabilirsiniz.

Doğrudan iletişim veya kurumsal talepler için **[ugurtemur.528@gmail.com](mailto:ugurtemur.528@gmail.com)** adresinden ulaşabilirsiniz.

<div align="center">
  <sub>Developed by <strong>Uğur Temur</strong> · SWCore AI Suite</sub>
</div>

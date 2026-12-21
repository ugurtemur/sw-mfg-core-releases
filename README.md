<div align="center">
  <img src="docs/logo.png" alt="SW-MFG-CORE Logo" width="110" />
  <h1>SW-MFG-CORE</h1>
  <p><strong>SOLIDWORKS için Deterministik BOM, Canlı Maliyet, DFM Tasarruf Analizi ve A3 ISO Teknik Resim Otomasyon Paketi</strong></p>

  <p>
    <a href="https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest">
      <img src="https://img.shields.io/badge/Windows%20Kurulum-v2.0.0%20%C4%B0ndir-2563EB?style=for-the-badge&logo=windows" alt="İndir" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge" alt="Platform" />
    <img src="https://img.shields.io/badge/Python%20Gerektirmez-Ba%C4%9F%C4%B1ms%C4%B1z%20EXE-16A34A?style=for-the-badge" alt="Standalone" />
  </p>
</div>

---

## Arayüz ve Çıktı Önizleme

### Otomatik A3 ISO 7200 Montaj Kapağı & BOM Tablosu

<p align="center"><img src="docs/preview_a3_cover.png" alt="A3 ISO 7200 Montaj Kapağı" width="92%" /></p>

---

## Öne Çıkan Özellikler

- **Sıfır Kurulum Yükü:** Python veya ek kütüphane gerektirmez; tek kurulum sihirbazı ile `%LOCALAPPDATA%\SW-MFG-CORE` dizinine yönetici izni istemeden kurulur.
- **Otomatik Hammadde BOM & Canlı Maliyet Excel'i:** Aktif SOLIDWORKS parça/montajını tarar; CNC Freze, Torna, Sac Metal, Profil ve Satın Alma kalemlerini ayırıp canlı formüllü teklif tabloları üretir.
- **Deterministik DFM & Tasarruf Motoru:** Buy-to-Fly talaş oranı, stok/plaka optimizasyonu ve Pareto maliyet yoğunlaşmalarını tespit edip **0–100 DFM Skoru** ve tahmini TL tasarrufu hesaplar.
- **A3/A4 ISO 7200 Teknik Resim & Montaj Kapak Sayfası:** İmalat parçalarına otomatik ölçekli teknik resim oluşturur, vektörel ISO 5457/7200 antet giydirir ve 1. sayfaya gölgeli izometrik montaj + çapraz referanslı BOM kapağı ekleyerek yer imli tek atölye PDF'i birleştirir.
- **Sac Metal DXF & 1D Profil Nesting:** Lazer kesim açınımları ve standart boy kesim planlarını tek `.zip` paketinde toplar.

## Sistem Gereksinimleri

- Windows 10 / 11 (64-bit)
- Kurulu ve çalışan **SOLIDWORKS** (2020 ve üzeri sürümler)

## Kurulum ve Kullanım

1. [**Son Sürüm (Releases)**](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest) sayfasından `SW-MFG-CORE_Setup_v2.0.0.exe` dosyasını indirin.
2. Kurulum dosyasını çalıştırın. Bireysel geliştirici paketi olduğundan Windows SmartScreen uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** seçeneğiyle devam edin.
3. SOLIDWORKS'te bir parça veya montaj açıkken masaüstü kısayolundan **SW-MFG-CORE** uygulamasını başlatın.
4. **Fiyat & Oran Ayarları** ve **Teknik Resim & Antet** sekmelerinden kendi firma bilgilerinizi, logonuzu ve atölye birim fiyatlarınızı kaydedin.

## Lisans ve Kullanım Koşulları

Bu yazılım kapalı kaynak olarak dağıtılmaktadır. Tüm hakları saklıdır; tersine mühendislik, kaynak kod çıkarma veya izinsiz ticari yeniden dağıtım yasaktır.
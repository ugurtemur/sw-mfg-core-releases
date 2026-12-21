<div align="center">
  <img src="docs/logo.png" alt="SW-MFG-CORE Logo" width="110" />
  <h1>SW-MFG-CORE</h1>
  <p><strong>SOLIDWORKS i?in Deterministik BOM, Canl? Maliyet, DFM Tasarruf Analizi ve A3 ISO Teknik Resim Otomasyon Paketi</strong></p>

  <p>
    <a href="https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest">
      <img src="https://img.shields.io/badge/Windows%20Kurulum-v2.0.0%20?ndir-2563EB?style=for-the-badge&logo=windows" alt="?ndir" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0F172A?style=for-the-badge" alt="Platform" />
    <img src="https://img.shields.io/badge/Python%20Gerektirmez-Ba??ms?z%20EXE-16A34A?style=for-the-badge" alt="Standalone" />
  </p>
</div>

---

## ?ne ??kan ?zellikler

- **S?f?r Kurulum Y?k?:** Python veya ek k?t?phane gerektirmez; tek kurulum sihirbaz? ile yerel kullan?c? dizinine (`%LOCALAPPDATA%\SW-MFG-CORE`) y?netici izni istemeden kurulur.
- **Otomatik Hammadde BOM & Canl? Maliyet Excel'i:** Aktif SOLIDWORKS par?a/montaj?n? tarar; imalat kategorilerini (CNC Freze, Torna, Sac Metal, Profil, Sat?n Alma) ay?r?p canl? form?ll? teklif ve hammadde tablolar? ?retir.
- **Deterministik DFM & Tasarruf Motoru:** Buy-to-Fly tala? oran?, stok/plaka optimizasyonu ve Pareto maliyet yo?unla?malar?n? tespit edip **0?100 DFM Skoru** ve tahmini TL tasarrufu hesaplar.
- **A3/A4 ISO 7200 Teknik Resim & Montaj Kapak Sayfas?:** T?m imalat par?alar?na otomatik ?l?ekli teknik resim olu?turur, vekt?rel ISO 5457/7200 antet giydirir ve 1. sayfaya g?lgeli izometrik montaj + ?apraz referansl? BOM kapa?? ekleyerek yer imli tek at?lye PDF'i birle?tirir.
- **Sac Metal DXF & 1D Profil Nesting:** Lazer kesim a??n?mlar? ve standart boy kesim planlar?n? tek pakette (.zip) toplar.

## Sistem Gereksinimleri

- Windows 10 / 11 (64-bit)
- Kurulu ve ?al??an **SOLIDWORKS** (2020 ve ?zeri s?r?mler)

## Kurulum ve Kullan?m

1. [**Son S?r?m (Releases)**](https://github.com/ugurtemur/sw-mfg-core-releases/releases/latest) sayfas?ndan `SW-MFG-CORE_Setup_v2.0.0.exe` dosyas?n? indirin.
2. Kurulum dosyas?n? ?al??t?r?n. Bireysel geli?tirici paketi oldu?undan Windows SmartScreen uyar?s? ??karsa **Ek bilgi ? Yine de ?al??t?r** se?ene?iyle devam edin.
3. SOLIDWORKS'te bir par?a veya montaj a??kken masa?st? k?sayolundan **SW-MFG-CORE** uygulamas?n? ba?lat?n.
4. **Fiyat & Oran Ayarlar?** ve **Teknik Resim & Antet** sekmelerinden kendi firma bilgilerinizi, logonuzu ve at?lye birim fiyatlar?n?z? kaydedin.

## Lisans ve Kullan?m Ko?ullar?

Bu yaz?l?m kapal? kaynak olarak da??t?lmaktad?r. T?m haklar? sakl?d?r; tersine m?hendislik, kaynak kod ??karma veya izinsiz ticari yeniden da??t?m yasakt?r. Geri bildirim ve hata bildirimleri i?in **Issues** sekmesini kullanabilirsiniz.

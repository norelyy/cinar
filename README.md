# Çınar

<p align="center">
  <img src="assets/brand/cinar-logo-horizontal.png" alt="Çınar" width="360" />
</p>

Windows için ücretsiz, çevrimdışı bilgisayar destekli çeviri aracı.

<p align="center">
  <a href="https://github.com/norelyy/cinar/releases/latest"><img src="https://img.shields.io/github/v/release/norelyy/cinar?label=%C4%B0ndir%20(Windows)&color=1f6f54&style=for-the-badge" alt="Windows İndir" /></a>
  <a href="https://kreosus.com/norely"><img src="https://img.shields.io/badge/%E2%99%A1%20Destek%20Ol-Kreosus-d97706?style=for-the-badge" alt="Kreosus ile Destek Ol" /></a>
</p>

**[GitHub Releases üzerinden indir](https://github.com/norelyy/cinar/releases)**

Windows 10 veya 11 x64 için sürümün **Assets** bölümünden `Cinar-Setup-v1.1.0.exe` dosyasını seçin. GitHub'ın otomatik oluşturduğu kaynak arşivleri kurulum dosyası içermez. Güncellemeden önce projenizi yedekleyip Çınar'ı kapatın.

## Çeviri araçları

- DOCX, XLSX, PPTX, PDF metni, PO/POT, XLIFF ve SRT ile çalışma
- TMX çeviri belleği, tam ve bulanık eşleşmeler
- TBX, TSV ve CSV terimceleri ile kalite kontrolleri

Çeviri için hesap veya internet gerekmez. [Gizlilik bilgileri](PRIVACY.md)

## Ekran Görüntüleri

| Çeviri Editörü |
| :---: |
| ![Çınar Çeviri Editörü](assets/screenshots/02-editor.png) |

| Çevirmen Profilleri | Kullanım Kılavuzu & Kısayollar |
| :---: | :---: |
| ![Çınar Çevirmen Profilleri](assets/screenshots/01-profiller.png) | ![Çınar Kullanım Kılavuzu](assets/screenshots/03-kilavuz.png) |

## Kurulum dosyasını kontrol etme

Kurulum paketi henüz dijital olarak imzalanmadığından Windows SmartScreen uyarısı görüntülenebilir. PowerShell'de indirdiğiniz klasörden aşağıdaki komutu çalıştırın.

~~~powershell
Get-FileHash .\Cinar-Setup-v1.1.0.exe -Algorithm SHA256
~~~

Sonucu aynı sürümün `.sha256` dosyasıyla karşılaştırın. Değerler farklıysa kurulumu başlatmayın. Bu karşılaştırma yayıncının kimliğini doğrulamaz.

## Kullanım ve destek

v1.1.0 ücretsiz olarak sunulur (Çınar EULA). Öğrenciler, üniversite laboratuvarları ve ücretli iş yapan çevirmenler kullanabilir. Önceki MIT sürümlerinin hakları saklıdır.

Geliştirmeye destek olmak isterseniz [Kreosus](https://kreosus.com/norely) üzerinden katkıda bulunabilirsiniz.

[Türkçe lisans](EULA-TR.txt) · [English license](EULA-EN.txt) · [Üçüncü taraf bildirimleri](THIRD-PARTY-NOTICES.txt)

[Kreosus ile Destek Ol](https://kreosus.com/norely) · [Hata bildir](https://github.com/norelyy/cinar/issues) · [Güvenlik bildirimi](SECURITY.md)

© 2026–2027 Süleyman Yoksulabakan
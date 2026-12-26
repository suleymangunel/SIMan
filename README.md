Türkçe | [English](README.en.md)

<div class="sag">
    <th><img alt="GitHub License" src="https://img.shields.io/github/license/suleymangunel/SIMan?style=plastic&label=License"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Language-C Sharp-red?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/OS-Windows Mobile-black?style=plastic"></th>
</div>

# SIMan

SIMan'ı 2007'de, Windows Mobile telefonlarda SIM karttaki rehberi yönetmek için yazdım. SIM'deki ve telefondaki kişileri
okuyor, iki yönde de kopyalıyor, SIM rehberini düz bir metin dosyasına yedekliyor.

## Neler yapıyor?

- **İki rehberi de okuyor.** SIM'i, telefonu ya da ikisini aynı ekranda görebiliyorsunuz.
- **SIM ile telefon arasında kopyalıyor.** İster işaretlediğiniz kişileri, ister hepsini birden. SIM'e kopyalarken
  isimleri kartın desteklediği uzunluğa göre kısaltıyorum.
- **Kişi siliyor.** İşaretlediklerinizi SIM'den ya da telefondan siliyor.
- **SIM'i yedekliyor ve geri yüklüyor.** Yedek, telefonda `\rehber.txt` dosyasına yazılıyor. Bir satırda isim, altında
  numara var, yani her yerde açıp düzenleyebilirsiniz.
- **Kartın kapasitesini gösteriyor:** rehberin boyutu, ne kadarının dolu olduğu, en uzun isim ve numara, SMS alanı.

**Geri yüklerken dikkat edin:** Yedek, karttakilerin üstüne ekleniyor sanmayın. İlk kayıttan başlayarak karttakilerin
yerine yazıyor, kalanları da siliyor. Önce mutlaka yedek alın.

## Ekranlar

SIMan, Windows Mobile emülatöründe çalışırken. SIM kartın yerine sahtesini koydum, kişiler de uydurma.

| SIM rehberi | SIM ve telefon | Kopyalama menüsü | Kart kapasitesi | Hakkında |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/screens/sim.png" alt="SIM karttaki kişiler" width="176"> | <img src="docs/screens/sim-and-phone.png" alt="SIM ve telefon rehberi aynı ekranda" width="176"> | <img src="docs/screens/copy-menu.png" alt="SIM ile telefon arasında kopyalama menüsü" width="176"> | <img src="docs/screens/capacity.png" alt="Rehber boyutu, isim ve numara sınırları, SMS alanı" width="176"> | <img src="docs/screens/about.png" alt="Programın Hakkında ekranı: Süleyman Günel ve sorumluluk notu" width="176"> |

## Nasıl yazdım?

C# ile, .NET Compact Framework 2.0 üzerinde, Windows Mobile Smartphone için yazdım. .NET'te SIM rehberine ulaşmanın hazır
bir yolu olmadığından `cellcore.dll` içindeki SIM Manager fonksiyonlarını P/Invoke ile doğrudan çağırıyorum. Telefondaki
kişilere ise Microsoft'un PocketOutlook kütüphanesiyle erişiyorum. Menüler Türkçe.

| Yol | İçinde ne var? |
|---|---|
| [`SIMan/SIMan/SIM.cs`](SIMan/SIMan/SIM.cs) | SIM fonksiyonlarını saran sınıf |
| [`SIMan/SIMan/Form1.cs`](SIMan/SIMan/Form1.cs) | Ekran ve bütün işlemler |
| [`SIMan/SIManInstaller`](SIMan/SIManInstaller) | Bilgisayardan ActiveSync ile kurulum |
| [`SIMan/SIManSETUP`](SIMan/SIManSETUP) | Telefon için CAB paketi |

.NET Compact Framework'ten SIM kartla konuşmak istiyorsanız `SIM.cs` ile başlayın. Kısa bir dosya, olduğu gibi alıp
kullanabilirsiniz.

## Lisans

MIT. Dilediğiniz gibi kullanın, ayrıntısı [`LICENSE`](LICENSE) dosyasında.

Ben Süleyman Günel. Windows Mobile günlerinden kalan diğer el terminali işimi merak ederseniz
[OnlineBillingMobileClient](https://github.com/suleymangunel/OnlineBillingMobileClient) projeme göz atabilirsiniz.

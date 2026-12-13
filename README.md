<p align="center">
  <img src="icon.png" width="120" alt="ww1cron ikonu" />
</p>

<h1 align="center">ww1cron</h1>

<p align="center">
  <b>Birinci Dünya Savaşı'nı (1914–1918) yıl yıl gösteren interaktif harita</b><br/>
  <a href="https://nellpie.github.io/ww1cron/">▶ Uygulamayı aç</a>
</p>

![Bilgisayarda ww1cron](screenshots/masaustu.jpg)

## Nedir?

ww1cron, Birinci Dünya Savaşı sırasında dünya haritasının nasıl değiştiğini görmeni sağlayan, tarayıcıda çalışan küçük bir uygulama. 1914'ten 1918'e kadar her yıl için iki ayrı harita var:

- **Ülke Sınırları:** O yıl hangi devletin nereye kadar uzandığını gösterir.
- **İttifak Haritası:** Hangi ülkenin İtilaf, hangisinin İttifak tarafında olduğunu renklerle gösterir.

Haritanın üzerindeki bayraklara dokunduğunda o ülkenin savaştaki rolünü anlatan kısa bir bilgi kartı açılır.

## Nasıl kullanılır?

| Ne yapmak istiyorsun? | Telefonda | Bilgisayarda |
|---|---|---|
| Haritayı kaydır | Parmakla sürükle | Fareyle sürükle |
| Yakınlaştır / uzaklaştır | İki parmakla aç-kapa | Fare tekerleği |
| Başa dön | Haritaya iki kez dokun | Haritaya çift tıkla |
| Yıl değiştir | Alttaki ‹ › düğmeleri | ← / → tuşları |
| Harita türünü değiştir | "Ülke Sınırları" düğmesi | Aynı |
| Ülke bilgisi | Bayrağa dokun ya da sol alttaki listeden seç | Aynı |
| Bilgi kartını kapat | Haritaya dokun ya da × | Esc tuşu |

Bilgi kartındaki **"Wikipedia'da oku"** düğmesi seni o ülkenin Wikipedia sayfasına götürür.

## Telefona uygulama gibi kurma

Kurulum gerekmez, ama istersen ana ekrana ekleyebilirsin:

- **iPhone (Safari):** Paylaş düğmesi → **Ana Ekrana Ekle**
- **Android (Chrome):** Sağ üstteki ⋮ menüsü → **Ana ekrana ekle**

Böylece ww1cron kendi ikonuyla, tam ekran açılır.

![Telefonda ww1cron](screenshots/telefon.jpg)

## Haritadaki ülkeler

**İtilaf tarafı:** Birleşik Krallık, Fransa, Rus İmparatorluğu, Belçika, Sırbistan, İtalya, Romanya, Yunanistan, Çin, Britanya Hindistanı, ABD (ortak güç), Necd ve Hasa Emirliği (İngiliz himayesinde)

**İttifak tarafı:** Almanya, Avusturya-Macaristan, Osmanlı İmparatorluğu, Bulgaristan, Senusiler, Cebel-i Şammar

**Tarafsız:** İran

## Dosyalar

```
index.html      Uygulamanın kendisi (tek dosya)
maps/           Her yıl için ülke ve ittifak haritaları
flags/          Ülke bayrakları
manifest.json   "Ana ekrana ekle" ayarları
icon.png        Uygulama ikonu
```

Uygulamayı bilgisayarında çalıştırmak istersen `index.html` dosyasını tarayıcıda açman yeterli.

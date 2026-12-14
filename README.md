<div align="center">

<img src="assets/logo.png" alt="Scio logosu" width="120" />

# Scio

**Akademik makaleleri, bilim içeriklerini ve haberleri tek akışta topla, kendi dilinde oku.**

![Expo SDK 58](https://img.shields.io/badge/Expo-SDK%2058-000020?logo=expo&logoColor=white)
![React Native 0.88](https://img.shields.io/badge/React%20Native-0.88-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)

</div>

---

Scio, dağınık kaynaklardaki içeriği tek bir uygulamada toplar, istediğin dile çevirir ve internet yokken bile okuyabilmen için cihazına kaydeder. Hesap açman gerekmez; reklam ve takip aracı yoktur.

## Ekranlar

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/02-kesfet.jpg" width="230" alt="Keşfet ekranı: ilgi alanlarına göre akademik makaleler" /><br /><sub><b>Keşfet</b> — ilgi alanına göre makaleler</sub></td>
    <td align="center"><img src="assets/screenshots/03-bilim.jpg" width="230" alt="Bilim ekranı: Evrim Ağacı yazıları" /><br /><sub><b>Bilim</b> — Evrim Ağacı</sub></td>
    <td align="center"><img src="assets/screenshots/04-teknoloji.jpg" width="230" alt="Teknoloji ekranı: Hacker News gönderileri" /><br /><sub><b>Teknoloji</b> — Hacker News</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/05-gundem.jpg" width="230" alt="Gündem ekranı: Türkiye ve dünyadan haberler" /><br /><sub><b>Gündem</b> — Türkiye ve dünyadan haberler</sub></td>
    <td align="center"><img src="assets/screenshots/01-ilgi-alanlari.jpg" width="230" alt="İlk açılışta ilgi alanı seçimi" /><br /><sub><b>İlk açılış</b> — ilgi alanı seçimi</sub></td>
    <td align="center"><img src="assets/screenshots/06-ayarlar.jpg" width="230" alt="Ayarlar ekranı" /><br /><sub><b>Ayarlar</b> — kaynaklar ve sekmeler</sub></td>
  </tr>
</table>

## Özellikler

| Bölüm | Ne yapar |
|---|---|
| **Keşfet** | arXiv, Semantic Scholar ve OpenAlex'te akademik makale arama; Türkçe sorgular otomatik olarak İngilizceye çevrilir |
| **Bilim** | Evrim Ağacı yazıları |
| **Teknoloji** | Hacker News gönderileri ve yorum sayıları |
| **Gündem** | BBC Türkçe, NTV, Sözcü, Hürriyet, Reuters, The Guardian, Nature, TechCrunch, Ars Technica ve daha fazlası |
| **Kendi kaynakların** | Herhangi bir sitenin adresini yaz, Scio RSS akışını kendisi bulsun |
| **Çeviri** | 17 dil arasında başlık, özet ve tam metin çevirisi; web sayfalarını yerinde çevirme |
| **Yapay zekâ özeti** | Uzun özetleri herkesin anlayacağı 2–3 paragrafa indirme |
| **Çevrimdışı okuma** | Sayfaları görselleri ve düzeniyle birlikte tek dosya olarak kaydetme, çevirisiyle birlikte okuma |
| **Kayıtlılar** | Makaleleri, HN gönderilerini ve Evrim Ağacı yazılarını işaretleyip sonra okuma |
| **İlgi alanları** | Teknoloji, bilim, yapay zekâ, felsefe, tarih… akışı ilgi alanlarına göre şekillendirme |
| **Karanlık mod** | Göz yormayan okuma için koyu tema |

## Çeviri motorları

| Motor | Ücret | Not |
|---|---|---|
| **MyMemory** | Ücretsiz | Varsayılan; anahtar gerekmez, doğrudan telefondan çağrılır |
| **Anthropic** | Kendi API anahtarınla | Çeviri ve özet |
| **OpenAI** | Kendi API anahtarınla | Çeviri ve özet |
| **Groq** | Kendi API anahtarınla | Hızlı çeviri ve özet |
| **Google Gemini** | Kendi API anahtarınla | Çeviri ve özet |

API anahtarın yalnızca cihazının güvenli deposunda şifreli tutulur ve her istekte sadece seçtiğin sağlayıcıya iletilir; sunucuda saklanmaz.

## Gizlilik ve güvenlik

- Hesap, reklam, analiz ya da takip aracı yok; kişisel veri toplanmaz.
- Ayarlar, kayıtlar ve indirilen sayfalar yalnızca cihazda durur ve yedeklemeye gönderilmez.
- Uygulama içi tarayıcı yalnızca `http(s)` adresleri açar; yerel dosya erişimi ve açılır pencereler kapalıdır.
- Kaydedilen sayfalardan betikler ve olay işleyicileri temizlenir, sayfalar JavaScript kapalı açılır.
- Sunucu, sayfa çekerken yerel ve özel ağ adreslerini reddeder (SSRF koruması).

Gizlilik politikasının tamamı: [scio-api.scioapp.workers.dev/privacy](https://scio-api.scioapp.workers.dev/privacy)

## Teknoloji

- **Expo SDK 58 · React Native 0.88 · React 19 · TypeScript (strict)**
- **Navigasyon:** Kütüphanesiz; `App.tsx` içinde durum tabanlı, Android geri tuşu `BackHandler` ile
- **Durum yönetimi:** Context API (`SettingsContext`, `SavedArticlesContext`, `DownloadsContext`, `CustomSourcesContext`)
- **Depolama:** AsyncStorage, kayıtlı sayfalar için `expo-file-system`, API anahtarı için `expo-secure-store`
- **Sunucu:** Cloudflare Worker — `/api/search`, `/api/translate`, `/api/summarize`, `/api/extract`, `/privacy`

Ekran ekran akış, veri modeli ve API ayrıntıları için [ARCHITECTURE.md](ARCHITECTURE.md).

## Kurulum

```bash
npm install
npx expo start
```

Telefondaki **Expo Go** uygulamasıyla QR kodu okutarak anında önizleyebilirsin.

## Derleme (EAS Build)

```bash
npx eas-cli login
npx eas-cli build -p android --profile preview      # doğrudan kurulabilen APK
npx eas-cli build -p android --profile production   # Google Play için AAB
```

`production` profili her derlemede `versionCode` değerini otomatik artırır.

## Proje yapısı

```
App.tsx                 Uygulama kabuğu, sekmeler ve gezinme
src/
  api/                  Kaynaklar (HN, RSS, haberler, arama), çeviri istemcisi, sayfa kaydetme
  components/           Ortak bileşenler (arama çubuğu, filtreler, dil düğmesi, animasyon)
  hooks/                İçerik çevirisi ve gecikmeli arama
  screens/              Keşfet, Bilim, Teknoloji, Gündem, okuyucular, ayarlar…
  store/                Context'ler ve kayıtlı sayfa deposu
  theme/                Açık ve koyu renk paleti
  utils/                URL, arama ve çeviri yardımcıları
assets/                 İkon, logo ve açılış ekranı görselleri
```

## Bilinen sınırlar

- Test altyapısı henüz yok.
- Uzun listeler `ScrollView` ile çiziliyor; mevcut öğe sayılarında sorun çıkarmıyor.
- `DESIGN.md` ve `DESIGN_STITCH_REFERENCE.ts` tasarım araçları için hazırlanmış referanslardır, uygulama kodunda kullanılmaz.

[![SeaPMS · Birden fazla otel, tek ön büro](assets/kapak.jpg)](https://www.hikmetkarsen.com/projeler/seapms)

[English](README.en.md)　·　[Nasıl yapıldı? ↗](https://www.hikmetkarsen.com/projeler/seapms)　·　[Hikmet Karsen](https://github.com/karsenhikmet)

# Birden fazla otel, tek ön büro

SeaPMS oda tiplerini, gecelik fiyatları, misafirleri ve rezervasyonları aynı sistemde yönetir. Her otelin çalışanları yalnızca yetkili oldukları otelin kayıtlarına erişir.

**PostgreSQL · React · TypeScript**

## İki resepsiyonist aynı anda 204’ü seçerse?

Bir oda tipinde boş yer olmasıyla belirli bir odanın boş olması iki ayrı kural. Resepsiyon görevlisi odayı seçtikten sonra başka biri de aynı numarayı seçebilir. PostgreSQL çakışan geceler için ikinci atamayı kayıt anında reddeder.

## Sistem mimarisi

```mermaid
flowchart TD
    A["Ön büro"] --> B["Yetki kontrolü"] --> C[("PostgreSQL")]
    C --> D["Oda tipi kapasitesi"]
    C --> E["Oda ve tarih çakışması"]
```

| Eşzamanlılık senaryosu | Beklenen sonuç |
| --- | --- |
| Aynı oda ve geceler için 50 atama | 1 kabul, 49 ret |
| 3 boş yer için 50 rezervasyon | 3 kabul, 47 ret |

## Proje durumu

Oda tanımları, çocuk fiyatlandırması, misafir kaydı ve rezervasyon altyapısı hazır. Giriş, çıkış, misafir hesabı ve gün sonu incelemede. Gerçek otel pilotu planlanıyor.

*Bu repo projenin teknik tanıtımını içerir. Uygulama kaynak kodu gizlidir.*

---

Diğer projeler　·　[Ord](https://github.com/karsenhikmet/Ord-Showcase) · [Okul Giriş](https://github.com/karsenhikmet/School-Access-Showcase)　·　[İletişim](mailto:hikmet@hikmetkarsen.com)

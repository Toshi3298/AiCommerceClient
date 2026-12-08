# AiCommerce Client

**Türkçe** | [English](README.en.md)

Yapay zekâ destekli bir e-ticaret uygulamasının Angular arayüzü. İki bölümü vardır: müşterilerin kullandığı mağaza ve yöneticilerin kullandığı panel.

Backend ayrı bir repodadır: [AiCommerceApi](https://github.com/Toshi3298/AiCommerceApi).

## Özellikler

**Mağaza**

- Ana sayfa, ürün listesi ve ürün detayı.
- Arama kutusunda otomatik tamamlama ve ürün için hızlı bakış penceresi.
- **Yapay zekâ ile arama** (`/ai-search`): "20 bin TL altı en ucuz Samsung telefon" gibi doğal bir cümleyle ürün bulma.
- **Bia alışveriş asistanı:** Mağaza sayfalarında açılan sohbet penceresi. Ürün arar, detay gösterir ve onay alarak sepete ekler.
- Kayıt ve giriş, sepet, ödeme adımı, siparişlerim ve sipariş detayı.

**Yönetim paneli** (`/admin`, yalnızca Admin rolü)

- Özet ekranı (dashboard)
- Ürün, kategori ve sipariş yönetimi; sipariş durumu değiştirme

## Kullanılan teknolojiler

| Alan | Teknoloji |
|---|---|
| Çatı | Angular 21 (standalone bileşenler), TypeScript |
| Arayüz | PrimeNG 21, Tailwind CSS 4, PrimeIcons |
| Grafik | Chart.js |
| Şablon | [Sakai](https://github.com/primefaces/sakai-ng) yönetim şablonu üzerine kuruldu |
| Yayın | Vercel |

## Klasör yapısı

```
src/app/
  core/
    services/       API servisleri (auth, product, cart, order, ai-search, bia-agent, admin-*)
    guards/         authGuard (giriş zorunlu), adminGuard (Admin rolü zorunlu)
    interceptors/   auth.interceptor: her isteğe JWT token'ı ekler
    models/         API veri tipleri
  shared/           ortak bileşenler (ai-shopping-assistant, product-search-autocomplete, product-quick-view ...)
  pages/            sayfalar (store-home, products, ai-search, cart, checkout, orders, admin-* ...)
  layout/           panel menüsü ve iskeleti
src/environments/   API adresi (yerel ve canlı)
src/assets/         şablonun görsel dosyaları (git submodule)
```

## Kurulum

### Gerekenler

- Node.js 20 veya üstü
- Çalışan bir [AiCommerceApi](https://github.com/Toshi3298/AiCommerceApi). Yerelde varsayılan adres `http://localhost:5041` olur.

### Çalıştırma

`src/assets` bir git submodule olduğu için repoyu şöyle klonlayın:

```bash
git clone --recurse-submodules https://github.com/Toshi3298/AiCommerceClient.git
cd AiCommerceClient
npm install
npm start
```

Repoyu daha önce submodule olmadan klonladıysanız şunu çalıştırın: `git submodule update --init`.

Uygulama `http://localhost:4200` adresinde açılır. API'nin CORS ayarı bu adrese izin verir.

### API adresi

| Dosya | Ortam | Adres |
|---|---|---|
| `src/environments/environment.ts` | yerel | `http://localhost:5041/api` |
| `src/environments/environment.production.ts` | canlı | yayındaki API (Azure Container Apps) |

### Diğer komutlar

```bash
npm run build    # canlı derleme, dist/ klasörüne
npm test         # birim testleri (Karma + Jasmine)
npm run format   # Prettier ile biçimlendirme
```

## Yayın

Proje Vercel'de yayınlanır. `vercel.json` tüm yolları `index.html`'e yönlendirir. Böylece sayfa yenilendiğinde Angular yönlendirmesi bozulmaz.

## Lisans

MIT. Ayrıntılar `LICENSE.md` dosyasında (Sakai şablonunun lisansı).

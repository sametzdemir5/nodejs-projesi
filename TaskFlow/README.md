# TaskFlow · Türkçe API rehberi

TaskFlow, Node.js ile backend programlama eğitimi kapsamında geliştirilen bir görev yönetimi API’sidir. Bu rehberde Postman ile bir görev oluşturup durumunu güncelleyecek ve yalnızca oluşturduğunuz test kaydını sileceksiniz.

[Proje özeti](../README.md) · [Rotalar](./routes/tasks.js) · [Görev işlemleri](./controllers/taskController.js)

## Kurulum

Node.js ve npm kurulu olmalı. Terminalde [package.json](./package.json) dosyasının bulunduğu `TaskFlow` klasörünü açın.

```bash
npm install
npm start
```

Postman’da `baseUrl` değişkenine `http://localhost:3000/api/tasks` değerini verin. İstek gövdeleri için **Body → raw → JSON** seçin.

## Görevin yaşam döngüsü

| Adım | İstek | Beklenen yanıt |
| --- | --- | --- |
| 1 | `POST {{baseUrl}}` | `201` ve yeni görev |
| 2 | `GET {{baseUrl}}` | `200` ve görev listesi |
| 3 | `GET {{baseUrl}}/{{id}}` | `200` ve ilgili görev |
| 4 | `PUT {{baseUrl}}/{{id}}` | `200` ve güncel görev |
| 5 | `DELETE {{baseUrl}}/{{id}}` | `200` ve silme mesajı |

### 1. Test görevi oluşturun

```json
{
  "title": "Ürün sayfasını kontrol et",
  "description": "Mobil görünümde sepet düğmesini dene",
  "assignee": "Samet",
  "priority": "yüksek"
}
```

Yanıttaki `id` değerini Postman’da `id` değişkenine kaydedin. Sunucu ayrıca `createdAt` alanını ISO 8601 biçiminde üretir. Bu örnekte `status` göndermediğiniz için ilk durum `beklemede` olur.

### 2. Listeyi ve görev detayını karşılaştırın

Tablodaki iki `GET` isteğini çalıştırın. Listedeki test kaydının kimliği ile detay yanıtındaki `id` aynı olmalı.

### 3. Durumu güncelleyin

`PUT` isteğinde yalnızca değişecek alanı gönderin. Denetleyici gelen alanları mevcut kayda ekler veya karşılık gelen değerleri değiştirir.

```json
{ "status": "tamamlandı" }
```

Yanıtta başlık ve sorumlu aynı kalırken durum değişmelidir.

### 4. Test kaydını kaldırın

`DELETE` isteğini kendi test görevinizin kimliğiyle gönderin. Aynı kimlikle tekrar detay istediğinizde `404` ve aşağıdaki gövde döner.

```json
{ "message": "Görev bulunamadı" }
```

## Veriler nerede tutulur?

[Sunucu](./server.js) istekleri günlüğe kaydeder. Görevler [tasks.json](./data/tasks.json) dosyasında saklanır ve sunucu yeniden başlatıldığında korunur. Deneme yaparken örnek veri kullanın. Dosya okunamazsa denetleyici boş bir liste döndürür. Beklenmedik bir boş liste görürseniz yeni kayıt eklemeden önce dosyayı ve JSON biçimini kontrol edin.

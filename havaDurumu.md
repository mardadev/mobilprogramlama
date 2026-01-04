# Flutter: Hava Durumu Uygulaması (HTTP + JSON + setState)

**Kaynak dosya:** `havaDurumu.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile basit bir **Hava Durumu Uygulaması** yaptık.

Özet:
- Kullanıcı bir şehir adı yazar.
- Butona basınca OpenWeatherMap API’sine istek atılır.
- Gelen JSON cevap çözülür (decode).
- Ekranda şehir adı, sıcaklık ve hava açıklaması gösterilir.

Bu örnek hem Flutter UI’ı hem de API ile çalışmayı öğretir.

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create hava_durumu_app
   cd hava_durumu_app
   ```

2. `pubspec.yaml` içine `http` paketini ekle:
   ```yaml
   dependencies:
     flutter:
       sdk: flutter
     http: ^1.0.0
   ```

3. Paketleri çek:
   ```bash
   flutter pub get
   ```

4. `lib/main.dart` içeriğini bu dosyayla değiştir.

5. Çalıştır:
   ```bash
   flutter run
   ```

---

## 1) Kullanılan Paketler ve Nedenleri

- `package:http/http.dart`  
  → API’ye GET isteği atmak için

- `dart:convert`  
  → JSON’u Dart Map’e çevirmek için (`json.decode`)

---

## 2) `WeatherPage` neden StatefulWidget?

Çünkü ekrandaki veri değişiyor:
- İlk açılışta `weatherData == null`
- Butona basınca veri geliyor ve ekranda yeni bilgi görünmesi gerekiyor

Bu yüzden state tutuyoruz:

```dart
Map<String, dynamic>? weatherData;
```

---

## 3) Şehir girdisini almak (TextEditingController)

```dart
final TextEditingController cityController = TextEditingController();
```

Kullanıcı TextField’a yazınca:
- `cityController.text` ile şehir adını alıyoruz.

---

## 4) API çağrısı (getWeather)

```dart
Future<void> getWeather() async {
  final city = cityController.text.trim();
  if (city.isEmpty) return;

  final response = await http.get(Uri.parse(url));
  ...
}
```

- `async/await` ile HTTP isteği “beklenebilir” hale gelir.
- `statusCode == 200` ise işlem başarılı demektir.

Başarılıysa:
- `json.decode(response.body)` ile JSON çözülür
- `setState` ile `weatherData` güncellenir

Başarısızsa:
- `weatherData = null` yapılır
- `SnackBar` ile “Şehir bulunamadı!” gösterilir

---

## 5) Ekranda koşullu gösterim

```dart
weatherData == null
  ? const Text("Henüz veri yok")
  : Column(...)
```

Bu, Flutter’da çok kullanılan bir desendir:
- Veri yokken farklı UI
- Veri gelince farklı UI

---

## Güvenlik Notu (Çok Önemli)

Kod içinde API key’i düz metin olarak duruyor. Bu eğitim için olabilir ama gerçek projede:
- API key’i GitHub’a push etmemek gerekir.
- `.env` veya güvenli saklama yöntemleri kullanılmalı.

---

## İyileştirme Önerileri

- “Loading...” göstermek (istek atılırken)
- Hata mesajlarını daha detaylı göstermek
- Hava durumuna göre ikon göstermek
- Son aranan şehirleri kaydetmek

---

## Kod

```dart
import 'package:flutter/material.dart'; // Flutter arayüz bileşenlerini kullanmamızı sağlar
import 'package:http/http.dart' as http; // API isteği atmak için gerekli kütüphane
import 'dart:convert'; // JSON verisini çözmek için kullanılır
void main() {
  runApp(const MyApp()); // Uygulamayı başlatan fonksiyon
}
class MyApp extends StatelessWidget {
  const MyApp({super.key}); // StatelessWidget kurucu metodu
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false, // sağ üstteki DEBUG yazısını kapatır
      home: const WeatherPage(), // ana sayfa olarak WeatherPage'i açar
    );
  }
}
class WeatherPage extends StatefulWidget {
  const WeatherPage({super.key}); // stateful widget kurucusu
  @override
  State<WeatherPage> createState() => _WeatherPageState(); // state sınıfı
}
class _WeatherPageState extends State<WeatherPage> {
  final TextEditingController cityController = TextEditingController();
  // Şehir ismini kullanıcıdan almak için kullanılan kontrolcü
  Map<String, dynamic>? weatherData;
  // API'den gelen verileri saklamak için değişken
  Future<void> getWeather() async {
    // API isteğini atan fonksiyon
    final city = cityController.text.trim(); // kullanıcıdan alınan şehir ismi
    if (city.isEmpty) return; // şehir boşsa hiçbir şey yapma
    final url =
        "https://api.openweathermap.org/data/2.5/weather?q=$city&appid=637c0b6ddb399466a022ebd334cfc4de&units=metric&lang=tr";
    // OpenWeatherMap API URL'sini oluşturuyoruz (senin API keyinle)
    final response = await http.get(Uri.parse(url));
    // API'ye GET isteği gönderiyoruz
    if (response.statusCode == 200) {
      // 200 => istek başarılı olduğunda çalışır
      setState(() {
        weatherData = json.decode(response.body);
        // Gelen JSON verisini çözüp değişkene kaydediyoruz
      });
    } else {
      // Şehir bulunamadı veya hata oluştu
      setState(() {
        weatherData = null; // veriyi sıfırla
      });
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text("Şehir bulunamadı!")),
        // Ekrana hata mesajı göster
      );
    }
  }
  // APİ ÇEKTİĞİMİZ YERİ SINAVDA SORABİLİR HOCA
  @override
  Widget build(BuildContext context) {
    // Arayüzü oluşturan fonksiyon
    return Scaffold(
      appBar: AppBar(
        title: const Text("Hava Durumu Uygulaması"), // üstteki başlık
      ),
      body: Padding(
        padding: const EdgeInsets.all(16.0), // sayfa kenar boşluğu
        child: Column(
          children: [
            TextField(
              controller: cityController, // kullanıcı şehir ismi yazacağı yer
              decoration: const InputDecoration(
                border: OutlineInputBorder(),
                labelText: "Şehir adı girin", // yazı kutusunun etiketi
              ),
            ),
            const SizedBox(height: 20), // boşluk bırak
            ElevatedButton(
              onPressed: getWeather, // butona basınca API çağrılır
              child: const Text("Hava Durumunu Getir"),
            ),
            const SizedBox(height: 20), // boşluk
            weatherData == null
                ? const Text("Henüz veri yok") // ilk açılışta görünen yazı
                : Column(
              // API bilgisi geldiyse burası çalışır
              children: [
                Text(
                  "Şehir: ${weatherData!['name']}", // şehrin adı
                  style: const TextStyle(fontSize: 20),
                ),
                Text(
                  "Sıcaklık: ${weatherData!['main']['temp']}°C", // sıcaklık bilgisi
                  style: const TextStyle(fontSize: 20),
                ),
                Text(
                  "Durum: ${weatherData!['weather'][0]['description']}", // hava durumu açıklaması
                  style: const TextStyle(fontSize: 20),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu uygulama hangi amaçla yapılmıştır?

- **A)** ToDo listesi
- **B)** Şehir adına göre hava durumu verisi çekmek
- **C)** Sayı tahmin oyunu
- **D)** Arka plan rengi seçmek

### Soru 2

HTTP isteği atmak için hangi paket kullanılmış?

- **A)** dart:math
- **B)** package:http/http.dart
- **C)** package:shared_preferences
- **D)** package:provider

### Soru 3

JSON verisini Dart objesine çevirmek için hangi kütüphane kullanılmış?

- **A)** dart:convert (json.decode)
- **B)** dart:io
- **C)** dart:math
- **D)** dart:async

### Soru 4

Kullanıcının şehir girişi hangi nesneyle yönetiliyor?

- **A)** Random
- **B)** TextEditingController
- **C)** FutureBuilder
- **D)** ListView

### Soru 5

`getWeather` fonksiyonu neden `async`?

- **A)** UI daha güzel görünsün diye
- **B)** HTTP isteği asenkron çalıştığı için await kullanılacak
- **C)** Switch-case için
- **D)** Sadece zorunlu

### Soru 6

HTTP isteği başarılıysa (statusCode 200) ne yapılıyor?

- **A)** Uygulama kapanıyor
- **B)** JSON decode edilip weatherData state’ine yazılıyor
- **C)** Liste temizleniyor
- **D)** Renk değişiyor

### Soru 7

Şehir bulunamazsa kullanıcıya nasıl bildirim yapılıyor?

- **A)** Console print
- **B)** SnackBar ile mesaj gösteriliyor
- **C)** AlertDialog açılıyor
- **D)** Hiç bildirim yok

### Soru 8

Ekranda veri yokken hangi yazı gösteriliyor?

- **A)** Loading...
- **B)** Henüz veri yok
- **C)** Hata
- **D)** 0

### Soru 9

Sıcaklık bilgisi JSON içinde hangi alanla okunuyor?

- **A)** weatherData['temp']
- **B)** weatherData['main']['temp']
- **C)** weatherData['city']['temp']
- **D)** weatherData['data'][0]

### Soru 10

API URL’inde `units=metric` ne işe yarar?

- **A)** Sıcaklığı Kelvin yapar
- **B)** Sıcaklığı Celsius (°C) yapmak için kullanılır
- **C)** Dili İngilizce yapar
- **D)** Şehri değiştirir

## Cevap Anahtarı

1. B
2. B
3. A
4. B
5. B
6. B
7. B
8. B
9. B
10. B

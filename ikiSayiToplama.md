# Flutter: İki Sayıyı Toplama Uygulaması (TextField + setState)

**Kaynak dosya:** `ikiSayiToplama.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile çok klasik bir başlangıç uygulaması yaptık:

✅ Kullanıcı iki sayı giriyor  
✅ “Topla” butonuna basıyor  
✅ Sonuç ekranda yazıyor

Bu örnek, özellikle şu konuları öğrenmek için çok iyidir:

- **StatelessWidget vs StatefulWidget**
- **TextField ve TextEditingController**
- **setState ile ekranda güncelleme**
- **Girdi doğrulama (tryParse)**

---

## Projeyi Çalıştırma (Yeni Başlayanlar İçin)

1. Bir Flutter projesi oluştur:
   ```bash
   flutter create iki_sayi_toplama
   cd iki_sayi_toplama
   ```

2. `lib/main.dart` dosyasının içini bu dosyadaki kodla değiştir.

3. Çalıştır:
   ```bash
   flutter run
   ```

---

## Uygulamanın Yapısı

### 1) `main()` ve `runApp`
Flutter’da uygulama şu şekilde başlar:

```dart
void main() {
  runApp(const MyApp());
}
```

`runApp`, ekrana çizilecek “en üst widget”ı çalıştırır.

---

## 2) `MyApp` (StatelessWidget)

`MyApp` sadece uygulamanın genel ayarlarını verir:
- `MaterialApp`
- `theme`
- `home`

Stateless çünkü kendi içinde değişen bir veri tutmuyor.

---

## 3) `NumberAdderPage` (StatefulWidget)

Bu sayfa **StatefulWidget** çünkü:
- Kullanıcı yazdıkça veri değişiyor
- Butona basınca sonuç değişiyor

---

## 4) TextField + TextEditingController

Her TextField’ın bir kontrolcüsü var:

```dart
final TextEditingController _controller1 = TextEditingController();
final TextEditingController _controller2 = TextEditingController();
```

Bu sayede:
- `_controller1.text` ile yazılan metni alabiliyoruz.

---

## 5) Toplama işlemi: `_calculateSum()`

Bu fonksiyon:
1. TextField’lardaki metni alır.
2. `double.tryParse` ile sayıya çevirmeye çalışır.
3. İkisi de geçerliyse toplar ve sonucu yazar.
4. Geçersizse uyarı metni yazar.

**Neden `tryParse`?**  
Çünkü kullanıcı “abc” yazarsa uygulama çökmek yerine `null` döner ve biz hata mesajı gösterebiliriz.

---

## 6) `setState` neden önemli?

`setState`, Flutter’a şunu söyler:
> “Ben bir veri değiştirdim, ekranı yeniden çiz.”

Bu olmazsa değişken değişse bile ekranda güncellenmez.

---

## İyileştirme Önerileri

- Toplama sonrası TextField’ları temizlemek (controller.clear)
- Boş bırakılırsa “lütfen doldurun” uyarısı
- Sonucu daha güzel göstermek (SnackBar vb.)

---

## Kod

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'sayi toplama uygulaması',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: const NumberAdderPage(),
    );
  }
}

// iki metin kutusunun durumunu yönetecek olan statefulwidget
class NumberAdderPage extends StatefulWidget {
  const NumberAdderPage({super.key});
  @override
  State<NumberAdderPage> createState() => _NumberAdderPageState();
}

// Durumu (state) ve arayüzü oluşturan sınıf
class _NumberAdderPageState extends State<NumberAdderPage> {
  // 1. teexteditingcontroller
  final TextEditingController _controller1 = TextEditingController();
  final TextEditingController _controller2 = TextEditingController();
  // 2. durum değişkeni: toplama sonucunu tutmak için kullanılır
  String _sumResult = "sonuç : 0";
  // 3. toplama işlemi fonksiyon
  void _calculateSum() {
    String numText1 = _controller1.text;
    String numText2 = _controller2.text;
    double? number1 = double.tryParse(numText1);
    double? number2 = double.tryParse(numText2);
    if (number1 != null && number2 != null) {
      double sum = number1 + number2;
      setState(() {
        _sumResult = "Sonuç: $sum";
      });
    } else {
      setState(() {
        _sumResult = "Lütfen geçerli sayılar giriniz.";
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sayı Toplama Uygulaması')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: _controller1,
              keyboardType: TextInputType.number,
              decoration: const InputDecoration(
                labelText: 'Birinci Sayı',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 16),
            TextField(
              controller: _controller2,
              keyboardType: TextInputType.number,
              decoration: const InputDecoration(
                labelText: 'İkinci Sayı',
                border: OutlineInputBorder(),
              ),
            ),
            const SizedBox(height: 24),
            ElevatedButton(
              onPressed: _calculateSum,
              child: const Text('Topla'),
            ),
            const SizedBox(height: 24),
            Text(
              _sumResult,
              style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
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

Flutter uygulamasını başlatmak için kullanılan fonksiyon hangisidir?

- **A)** print()
- **B)** runApp()
- **C)** mainApp()
- **D)** setState()

### Soru 2

Bu uygulamada iki sayı girişi hangi widget ile alınır?

- **A)** TextField
- **B)** Container
- **C)** ListView
- **D)** Image

### Soru 3

`NumberAdderPage` neden `StatefulWidget` olarak yazılmıştır?

- **A)** Çünkü hiç değişmeyen sabit bir ekran
- **B)** Çünkü toplam sonucu değişip ekrana yansıtılacak
- **C)** Çünkü sadece tema değiştirecek
- **D)** Çünkü HTTP isteği atacak

### Soru 4

Kullanıcının yazdığı metni okumak için hangi sınıf kullanılır?

- **A)** Random
- **B)** TextEditingController
- **C)** Future
- **D)** Map

### Soru 5

`double.tryParse(...)` başarısız olursa ne döndürür?

- **A)** 0
- **B)** -1
- **C)** null
- **D)** Hata fırlatır

### Soru 6

Sonucu ekranda güncellemek için hangi fonksiyon çağrılır?

- **A)** build()
- **B)** setState()
- **C)** dispose()
- **D)** initState()

### Soru 7

TextField’da sadece sayı klavyesi açmak için hangi özellik kullanılır?

- **A)** controller
- **B)** keyboardType: TextInputType.number
- **C)** decoration
- **D)** padding

### Soru 8

`Scaffold` widget’ının temel amacı nedir?

- **A)** HTTP isteği atmak
- **B)** Material tasarım sayfa iskeleti (AppBar, body vb.) sağlamak
- **C)** JSON parse etmek
- **D)** Rastgele renk seçmek

### Soru 9

Bu uygulamada “Topla” butonuna basınca hangi fonksiyon çalışır?

- **A)** _calculateSum
- **B)** build
- **C)** main
- **D)** runApp

### Soru 10

Geçersiz giriş olduğunda kullanıcıya ne gösteriliyor?

- **A)** Uygulama kapanıyor
- **B)** _sumResult metni 'Lütfen geçerli sayılar giriniz.' oluyor
- **C)** Sayılar otomatik 0 kabul ediliyor
- **D)** Ekran tamamen siyah oluyor

## Cevap Anahtarı

1. B
2. A
3. B
4. B
5. C
6. B
7. B
8. B
9. A
10. B

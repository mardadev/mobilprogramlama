# Flutter: Rastgele Arka Plan Rengi (Random + setState + do-while)

**Kaynak dosya:** `rastgeleArkaPlan.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile küçük ama öğretici bir uygulama yaptık:

✅ Butona basınca arka plan rengi **rastgele** değişiyor  
✅ Renkler “koyu renkler” listesinden seçiliyor  
✅ Aynı renk üst üste seçilmesin diye kontrol var

Bu örnek şunları öğretir:

- `dart:math` ile **Random**
- `List<Color>` ile renk havuzu oluşturma
- `do-while` ile “aynısı gelmesin” kontrolü
- `setState` ile arka plan güncelleme
- `AppBar actions` kullanımı

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create rastgele_arka_plan
   cd rastgele_arka_plan
   ```

2. `lib/main.dart` dosyasını bu kodla değiştir.

3. Çalıştır:
   ```bash
   flutter run
   ```

---

## Kodun Mantığı

### 1) Başlangıç rengi

```dart
Color _arkaPlanRengi = Colors.red.shade900;
```

### 2) Koyu renk listesi

```dart
final List<Color> _koyuRenkler = <Color>[ ... ];
```

Bu liste “seçim havuzu” gibi davranır.

### 3) Rastgele seçim fonksiyonu

```dart
void _rastgeleArkaPlanAyarla() {
  final random = Random();
  Color sonrakiRenk;
  do {
    sonrakiRenk = _koyuRenkler[random.nextInt(_koyuRenkler.length)];
  } while (sonrakiRenk == _arkaPlanRengi && _koyuRenkler.length > 1);

  setState(() {
    _arkaPlanRengi = sonrakiRenk;
  });
}
```

- `do-while` ile:
  - yeni renk seçiliyor
  - eğer eskiyle aynıysa tekrar seçiliyor

### 4) Arka planı değiştirmek

`Scaffold(backgroundColor: _arkaPlanRengi)` ile arka plan direkt state’ten besleniyor.

### 5) ARGB değerini yazdırmak

```dart
_arkaPlanRengi.value.toRadixString(16).toUpperCase()
```

Bu ifade rengi hex formatta görmek için güzel bir detay.

---

## İyileştirme Önerileri

- Renk geçişine animasyon eklenebilir (`AnimatedContainer`)
- Kullanıcı “renk geçmişi” görebilir
- Renk listesini kullanıcı değiştirebilir

---

## Kod

```dart
import 'dart:math';
import 'package:flutter/material.dart';

void main() {
  runApp(const RastgeleArkaPlanApp());
}

class RastgeleArkaPlanApp extends StatelessWidget {
  const RastgeleArkaPlanApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Rastgele Koyu Arka Plan',
      debugShowCheckedModeBanner: false,
      themeMode: ThemeMode.dark,
      theme: ThemeData.dark(useMaterial3: true),
      home: const RastgeleArkaPlanEkrani(),
    );
  }
}

class RastgeleArkaPlanEkrani extends StatefulWidget { //************* stateful önemli ***********
  const RastgeleArkaPlanEkrani({super.key});
//container konusuna da bakmalısın
  @override
  State<RastgeleArkaPlanEkrani> createState() => _RastgeleArkaPlanEkraniState();
}

class _RastgeleArkaPlanEkraniState extends State<RastgeleArkaPlanEkrani> {
  // Başlangıç arka plan rengi (koyu).
  Color _arkaPlanRengi = Colors.red.shade900;

  // Koyu renklerden oluşan liste (rastgele seçim buradan yapılacak).
  final List<Color> _koyuRenkler = <Color>[
    Colors.red.shade900,        // Koyu Kırmızı
    Colors.deepPurple.shade900, // Koyu Mor
    Colors.teal.shade900,       // Koyu Camgöbeği
    Colors.brown.shade900,      // Koyu Kahverengi
    Colors.indigo.shade900,     // Koyu Gece Mavisi
    Colors.blueGrey.shade900,   // Koyu Mavi-Gri
    Colors.green.shade900,      // Koyu Yeşil
    Colors.blue.shade900,       // Koyu Mavi
    Colors.deepOrange.shade900, // Koyu Turuncu
    Colors.cyan.shade900,       // Koyu Camgöbeği (alternatif)
  ];

  // Rastgele koyu bir renk seçen fonksiyon.
  void _rastgeleArkaPlanAyarla() {
    final random = Random();
    Color sonrakiRenk;
    do {
      sonrakiRenk = _koyuRenkler[random.nextInt(_koyuRenkler.length)];
    } while (sonrakiRenk == _arkaPlanRengi && _koyuRenkler.length > 1);

    setState(() {
      _arkaPlanRengi = sonrakiRenk;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: _arkaPlanRengi,
      appBar: AppBar(
        title: const Text('Rastgele Koyu Arka Plan'),
        backgroundColor: Colors.black,
        foregroundColor: Colors.white,
        centerTitle: true,
        actions: [
          IconButton(
            tooltip: 'Rengi Rastgele Yap',
            icon: const Icon(Icons.shuffle),
            onPressed: _rastgeleArkaPlanAyarla,
          ),
        ],
      ),
      body: Center(
        child: Container(
          padding: const EdgeInsets.all(20),
          decoration: BoxDecoration(
            color: Colors.white.withOpacity(0.06), // Hafif çerçeve
            borderRadius: BorderRadius.circular(12),
          ),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'Butona tıklayınca arka plan rengi rastgele seçilir.',
                textAlign: TextAlign.center,
                style: TextStyle(
                  color: Colors.white,
                  fontWeight: FontWeight.w600,
                ),
              ),
              const SizedBox(height: 16),
              // Gövdede de bir buton sunuyoruz (AppBar dışında)
              ElevatedButton.icon(
                onPressed: _rastgeleArkaPlanAyarla,
                style: ElevatedButton.styleFrom(
                  backgroundColor: Colors.white.withOpacity(0.15),
                  foregroundColor: Colors.white,
                  padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
                  shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(10)),
                ),
                icon: const Icon(Icons.shuffle),
                label: const Text('Rengi Rastgele Yap'),
              ),
              const SizedBox(height: 12),
              // Bilgi etiketi: seçili rengin ARGB değeri
              Text(
                'Mevcut ARGB: ${_arkaPlanRengi.value.toRadixString(16).toUpperCase()}',
                style: const TextStyle(color: Colors.white70, fontSize: 12),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu uygulamanın temel özelliği nedir?

- **A)** Radio ile renk seçmek
- **B)** Butona basınca arka planı rastgele koyu renge çevirmek
- **C)** İki sayı toplamak
- **D)** Görev listesini göstermek

### Soru 2

Rastgele seçim yapmak için hangi sınıf kullanılmıştır?

- **A)** Random
- **B)** Future
- **C)** Map
- **D)** TextEditingController

### Soru 3

Koyu renkler hangi veri yapısında tutuluyor?

- **A)** Map
- **B)** List<Color>
- **C)** Set<int>
- **D)** String

### Soru 4

Yeni rengi seçerken aynı rengi tekrar seçmemek için hangi yapı kullanılmış?

- **A)** switch-case
- **B)** do-while
- **C)** try-catch
- **D)** forEach

### Soru 5

Arka plan rengini güncellemek için hangi fonksiyon çağrılıyor?

- **A)** setState
- **B)** runApp
- **C)** compareTo
- **D)** union

### Soru 6

AppBar'daki shuffle ikonu hangi widget ile eklenmiş?

- **A)** IconButton
- **B)** TextButton
- **C)** ListTile
- **D)** RadioListTile

### Soru 7

Uygulamada koyu tema için hangi tema kullanılmış?

- **A)** ThemeData.light()
- **B)** ThemeData.dark(useMaterial3: true)
- **C)** ThemeData() boş
- **D)** ColorScheme.fromSeed

### Soru 8

`_arkaPlanRengi.value.toRadixString(16)` ifadesi ne amaçla kullanılır?

- **A)** Rengi listeye eklemek
- **B)** Rengin ARGB değerini hex olarak göstermek
- **C)** Rengi silmek
- **D)** Rengi mavi yapmak

### Soru 9

Arka plan rengi başlangıçta ne olarak ayarlanmış?

- **A)** Colors.white
- **B)** Colors.red.shade900
- **C)** Colors.green
- **D)** Random()

### Soru 10

Bu uygulamanın StatefullWidget olmasının nedeni nedir?

- **A)** Renk sürekli değiştiği için state tutuluyor
- **B)** Hiç değişen veri yok
- **C)** Sadece import için
- **D)** Çünkü ListView var

## Cevap Anahtarı

1. B
2. A
3. B
4. B
5. A
6. A
7. B
8. B
9. B
10. A

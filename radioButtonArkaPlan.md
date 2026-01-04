# Flutter: RadioListTile ile Arka Plan Rengi Seçme (enum + setState)

**Kaynak dosya:** `radioButtonArkaPlan.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile “koyu tema” üzerinde çalışan bir uygulama yaptık:

✅ Ekranda birden fazla **Radio** seçeneği var (koyu kırmızı, koyu mor, vb.)  
✅ Kullanıcı bir rengi seçince **arka plan rengi** değişiyor

Bu örnek şunları öğretir:

- **enum kullanımı**
- **StatefulWidget ve state yönetimi**
- **RadioListTile**
- Seçilen değeri `groupValue` ile yönetme
- `setState` ile UI güncelleme

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create radio_arka_plan
   cd radio_arka_plan
   ```

2. `lib/main.dart` içeriğini bu dosyayla değiştir.

3. Çalıştır:
   ```bash
   flutter run
   ```

---

## 1) `enum AppColor` Nedir?

Enum, sabit seçenekler listesidir:

```dart
enum AppColor { red, purple, teal, brown }
```

Bu sayede renkleri string yazmak yerine:
- daha güvenli
- daha okunur

şekilde yönetiriz.

---

## 2) Seçili rengi state’te tutma

```dart
AppColor _selectedColor = AppColor.red;
```

Kullanıcı seçim yaptıkça bu değişken güncellenir.

---

## 3) Enum → Color dönüşümü

Enum “sadece isim” taşır. Flutter’da arka plan için gerçek `Color` gerekir.
Bu yüzden bir fonksiyon yazılmış:

```dart
Color _getColorFromEnum(AppColor color) {
  switch(color) { ... }
}
```

---

## 4) RadioListTile Mantığı

Her radio şunu bilir:
- `value`: bu satırın temsil ettiği değer
- `groupValue`: grupta seçili olan değer
- `onChanged`: seçim değişince çalışır

Özet:
- `value == groupValue` ise radio seçili görünür.

---

## 5) setState

Seçim değişince:

```dart
setState(() {
  _selectedColor = newColor;
});
```

Bu olmazsa arka plan değişmez.

---

## İyileştirme Önerileri

- Seçili renge göre arka plan üstünde “seçili renk: ...” yazısı gösterilebilir.
- Renk listesi çoğalırsa enum ve switch büyür; map kullanmak alternatif olabilir.

---

## Kod

```dart

import 'package:flutter/material.dart';

// 1. Renk durumlarını temsil eden enum.
enum AppColor {
red,
purple,
teal,
brown,
}

void main() {
runApp(const RadioBackgroundApp());
}

class RadioBackgroundApp extends StatelessWidget {
const RadioBackgroundApp({super.key});

@override
Widget build(BuildContext context) {
return const MaterialApp(
title: 'Koyu Arka Plan Seçici',
debugShowCheckedModeBanner: false,
// Koyu renkler kullanıldığı için tema parlaklığını (brightness) koyu yapıyoruz.
// Bu, otomatik olarak metin rengini beyaza çevirmeye yardımcı olur.
themeMode: ThemeMode.dark,
home: BackgroundChangerScreen(),
);
}
}

class BackgroundChangerScreen extends StatefulWidget {
const BackgroundChangerScreen({super.key});

@override
State<BackgroundChangerScreen> createState() => _BackgroundChangerScreenState();
}

class _BackgroundChangerScreenState extends State<BackgroundChangerScreen> {
// 2. Başlangıç rengi.
AppColor _selectedColor = AppColor.red;

// 3. Enum değerini KOYU Flutter rengine çeviren fonksiyon.
Color _getColorFromEnum(AppColor color) {
switch (color) {
case AppColor.red:
return Colors.red.shade900; // Koyu Kırmızı
case AppColor.purple:
return Colors.deepPurple.shade900; // Koyu Mor
case AppColor.teal:
return Colors.teal.shade900; // Koyu Camgöbeği
case AppColor.brown:
return Colors.brown.shade900; // Koyu Kahverengi
}
}

@override
Widget build(BuildContext context) {
// 4. Scaffold'un arka plan rengini seçili koyu renge ayarlıyoruz.
return Scaffold(
backgroundColor: _getColorFromEnum(_selectedColor),
appBar: AppBar(
title: const Text('Koyu Arka Plan Seçimi'),
backgroundColor: Colors.black, // Koyu temaya uygun AppBar
foregroundColor: Colors.white,
centerTitle: true,
),
body: Center(
child: Container(
padding: const EdgeInsets.all(20),
decoration: BoxDecoration(
color: Colors.white.withOpacity(0.05), // Koyu arka planda hafif bir çerçeve
borderRadius: BorderRadius.circular(12),
),
child: Column(
mainAxisSize: MainAxisSize.min,
crossAxisAlignment: CrossAxisAlignment.start,
children: AppColor.values.map((AppColor color) {
// 5. Her enum değeri için RadioListTile.
return RadioListTile<AppColor>(
// Koyu arka planda beyaz metin kullanıyoruz.
title: Text(
color.name.toUpperCase(),
style: const TextStyle(fontWeight: FontWeight.bold, color: Colors.white),
),
value: color,
groupValue: _selectedColor,
onChanged: (AppColor? newColor) {
setState(() {
if (newColor != null) {
_selectedColor = newColor;
}
});
},
// Aktif rengi de seçilen koyu rengin daha parlak bir tonu yapıyoruz.
activeColor: _getColorFromEnum(color).withOpacity(0.8),
);
}).toList(),
),
),
),
// Önceki sürümdeki FloatingActionButton kaldırılmıştır.
);
}
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu uygulamanın yaptığı şey nedir?

- **A)** Sayı toplamak
- **B)** Radio buton ile arka plan rengini seçmek
- **C)** Hava durumu göstermek
- **D)** Görev eklemek

### Soru 2

Renk seçenekleri hangi yapı ile tanımlanmış?

- **A)** List<String>
- **B)** Map
- **C)** enum AppColor
- **D)** class Color

### Soru 3

`RadioListTile<AppColor>` içindeki `<AppColor>` neyi belirtir?

- **A)** Bu radio’nun değer tipi AppColor’dır
- **B)** Bu radio sadece int alır
- **C)** Bu widget sadece iOS’ta çalışır
- **D)** Bu widget JSON parse eder

### Soru 4

Radio butonlarda seçili olan değeri tutan değişken hangisidir?

- **A)** _selectedColor
- **B)** _getColorFromEnum
- **C)** ThemeMode
- **D)** title

### Soru 5

`groupValue` ne işe yarar?

- **A)** Radio’ları aynı grup içinde bağlar ve seçili olanı belirler
- **B)** Rengi random yapar
- **C)** Listeyi siler
- **D)** Ekranı kapatır

### Soru 6

Kullanıcı farklı bir radio seçince hangi callback çalışır?

- **A)** onPressed
- **B)** onChanged
- **C)** onTapCancel
- **D)** errorBuilder

### Soru 7

Arka plan rengini enumdan gerçek renge çeviren fonksiyon hangisi?

- **A)** runApp
- **B)** _getColorFromEnum
- **C)** build
- **D)** toRadixString

### Soru 8

Seçim değiştiğinde ekranın güncellenmesi için ne yapılır?

- **A)** print yazmak yeter
- **B)** setState çağrılır
- **C)** for döngüsü çalıştırılır
- **D)** import eklenir

### Soru 9

Bu uygulamada koyu tema kullanmak için hangi ayar yapılmış?

- **A)** themeMode: ThemeMode.dark
- **B)** themeMode: ThemeMode.light
- **C)** themeMode: ThemeMode.system
- **D)** themeMode: null

### Soru 10

Enum değerinin ismini ekranda yazdırmak için hangi özellik kullanılmış?

- **A)** color.value
- **B)** color.name
- **C)** color.text
- **D)** color.id

## Cevap Anahtarı

1. B
2. C
3. A
4. A
5. A
6. B
7. B
8. B
9. A
10. B

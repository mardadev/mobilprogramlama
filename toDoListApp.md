# Flutter: To-Do List Uygulaması (Liste Ekle/Sil, ListView.builder)

**Kaynak dosya:** `toDoListApp.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile basit bir **Görev Listesi (To-Do List) uygulaması** yaptık.

Özellikler:
- Kullanıcı TextField’a görev yazar.
- “Ekle” butonuna basınca görev listeye eklenir.
- Listedeki görevlerin yanında “sil” butonu vardır; basınca görev listeden çıkar.

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create todo_app
   cd todo_app
   ```

2. `lib/main.dart` dosyasını bu kodla değiştir.

3. Çalıştır:
   ```bash
   flutter run
   ```

---

## Öğreneceğin Flutter Konuları

### 1) StatefulWidget ve state yönetimi
Görev listesi sürekli değiştiği için ekran `StatefulWidget` olmalı.

### 2) TextEditingController
TextField içindeki yazıyı okumak için:
```dart
TextEditingController controller = TextEditingController();
```

Okumak:
```dart
String yeniGorev = controller.text.trim();
```

### 3) setState
Listeyi değiştirince ekranda da görünmesi için:
```dart
setState(() {
  gorevler.add(yeniGorev);
});
```

### 4) ListView.builder
Liste eleman sayısı değiştiği için `ListView.builder` çok uygun:

- `itemCount`: kaç eleman var?
- `itemBuilder`: her eleman nasıl çizilecek?

### 5) Expanded
Column içinde ListView kullanırken `Expanded` ile “kalan alanı liste kaplasın” diyoruz.
Bu olmazsa ListView yükseklik problemi yaşayabilir.

---

## Fonksiyonlar

### `gorevEkle()`
- Boş değilse listeye ekler
- TextField’ı temizler

### `gorevSil(index)`
- `removeAt(index)` ile listeden siler

---

## İyileştirme Önerileri

- Görevleri kalıcı yapmak için:
  - SharedPreferences
  - SQLite
  - Hive
- Görevleri “tamamlandı” olarak işaretleme (checkbox)
- Düzenleme (edit) özelliği ekleme

---

## Kod

```dart

import 'package:flutter/material.dart';

void main() {
  runApp(ToDoApp());
}

class ToDoApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Görev Listesi',
      home: ToDoPage(),
    );
  }
}

class ToDoPage extends StatefulWidget {
  @override
  _ToDoPageState createState() => _ToDoPageState();
}

class _ToDoPageState extends State<ToDoPage> {
  List<String> gorevler = [];
  TextEditingController controller = TextEditingController();

  void gorevEkle() {
    String yeniGorev = controller.text.trim();
    if (yeniGorev.isNotEmpty) {
      setState(() {
        gorevler.add(yeniGorev);
      });
      controller.clear();
    }
  }

  void gorevSil(int index) {
    setState(() {
      gorevler.removeAt(index);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Görev Listesi'),
        backgroundColor: Colors.pinkAccent,
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(8.0),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: controller,
                    decoration: InputDecoration(
                      hintText: 'Yeni görev girin',
                      border: OutlineInputBorder(),
                    ),
                  ),
                ),
                SizedBox(width: 8),
                ElevatedButton(
                  onPressed: gorevEkle,
                  child: Text('Ekle'),
                ),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: gorevler.length,
              itemBuilder: (context, index) {
                return Card(
                  margin: EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                  child: ListTile(
                    title: Text(gorevler[index]),
                    trailing: IconButton(
                      icon: Icon(Icons.delete, color: Colors.red),
                      onPressed: () => gorevSil(index),
                    ),
                  ),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu uygulamanın temel amacı nedir?

- **A)** Hava durumu göstermek
- **B)** Görev ekleyip silmek (ToDo listesi)
- **C)** Sayı dönüştürmek
- **D)** Renk seçmek

### Soru 2

Görevler hangi veri yapısında tutuluyor?

- **A)** Set<String>
- **B)** Map<String,int>
- **C)** List<String>
- **D)** double

### Soru 3

Kullanıcının yazdığı görevi almak için hangi sınıf kullanılıyor?

- **A)** TextEditingController
- **B)** Random
- **C)** Future
- **D)** AssetImage

### Soru 4

`controller.text.trim()` ne yapar?

- **A)** Metni büyük harfe çevirir
- **B)** Metnin baş/son boşluklarını siler
- **C)** Metni sayıya çevirir
- **D)** Metni JSON yapar

### Soru 5

Yeni görev ekledikten sonra `controller.clear()` ne işe yarar?

- **A)** Listeyi temizler
- **B)** TextField içini temizler
- **C)** Uygulamayı kapatır
- **D)** Sadece ekrana yazar

### Soru 6

Ekranı güncellemek için görev ekleme/silmede hangi fonksiyon kullanılıyor?

- **A)** runApp
- **B)** setState
- **C)** tryParse
- **D)** compareTo

### Soru 7

Görev listesini dinamik olarak oluşturmak için hangi widget kullanılmış?

- **A)** ListView.builder
- **B)** Row
- **C)** Image.asset
- **D)** RadioListTile

### Soru 8

`Expanded` widget'ı burada neden kullanılmıştır?

- **A)** Liste ekrana sığmazsa hata vermesin, kalan alanı ListView alsın diye
- **B)** Rengi değiştirmek için
- **C)** Sayı toplamak için
- **D)** HTTP isteği için

### Soru 9

Silme işlemi hangi fonksiyonla yapılıyor?

- **A)** gorevEkle
- **B)** gorevSil
- **C)** build
- **D)** main

### Soru 10

ListTile’daki çöp kutusu ikonuna basınca ne olur?

- **A)** Uygulama kapanır
- **B)** İlgili görev listeden kaldırılır
- **C)** Yeni görev eklenir
- **D)** Görev düzenlenir

## Cevap Anahtarı

1. B
2. C
3. A
4. B
5. B
6. B
7. A
8. A
9. B
10. B

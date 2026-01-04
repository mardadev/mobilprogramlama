# Flutter: API'den Liste Çekme Taslağı (Future, http, FutureBuilder)

**Kaynak dosya:** `apiAppListState.dart`

## Bu dosyada ne yaptık / ne yapmayı hedefledik?

Bu dosya, yorum satırlarından ve isimlendirmeden anlaşıldığı kadarıyla bir Flutter uygulamasında:

✅ Bir API’den (JSONPlaceholder) **TODO listesini çekmek**  
✅ Çekilen listeyi ekranda göstermek (muhtemelen `ListView` ile)

amacıyla hazırlanmış bir taslak.

> Not: Dosya şu an **tamamlanmamış** görünüyor. Birçok satır yorum satırı (`//`) halinde ve `fetchTodos` fonksiyonu eksik/parantez hatalı.

---

## Hedeflenen Konu Anlatımı

### 1) API'den veri çekme (HTTP GET)
Genelde şu akış olur:

1. `http.get(...)` ile URL’e istek atılır.
2. `response.statusCode` kontrol edilir.
3. `json.decode(response.body)` ile JSON çözülür.
4. Sonuç `List<dynamic>` veya model sınıfına çevrilir.

### 2) Future ve async/await
HTTP çağrısı zaman aldığı için fonksiyon şöyle olur:

```dart
Future<List<dynamic>> fetchTodos() async { ... }
```

Bu, “daha sonra gelecek bir liste” demektir.

### 3) initState ile bir kez yükleme
StatefulWidget içinde API çağrısını `build` içinde yapmak iyi değildir (her build’te tekrar çağrılır). Genelde:

```dart
@override
void initState() {
  super.initState();
  _futureTodos = fetchTodos();
}
```

### 4) FutureBuilder ile ekrana basma
Future tamamlanana kadar “loading” göstermek ve tamamlanınca listeyi çizmek için:

- `FutureBuilder` kullanılır.

---

## Tamamlanmış Örnek (Öneri)

Aşağıdaki örnek, bu dosyanın amaçladığı şeyi çalışan hale getirir:

```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

void main() => runApp(const ApiAppList());

class ApiAppList extends StatefulWidget {
  const ApiAppList({super.key});

  @override
  State<ApiAppList> createState() => _ApiAppListState();
}

class _ApiAppListState extends State<ApiAppList> {
  late Future<List<dynamic>> _futureTodos;

  Future<List<dynamic>> fetchTodos() async {
    final response = await http.get(
      Uri.parse('https://jsonplaceholder.typicode.com/todos'),
    );

    if (response.statusCode == 200) {
      return json.decode(response.body) as List<dynamic>;
    } else {
      throw Exception('Veri çekilemedi. Kod: ${response.statusCode}');
    }
  }

  @override
  void initState() {
    super.initState();
    _futureTodos = fetchTodos();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: const Text('TODO Listesi (API)')),
        body: FutureBuilder<List<dynamic>>(
          future: _futureTodos,
          builder: (context, snapshot) {
            if (snapshot.connectionState == ConnectionState.waiting) {
              return const Center(child: CircularProgressIndicator());
            }
            if (snapshot.hasError) {
              return Center(child: Text('Hata: ${snapshot.error}'));
            }
            final todos = snapshot.data ?? [];
            return ListView.builder(
              itemCount: todos.length,
              itemBuilder: (context, index) {
                final item = todos[index];
                return ListTile(
                  title: Text(item['title'].toString()),
                  trailing: Icon(
                    item['completed'] == true ? Icons.check : Icons.close,
                  ),
                );
              },
            );
          },
        ),
      ),
    );
  }
}
```

---

## İyileştirme Önerileri

- `Todo` için model sınıfı yazıp `dynamic` yerine tip güvenliği sağlamak
- Hata mesajlarını kullanıcıya daha dostça göstermek
- Pull-to-refresh eklemek

---

## Kod

```dart
// import 'package:flutter/material.dart';
// import 'package:http/http.dart' as http;
// import 'dart:convert';
//
// void main(){
// runApp(const ApiAppList());
// }
//
// class ApiAppList extends StatefulWidget {
// const ApiAppList({super.key});
//
//  @override
// State<ApiAppList> createState()=>_ApiAppListState();
// }
//
// class _ApiAppListState extends State<ApiAppList>{
// // 1. Veri Listesini tutacak
//
//
//  late Future<list<dynamic>> _futureTodos;
//  // 2. API'den listeyi çekecek fonksiyon
// Future<List<dynamic>> fetchTodos() async (
// final response = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/todos'));
// }
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu dosyadaki amaç büyük ihtimalle nedir?

- **A)** Portfolyo UI yapmak
- **B)** Bir API'den liste çekip ekranda göstermek
- **C)** Rastgele renk seçmek
- **D)** Sayı tahmin oyunu

### Soru 2

JSONPlaceholder örneğinde TODO'ları çekmek için kullanılan URL hangisidir?

- **A)** https://jsonplaceholder.typicode.com/todos
- **B)** https://openweathermap.org/api
- **C)** https://google.com
- **D)** https://example.com/users

### Soru 3

API isteği atmak için genelde hangi paket kullanılır?

- **A)** http
- **B)** math
- **C)** io
- **D)** convert

### Soru 4

`Future<List<dynamic>>` ne anlama gelir?

- **A)** Hemen gelen bir List
- **B)** İleride (asenkron) gelecek bir List sonucu
- **C)** String döndüren fonksiyon
- **D)** Widget

### Soru 5

StatefulWidget içinde API çağrısını genelde nerede başlatırız?

- **A)** build içinde her seferinde
- **B)** initState içinde bir kez
- **C)** constructor içinde UI çizerek
- **D)** main dışında

### Soru 6

API'den gelen JSON metnini listeye çevirmek için hangi fonksiyon kullanılır?

- **A)** json.decode
- **B)** int.parse
- **C)** toRadixString
- **D)** compareTo

### Soru 7

UI'da Future sonucunu göstermek için Flutter'da sık kullanılan widget hangisidir?

- **A)** FutureBuilder
- **B)** ListTile
- **C)** RadioListTile
- **D)** CircleAvatar

### Soru 8

`response.statusCode == 200` kontrolünün amacı nedir?

- **A)** Telefon numarasını kontrol etmek
- **B)** HTTP isteği başarılı mı kontrol etmek
- **C)** Liste uzunluğunu ölçmek
- **D)** Renk seçmek

### Soru 9

Dosyada `late Future<...> _futureTodos;` yazılmasının nedeni ne olabilir?

- **A)** Değişkeni sonradan initState'te atamak için
- **B)** Değişkeni hiç kullanmamak için
- **C)** Hızlı çalışsın diye
- **D)** Zorunlu olduğu için

### Soru 10

Bu dosyada görünen en büyük sorun/eksik hangisidir?

- **A)** Kod tamamen doğru
- **B)** Birçok satır yorumlu ve fetchTodos fonksiyonu eksik/parantezleri hatalı
- **C)** Tek problem print sayısı
- **D)** Sadece renkler eksik

## Cevap Anahtarı

1. B
2. A
3. A
4. B
5. B
6. A
7. A
8. B
9. A
10. B

# Flutter: Sayaç (Counter) Uygulaması - StatefulWidget ve setState

**Kaynak dosya:** `sayac.dart`

## Bu dosyada ne yaptık?

Bu dosya Flutter’ın klasik “Counter (Sayaç)” örneğidir.

Ama basit görünmesine rağmen Flutter’ın en kritik kavramlarını öğretir:

- **StatelessWidget / StatefulWidget farkı**
- **State (durum) nedir?**
- **setState ile ekranı yeniden çizdirmek**
- **Scaffold + AppBar + FloatingActionButton yapısı**
- Hot reload / hot restart farkına dair yorumlar

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create sayac_app
   cd sayac_app
   ```

2. `lib/main.dart` içeriğini bu dosyayla değiştir.

3. Çalıştır:
   ```bash
   flutter run
   ```

---

## Kodun Yapısı

### 1) `MyApp` (StatelessWidget)
`MyApp` uygulamanın “üst kabuğu”dur.
- Tema (`ThemeData`)
- Ana sayfa (`home: MyHomePage(...)`)

Bu widget stateless çünkü kendi içinde değişen bir veri tutmuyor.

---

### 2) `MyHomePage` (StatefulWidget)
Sayaç ekranı stateful çünkü sayaç değeri değişiyor:

```dart
int _counter = 0;
```

---

### 3) `_incrementCounter` ve `setState`
Butona basınca `_incrementCounter` çalışır:

```dart
void _incrementCounter() {
  setState(() {
    _counter++;
  });
}
```

- `setState` içinde `_counter` değişiyor.
- Flutter bu sayede `build` metodunu tekrar çalıştırıp ekrana yeni değeri yazar.

---

### 4) UI (Scaffold)
`Scaffold` bir sayfanın temel iskeletidir:

- `appBar`: üst bar
- `body`: sayfanın ana içeriği
- `floatingActionButton`: sağ alttaki buton

Sayaç değeri şu Text widget’ında gösterilir:

```dart
Text('$_counter')
```

---

## Yeni Başlayanlar İçin İpuçları

- `setState` çağırmadan değişken değiştirirsen ekranda görünmez.
- `build` metodu “UI çizimi”dir. İçinde ağır işlemler yapılmaz.
- Uygulamayı geliştir:
  - “Azalt” butonu ekle
  - “Sıfırla” butonu ekle
  - Değer belli sayıya ulaşınca uyarı ver

---

## Kod

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        // This is the theme of your application.
        //
        // TRY THIS: Try running your application with "flutter run". You'll see
        // the application has a purple toolbar. Then, without quitting the app,
        // try changing the seedColor in the colorScheme below to Colors.green
        // and then invoke "hot reload" (save your changes or press the "hot
        // reload" button in a Flutter-supported IDE, or press "r" if you used
        // the command line to start the app).
        //
        // Notice that the counter didn't reset back to zero; the application
        // state is not lost during the reload. To reset the state, use hot
        // restart instead.
        //
        // This works for code too, not just values: Most code changes can be
        // tested with just a hot reload.
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
      ),
      home: const MyHomePage(title: 'Flutter Demo Home Page'),
    );
  }
}

class MyHomePage extends StatefulWidget {
  const MyHomePage({super.key, required this.title});

  // This widget is the home page of your application. It is stateful, meaning
  // that it has a State object (defined below) that contains fields that affect
  // how it looks.

  // This class is the configuration for the state. It holds the values (in this
  // case the title) provided by the parent (in this case the App widget) and
  // used by the build method of the State. Fields in a Widget subclass are
  // always marked "final".

  final String title;

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      // This call to setState tells the Flutter framework that something has
      // changed in this State, which causes it to rerun the build method below
      // so that the display can reflect the updated values. If we changed
      // _counter without calling setState(), then the build method would not be
      // called again, and so nothing would appear to happen.
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    // This method is rerun every time setState is called, for instance as done
    // by the _incrementCounter method above.
    //
    // The Flutter framework has been optimized to make rerunning build methods
    // fast, so that you can just rebuild anything that needs updating rather
    // than having to individually change instances of widgets.
    return Scaffold(
      appBar: AppBar(
        // TRY THIS: Try changing the color here to a specific color (to
        // Colors.amber, perhaps?) and trigger a hot reload to see the AppBar
        // change color while the other colors stay the same.
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
        // Here we take the value from the MyHomePage object that was created by
        // the App.build method, and use it to set our appbar title.
        title: Text(widget.title),
      ),
      body: Center(
        // Center is a layout widget. It takes a single child and positions it
        // in the middle of the parent.
        child: Column(
          // Column is also a layout widget. It takes a list of children and
          // arranges them vertically. By default, it sizes itself to fit its
          // children horizontally, and tries to be as tall as its parent.
          //
          // Column has various properties to control how it sizes itself and
          // how it positions its children. Here we use mainAxisAlignment to
          // center the children vertically; the main axis here is the vertical
          // axis because Columns are vertical (the cross axis would be
          // horizontal).
          //
          // TRY THIS: Invoke "debug painting" (choose the "Toggle Debug Paint"
          // action in the IDE, or press "p" in the console), to see the
          // wireframe for each widget.
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text('You have pushed the button this many times:'),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.headlineMedium,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ), // This trailing comma makes auto-formatting nicer for build methods.
    );
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu uygulamada sayaç değeri hangi değişkende tutuluyor?

- **A)** title
- **B)** _counter
- **C)** context
- **D)** ColorScheme

### Soru 2

Sayaç değerini artıran fonksiyon hangisidir?

- **A)** build
- **B)** runApp
- **C)** _incrementCounter
- **D)** main

### Soru 3

Sayaç değeri değiştiğinde ekranda güncellenmesi için hangi fonksiyon kullanılır?

- **A)** setState
- **B)** print
- **C)** tryParse
- **D)** union

### Soru 4

FloatingActionButton'a tıklayınca ne olur?

- **A)** Uygulama kapanır
- **B)** _incrementCounter çalışır ve sayaç artar
- **C)** Rastgele renk seçer
- **D)** Liste silinir

### Soru 5

`MyHomePage` neden `StatefulWidget`?

- **A)** Çünkü sabit bir sayfa
- **B)** Çünkü sayaç değeri değişiyor
- **C)** Çünkü sadece AppBar var
- **D)** Çünkü import gerekiyor

### Soru 6

`build(BuildContext context)` metodu ne zaman tekrar çalışır?

- **A)** Sadece uygulama ilk açılınca
- **B)** setState çağrıldığında (ve bazı durumlarda)
- **C)** Hiç çalışmaz
- **D)** Sadece internet gelince

### Soru 7

`ThemeData` genelde ne için kullanılır?

- **A)** HTTP isteği atmak
- **B)** Uygulamanın tema/renk/typography ayarlarını yönetmek
- **C)** Veritabanı yönetmek
- **D)** Dosya okumak

### Soru 8

`Scaffold` hangi yapıları tek bir sayfada toplamak için kullanılır?

- **A)** Sadece TextField
- **B)** AppBar, body, FloatingActionButton gibi temel sayfa yapıları
- **C)** Sadece ListView
- **D)** Sadece Image

### Soru 9

Bu dosya Flutter'ın hangi tipik örneğine benzer?

- **A)** Hava durumu
- **B)** ToDo list
- **C)** Varsayılan Flutter counter template
- **D)** API listesi

### Soru 10

Hot reload ile hot restart arasındaki temel fark (bu dosyanın yorumlarına göre) hangisidir?

- **A)** İkisi aynı
- **B)** Hot reload state'i korur, hot restart state'i sıfırlar
- **C)** Hot reload internet ister
- **D)** Hot restart sadece iOS'ta çalışır

## Cevap Anahtarı

1. B
2. C
3. A
4. B
5. B
6. B
7. B
8. B
9. C
10. B

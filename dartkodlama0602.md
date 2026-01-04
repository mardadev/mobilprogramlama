# Dart OOP: Abstract Class ve Abstract Method (Ev/Villa Örneği)

**Kaynak dosya:** `dartkodlama0602.dart`

## Bu dosyada ne yaptık?

Bu dosyada iki şeyi bir arada öğreniyoruz:

1. **Soyut sınıf (abstract class)** ve **soyut metotlar (abstract methods)**
2. Konsoldan kullanıcı girdisi alıp bir nesne üretme

Senaryomuz:
- “Ev” diye genel bir şablon var.
- “Villa” ise evin özel bir türü.
- Villa için kullanıcıdan bilgi alıp (oda sayısı, m², müstakil mi, kat, balkon, konum) ekrana yazdırıyoruz.

---

## 1) Abstract Class Nedir?

`abstract class`, doğrudan nesne üretmek için değil; **alt sınıflara bir standart zorlamak** için kullanılır.

Örnek:
```dart
abstract class Ev {
  void odaSayisiniGoster();
  void metreKareGoster();
  void mustakilMi();
  void evinKonumuGoster();
}
```

Burada şunu söylüyoruz:
> “Ev’den türeyen her sınıf bu metotları yazmak zorunda.”

---

## 2) `final` Alanlar

Ev sınıfındaki bazı alanlar `final`:
```dart
final int odaSayisi;
final double metreKare;
```

Bu demektir ki:
- Constructor ile bir değer verildikten sonra değişmez.

---

## 3) Villa sınıfı Ev’den türetiliyor

```dart
class Villa extends Ev { ... }
```

Villa:
- Ev’in “zorunlu” metotlarını override ediyor.
- Ek alanlar ekliyor:
  - `katNo`
  - `balkonVarMi`

---

## 4) Kullanıcıdan Veri Almak ve Tip Dönüşümü

Konsoldan gelen her şey `String` olduğu için:
- `int.parse(...)` ile oda sayısı ve kat numarası
- `double.parse(...)` ile metre kare

`true/false` girişini bool’a çevirmek için:
```dart
bool mustakilMiDeger = mustakilInput.toLowerCase() == 'true';
```

---

## Adım Adım Program Akışı

1. Kullanıcıdan oda sayısı alınır.
2. Kullanıcıdan metrekare alınır.
3. “Müstakil mi?” sorusu alınır ve bool’a çevrilir.
4. Kat numarası ve balkon bilgisi alınır.
5. Konum alınır.
6. Bu bilgilerle `Villa` nesnesi oluşturulur.
7. Nesnenin metotları çağrılarak bilgiler yazdırılır.

---

## İpuçları ve Geliştirme Önerileri

- Kullanıcı yanlışlıkla harf girerse parse hatası oluşabilir.
  - Bunun için `tryParse` + kontrol yapmak daha güvenlidir.
- `true/false` yerine “E/H” gibi kullanıcı dostu girişler de desteklenebilir.

---

## Kod

```dart
// Soyut sınıflar (Abstract Classes) ve Soyut Metotlar (Abstract Methods) kullanarak
// Ev ve Villa sınıflarını oluşturma
import 'dart:io';

abstract class Ev {
  final int odaSayisi;
  final double metreKare;
  bool _mustakilMi;
  String evinKonumu;

  bool get mustakil => _mustakilMi;
  String get konum => evinKonumu;

  Ev(this.odaSayisi, this.metreKare, this._mustakilMi, this.evinKonumu);

  void odaSayisiniGoster();
  void metreKareGoster();
  void mustakilMi();
  void evinKonumuGoster();
}

class Villa extends Ev {
  int katNo;
  bool balkonVarMi;

  Villa(
    super.odaSayisi,
    super.metreKare,
    super._mustakilMi,
    super.evinKonumu,
    this.katNo,
    this.balkonVarMi,
  );

  @override
  void odaSayisiniGoster() {
    print("=> Oda Sayısı: $odaSayisi");
  }

  @override
  void metreKareGoster() {
    print("=> Metrekare: $metreKare m²");
  }

  @override
  void mustakilMi() {
    String durum = mustakil ? "Evet" : "Hayır";
    print("=> Müstakil mi? $durum");
  }

  @override
  void evinKonumuGoster() {
    print("=> Konum: $konum");
  }

  void evEkstralari() {
    String balkonDurumu = balkonVarMi ? "Var" : "Yok";
    print("=> Kat Sayısı: $katNo, Balkon Var mı?: $balkonDurumu");
  }
}

void main() {
  stdout.write("?> Villanın oda sayısını girin: ");
  int odaSayisi = int.parse(stdin.readLineSync()!);

  stdout.write("?> Villanın metrekare büyüklüğünü girin: ");
  double metreKare = double.parse(stdin.readLineSync()!);

  stdout.write("?> Villa müstakil mi? (true/false): ");
  String mustakilInput = stdin.readLineSync()!;
  bool mustakilMiDeger = mustakilInput.toLowerCase() == 'true';

  stdout.write("?> Villanın kat numarasını girin: ");
  int katNo = int.parse(stdin.readLineSync()!);

  stdout.write("?> Villada balkon var mı? (true/false): ");
  String balkonInput = stdin.readLineSync()!;
  bool balkonVarMi = balkonInput.toLowerCase() == 'true';

  stdout.write("?> Villanın konumunu girin: ");
  String konum = stdin.readLineSync()!;

  Villa villa1 = Villa(
    odaSayisi,
    metreKare,
    mustakilMiDeger,
    konum,
    katNo,
    balkonVarMi,
  );

  print("-------- Villa Bilgileri --------");
  villa1.evinKonumuGoster();
  villa1.mustakilMi();
  villa1.odaSayisiniGoster();
  villa1.metreKareGoster();
  villa1.evEkstralari();
  print("---------------------------------");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

`abstract class Ev` ne anlama gelir?

- **A)** Ev sınıfı nesne üretilemez, sadece kalıtım için şablondur
- **B)** Ev sınıfı sadece listede tutulur
- **C)** Ev sınıfı otomatik çalışır
- **D)** Ev sınıfı Map'tir

### Soru 2

Abstract sınıfların en önemli amacı nedir?

- **A)** Rastgele sayı üretmek
- **B)** Alt sınıflara zorunlu metotlar tanımlatmak ve ortak yapı sağlamak
- **C)** Her şeyi private yapmak
- **D)** Sadece UI çizmek

### Soru 3

`void odaSayisiniGoster();` gibi gövdesiz metotlara ne denir?

- **A)** Constructor
- **B)** Getter
- **C)** Abstract method (soyut metot)
- **D)** Lambda

### Soru 4

Villa sınıfı hangi sınıftan türetilmiştir?

- **A)** Araba
- **B)** Hayvan
- **C)** Ev
- **D)** MyApp

### Soru 5

`@override` kullanmak neden önemlidir?

- **A)** Daha hızlı çalıştırır
- **B)** Üst sınıftaki metodu ezdiğimizi (override) açıkça belirtir
- **C)** Import yapar
- **D)** Null'ları siler

### Soru 6

`final int odaSayisi;` ifadesindeki `final` ne demektir?

- **A)** Değer atandıktan sonra değiştirilemez
- **B)** Her zaman null olur
- **C)** Liste tipidir
- **D)** Metot çağırır

### Soru 7

Kullanıcıdan 'true/false' alıp bool'a çevirmek için hangi yöntem kullanılmış?

- **A)** `bool.parse(...)`
- **B)** `toLowerCase() == 'true'`
- **C)** `int.parse(...)`
- **D)** `json.decode(...)`

### Soru 8

Villa sınıfı Ev’den farklı olarak hangi ekstra özelliklere sahiptir?

- **A)** katNo ve balkonVarMi
- **B)** marka ve model
- **C)** turbo
- **D)** author ve date

### Soru 9

Bu programda kullanıcıdan veri almak için hangi kütüphane kullanılır?

- **A)** dart:io
- **B)** dart:math
- **C)** dart:convert
- **D)** http

### Soru 10

Abstract sınıfın metotlarını alt sınıf implement etmezse ne olur?

- **A)** Hiçbir şey olmaz
- **B)** Derleme hatası olur (zorunlu override edilmedi)
- **C)** Program sadece daha yavaş çalışır
- **D)** O metotlar otomatik oluşur

## Cevap Anahtarı

1. A
2. B
3. C
4. C
5. B
6. A
7. B
8. A
9. A
10. B

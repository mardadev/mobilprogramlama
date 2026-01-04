# Dart: Listeler ve Döngüler (for) ile Ortalama Hesaplama

**Kaynak dosya:** `dartkodlama0402.dart`

## Bu dosyada ne yaptık?

Bu dosya iki ana konuyu öğretiyor:

1. **List (Liste) kullanımı**
2. **For döngüsü ile liste üzerinde gezinme ve ortalama hesaplama**

---

## 1) List (Liste) Nedir?

`List`, sırayla eleman tutan bir koleksiyondur.

- Elemanlar **indeks** ile erişilebilir (0, 1, 2, ...).
- Tekrar eden elemanları tutabilir.
- `length`, `last`, `contains` gibi çok kullanılan özellikleri vardır.

### Bu dosyada List ile yaptıklarımız

```dart
List<String> meyve = ["Elma", "Armut", "Çilek"];
```

Listeye eleman ekledik:
- `add("üzüm")` → tek eleman ekler
- `addAll([...])` → birden fazla eleman ekler

Listeyi kontrol ettik:
- `meyve.length` → kaç eleman var?
- `meyve.last` → son eleman ne?
- `meyve.contains("Elma")` → “Elma var mı?”

> `contains` sonucu `true/false` döndürür. Biz de ternary ile bunu “Evet/Hayır” yaptık.

---

## 2) For Döngüsü ile Ortalama Hesaplama

Sayı listesini dolaşıp toplam alıyoruz:

```dart
int toplam = 0;
for (int i = 0; i < sayi.length; i++) {
  toplam += sayi[i];
}
```

Sonra ortalama:

```dart
double ortalama = toplam / sayi.length;
```

---

## Önemli Notlar

- `for` döngüsünde `i < sayi.length` yazmak önemlidir.
  - `<=` yazarsan son indeks taşar ve hata olabilir.
- Ortalama için `double` kullanmak mantıklıdır çünkü sonuç ondalıklı çıkabilir.
- Daha modern bir yol olarak `for (var x in sayi) { ... }` da kullanılabilir.

---

## Örnek Çıktı Mantığı

- Meyve listesi ve bilgileri yazdırılır.
- Sayılar toplanır ve ortalama yazdırılır.

---

## Kod

```dart
// Listeler ve döngüler
void main() {
  List<String> meyve = ["Elma", "Armut", "Çilek"];
  List<int> sayi = [1, 2, 3, 4, 5, 6, 7];

  meyve.add("üzüm");
  meyve.addAll(["Muz", "Avocado"]);

  print("Meyve listesi: $meyve");
  print("--------------------");
  print("Meyve listesi eleman sayısı: ${meyve.length}");
  print("--------------------");
  print("Meyve listesi son elemanı: ${meyve.last}");
  print("--------------------");
  print(
    "Meyve listesi 'Elma' içeriyor mu?: ${meyve.contains("Elma") ? "Evet" : "Hayır"}",
  );

  int toplam = 0;
  for (int i = 0; i < sayi.length; i++) {
    toplam += sayi[i];
  }
  double ortalama = toplam / sayi.length;

  print("--------------------");
  print("Sayıların ortalaması: $ortalama");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu dosyada meyveler hangi veri yapısında tutuluyor?

- **A)** Set<String>
- **B)** Map<String, String>
- **C)** List<String>
- **D)** int

### Soru 2

`meyve.addAll(["Muz", "Avocado"])` ne yapar?

- **A)** Listeyi temizler
- **B)** Listeye birden fazla eleman ekler
- **C)** Listeyi sıralar
- **D)** Listeyi Map'e çevirir

### Soru 3

`meyve.length` neyi verir?

- **A)** Liste içindeki son elemanı
- **B)** Liste eleman sayısını
- **C)** Listenin tipini
- **D)** Listenin kapasitesini

### Soru 4

`meyve.last` neyi verir?

- **A)** İlk elemanı
- **B)** Son elemanı
- **C)** Orta elemanı
- **D)** Hiçbir şey

### Soru 5

`meyve.contains("Elma")` ifadesi hangi türde değer döndürür?

- **A)** int
- **B)** double
- **C)** bool
- **D)** String

### Soru 6

Kodda `contains` sonucuna göre "Evet"/"Hayır" yazdırmak için hangi yapı kullanılmış?

- **A)** switch
- **B)** ternary (?:)
- **C)** try-catch
- **D)** enum

### Soru 7

Sayıların toplamı hangi değişkende tutuluyor?

- **A)** ortalama
- **B)** toplam
- **C)** meyve
- **D)** sayi

### Soru 8

For döngüsü kaç kez çalışır? (sayi listesinin uzunluğuna göre)

- **A)** Sabit 10 kez
- **B)** Sadece 1 kez
- **C)** `sayi.length` kadar
- **D)** Sonsuz

### Soru 9

Ortalama nasıl hesaplanıyor?

- **A)** toplam * sayi.length
- **B)** toplam / sayi.length
- **C)** sayi.length / toplam
- **D)** toplam + sayi.length

### Soru 10

Bu kodda meyve listesine en son eklenen eleman hangisidir?

- **A)** Elma
- **B)** Üzüm
- **C)** Muz
- **D)** Avocado

## Cevap Anahtarı

1. C
2. B
3. B
4. B
5. C
6. B
7. B
8. C
9. B
10. D

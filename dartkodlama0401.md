# Dart: Set + Map + Fonksiyon Temelleri

**Kaynak dosya:** `dartkodlama0401.dart`

## Bu dosyada ne yaptık?

Bu dosya tek bir `main()` içinde üç önemli konuyu gösteriyor:

1. **Set (Küme)** kullanımı
2. **Map (Sözlük)** kullanımı
3. **Fonksiyon** tanımlama ve çağırma

---

## 1) Set (Küme) Nedir?

`Set`, elemanları benzersiz (unique) olan bir koleksiyondur.

- Aynı elemanı iki kez eklemeye çalışırsan, **ikinci kez eklenmez**.
- Sıralı olmak zorunda değildir (bazı set türleri sıralı davranabilir ama genel mantık “benzersiz eleman”dır).

### Bu dosyada Set ile yaptıklarımız

- Şehirleri tutan bir Set oluşturduk:
  ```dart
  Set<String> sehirler = {"Ankara", "İstanbul", "İzmir"};
  ```

- Tek sayıları tutan bir Set oluşturduk:
  ```dart
  Set<int> tekSayilar = {1, 3, 5, 7, 9};
  ```

- Eleman ekledik:
  ```dart
  sehirler.add("Bursa");
  sehirler.add("İstanbul"); // tekrar olduğu için eklenmez
  ```

- `union` ile iki seti birleştirdik:
  ```dart
  Set<int> tumSayilar = tekSayilar.union(ciftSayilar);
  ```
  Burada sonuç **tek + çift** sayıları bir araya getirir.

---

## 2) Map (Sözlük) Nedir?

`Map`, **anahtar → değer** ilişkisi kurar.

Örnek: `"Ali" → 25`

Bu dosyada bir yaş sözlüğü oluşturduk:

```dart
Map<String, int> yaslar = {'Ali': 25, 'Ayşe': 30, 'Mehmet': 35};
```

Sonra yeni bir kişiyi ekledik:

```dart
yaslar['Fatma'] = 28;
```

### Map’te faydalı özellikler
- `yaslar.keys` → tüm isimler
- `yaslar.values` → tüm yaşlar
- `yaslar.forEach(...)` → tüm çiftleri gezmek

---

## 3) Fonksiyon Kullanımı

Fonksiyon, tekrar tekrar kullanmak istediğin işlemleri “paketler”.

Bu dosyada toplama yapan bir fonksiyon yazdık:

```dart
int toplamaIslemi(int a, int b) {
  int sonuc = a + b;
  return sonuc;
}
```

Sonra çağırıp sonucu yazdırdık:

```dart
int k = toplamaIslemi(5, 15);
print(k);
```

---

## Yeni Başlayanlar İçin İpuçları

- Set ve List karıştırılabilir:
  - **List**: tekrar olabilir, indeksle erişilir
  - **Set**: tekrar olmaz, indeks mantığı yoktur
- Map kullanırken anahtarların benzersiz olması gerekir.
- Fonksiyonlar kodu daha okunur ve düzenli yapar.

---

## Kod

```dart
void main() {
  // Set (Küme) Kullanımı
  Set<String> sehirler = {"Ankara", "İstanbul", "İzmir"};
  Set<int> tekSayilar = {1, 3, 5, 7, 9};

  sehirler.add("Bursa");
  sehirler.add(
    "İstanbul",
  ); // Eklenmez, çünkü Set yapısı tekrar eden elemanları kabul etmez.

  print("Şehirler: $sehirler");
  print("--------------------");

  Set<int> ciftSayilar = {2, 4, 6, 8, 10};
  Set<int> tumSayilar = tekSayilar.union(
    ciftSayilar,
  ); // union metodu ile iki küme birleştirildi.

  print("Tüm sayılar: $tumSayilar");
  print("Çift sayılar: $ciftSayilar");
  print("Tek sayılar: $tekSayilar");
  print("--------------------");

  // Map (Sözlük) Kullanımı
  Map<String, int> yaslar = {'Ali': 25, 'Ayşe': 30, 'Mehmet': 35};

  yaslar['Fatma'] = 28;

  print("Yaşlar: $yaslar");
  print("--------------------");
  print("Ali'nin yaşı: ${yaslar['Ali']}");
  print("--------------------");
  print("İsimler: ${yaslar.keys}");
  print("Yaşlar: ${yaslar.values}");
  print("--------------------");

  yaslar.forEach((isim, value) => print("$isim: $value yaşında."));

  // Fonksiyon Kullanımı
  int toplamaIslemi(int a, int b) {
    int sonuc = a + b;
    return sonuc;
  }

  int k = toplamaIslemi(5, 15);
  print(k);
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

`Set` veri yapısının en belirgin özelliği nedir?

- **A)** Sıralıdır ve indeksle erişilir
- **B)** Tekrar eden elemanları kabul etmez
- **C)** Sadece sayıları tutar
- **D)** Anahtar-değer mantığıyla çalışır

### Soru 2

Kodda `sehirler.add("İstanbul")` tekrar eklenmeye çalışılırsa ne olur?

- **A)** Set'e iki kez eklenir
- **B)** Hata verir
- **C)** Eklenmez, çünkü zaten vardır
- **D)** Set temizlenir

### Soru 3

`union` metodu ne yapar?

- **A)** İki setin ortak elemanlarını alır
- **B)** İki seti birleştirip tüm elemanları döndürür
- **C)** Set'i listeye çevirir
- **D)** Eleman siler

### Soru 4

Bu dosyada `Map<String, int> yaslar` neyi temsil ediyor?

- **A)** Şehir listesi
- **B)** İsim → yaş eşlemesi
- **C)** Rastgele sayılar
- **D)** Bir fonksiyon

### Soru 5

`yaslar['Fatma'] = 28;` satırı ne yapar?

- **A)** Fatma anahtarını siler
- **B)** Fatma anahtarına 28 değerini ekler/günceller
- **C)** Tüm map'i sıfırlar
- **D)** Sadece ekrana yazar

### Soru 6

`yaslar.keys` ifadesi ne döndürür?

- **A)** Sadece yaşları
- **B)** Sadece isimleri
- **C)** Map'in uzunluğunu
- **D)** Sadece son elemanı

### Soru 7

`yaslar.values` ifadesi ne döndürür?

- **A)** Anahtarları
- **B)** Değerleri (yaşlar)
- **C)** Map'in tipini
- **D)** Null

### Soru 8

`yaslar.forEach((isim, value) => ...)` ne işe yarar?

- **A)** Map'i ters çevirir
- **B)** Map içindeki her anahtar-değer çiftini dolaşır
- **C)** Sadece ilk elemanı yazdırır
- **D)** Map'i siler

### Soru 9

`toplamaIslemi(int a, int b)` fonksiyonunun dönüş tipi nedir?

- **A)** void
- **B)** String
- **C)** int
- **D)** double

### Soru 10

Bu dosyadaki `toplamaIslemi(5, 15)` çağrısının sonucu kaçtır?

- **A)** 10
- **B)** 15
- **C)** 20
- **D)** 25

## Cevap Anahtarı

1. B
2. C
3. B
4. B
5. B
6. B
7. B
8. B
9. C
10. C

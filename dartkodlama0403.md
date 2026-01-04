# Dart Konsol: 2/8/16 Tabanına Dönüştürme (toRadixString)

**Kaynak dosya:** `dartkodlama0403.dart`

## Bu dosyada ne yaptık?

Bu program, kullanıcının girdiği bir tam sayıyı:

- **2 tabanında (binary)**
- **8 tabanında (octal)**
- **16 tabanında (hexadecimal)**

yazdırabiliyor.

Bunu Dart’ın hazır metodu olan `toRadixString` ile yapıyoruz.

---

## Öğreneceğin Konular

### 1) Sayı sistemleri (radix / taban) kavramı
- Günlük hayatta 10 tabanı kullanırız.
- Bilgisayarlar çoğunlukla 2 tabanı (0-1) kullanır.
- 16 tabanı (0-9, A-F) yazılımda çok yaygındır (renk kodları, bellek adresleri vs.).

### 2) `toRadixString`
Dart’ta bir sayıyı farklı tabanda string’e çevirmek için:

```dart
String sonuc = sayi.toRadixString(tabanInt);
```

### 3) Kullanıcı girdisini doğrulama (validation)
Kullanıcı yanlış taban girerse programın düzgün çalışması için:

- Geçerli tabanlar listesi tanımlanır: `[2, 8, 16]`
- Kullanıcı doğru tabanı girene kadar `while` ile tekrar sorulur.

### 4) Güvenli parse (`tryParse`)
`int.parse` hata fırlatabilir. Burada daha güvenli olan:

- `int.tryParse(...)` kullanılır.
- Eğer çevrilemezse `null` döner.

---

## Adım Adım Kod Akışı

1. Geçerli tabanlar listesi yazdırılır.
2. Kullanıcıdan sayı alınır (String olarak).
3. Kullanıcıdan taban alınır (String olarak).
4. `while` döngüsü ile taban doğrulanır:
   - `null` gelmiş mi?
   - sayı mı?
   - 2/8/16 listesinde var mı?
5. Sayı ve taban `tryParse` ile int’e çevrilir.
6. `toRadixString` ile dönüşüm yapılır.
7. Sonuç yazdırılır.

---

## Küçük İyileştirme Önerileri

- Kullanıcının girdiği sayı, seçilen tabana göre “geçerli mi?” kontrol edilebilir.
  - Örn: “FF” gibi bir değer girseydi, bunu 16 tabanında parse etmek gerekirdi.
  - Bu program ise sayıyı **10 tabanında** integer olarak alıyor.

---

## Kod

```dart
// 2, 8, 16 tabanlarında sayı sistemleri arasında dönüşüm yapan program (radixString kullanımı)
import 'dart:io';

void main() {
  List<int> sayiSistemi = [2, 8, 16];
  print("Geçerli taban sayıları: $sayiSistemi");

  stdout.write("Bir sayı girin: ");
  String? girdi = stdin.readLineSync();

  stdout.write("Bir taban girin: ");
  String? taban = stdin.readLineSync();

  while (taban == null || !sayiSistemi.contains(int.tryParse(taban))) {
    stdout.write("Geçersiz taban girdiniz. Lütfen tekrar bir taban girin: ");
    taban = stdin.readLineSync();
  }

  if (girdi != null) {
    int? sayi = int.tryParse(girdi);
    int? tabanInt = int.tryParse(taban);
    if (sayi != null && tabanInt != null) {
      String sonuc = sayi.toRadixString(tabanInt);
      print("$sayi sayısının $tabanInt tabanındaki karşılığı: $sonuc");
    } else {
      print("Geçersiz sayı girdiniz.");
    }
  } else {
    print("Hiçbir şey girmediniz.");
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu programın yaptığı temel işlem nedir?

- **A)** İki sayı toplamak
- **B)** Sayıyı 2/8/16 tabanında yazmak
- **C)** Rastgele sayı üretmek
- **D)** Dosya kaydetmek

### Soru 2

Geçerli tabanlar hangi listede tutuluyor?

- **A)** meyve
- **B)** sayiSistemi
- **C)** yaslar
- **D)** koyuRenkler

### Soru 3

Taban doğrulaması için hangi kontrol kullanılıyor?

- **A)** `sayiSistemi.contains(int.tryParse(taban))`
- **B)** `taban == 10`
- **C)** `taban.startsWith('2')`
- **D)** `taban.length > 5`

### Soru 4

`int.tryParse(girdi)` başarısız olursa ne döner?

- **A)** 0
- **B)** -1
- **C)** null
- **D)** Hemen program kapanır

### Soru 5

`toRadixString(tabanInt)` ne döndürür?

- **A)** int
- **B)** String
- **C)** double
- **D)** bool

### Soru 6

`while (taban == null || !sayiSistemi.contains(...))` döngüsü ne işe yarar?

- **A)** Sayıyı artırır
- **B)** Kullanıcı geçerli taban girene kadar tekrar sorar
- **C)** Programı hızlandırır
- **D)** Sonsuz döngü oluşturur

### Soru 7

Kullanıcı taban olarak 3 girerse program ne yapar?

- **A)** 3 tabanında çevirir
- **B)** Hata verip kapanır
- **C)** Geçersiz taban deyip yeniden ister
- **D)** 10 tabanına çevirir

### Soru 8

`int? sayi` değişkenindeki `?` işareti ne anlama gelir?

- **A)** Bu değişken null olabilir
- **B)** Bu değişken sadece pozitif olur
- **C)** Bu değişken String olur
- **D)** Bu değişken liste olur

### Soru 9

`girdi != null` kontrolü neden yapılmıştır?

- **A)** Renk seçmek için
- **B)** Kullanıcı hiçbir şey girmediyse hata vermemek için
- **C)** Sayıyı büyütmek için
- **D)** Tabanı 2 yapmak için

### Soru 10

Bu kodda sayıyı hexadecimal (16 tabanı) yapmak için taban olarak hangisi seçilmelidir?

- **A)** 2
- **B)** 8
- **C)** 16
- **D)** 32

## Cevap Anahtarı

1. B
2. B
3. A
4. C
5. B
6. B
7. C
8. A
9. B
10. C

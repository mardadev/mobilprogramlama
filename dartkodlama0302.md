# Dart Konsol: Switch-Case + Ternary ile Gün Bulma

**Kaynak dosya:** `dartkodlama0302.dart`

## Bu dosyada ne yaptık?

Bu örnekte kullanıcıdan **1 ile 7 arasında bir gün numarası** alıyoruz ve:

- Bu numaraya göre **gün adını** (Pazartesi, Salı, ...)
- Aynı zamanda günün **hafta içi mi hafta sonu mu** olduğunu

ekrana yazdırıyoruz.

---

## Öğreneceğin Konular

### 1) Kullanıcıdan sayı alma
- `stdin.readLineSync()` ile metin okunur.
- `int.parse(...)` ile bu metin **tam sayıya** çevrilir.

### 2) Ternary operatör (kısa if-else)
Bu yapı, “koşul doğruysa şunu, yanlışsa bunu seç” demektir:

```dart
String gunTuru = (gunSayisi == 6 || gunSayisi == 7)
    ? "Hafta Sonu"
    : "Hafta İçi";
```

Burada:
- `gunSayisi` 6 veya 7 ise → **Hafta Sonu**
- Değilse → **Hafta İçi**

### 3) `switch-case` ile gün adı seçmek
`switch` özellikle “tek bir değişkenin farklı değerlerine göre farklı sonuçlar” için idealdir.

---

## Adım Adım Kod Akışı

1. Program kullanıcıdan `gunSayisi` ister.
2. Önce `gunTuru` ternary operatörle belirlenir (Hafta İçi / Hafta Sonu).
3. `switch` ile `gunSayisi` değerine göre `gunAdi` atanır.
4. Eğer 1-7 dışında bir sayı girildiyse `default` çalışır ve program biter.
5. Son olarak gün adı ve gün türü yazdırılır.

---

## Önemli Notlar

- `switch` içinde her `case` sonunda `break;` vardır. Bu, “bir case çalıştıktan sonra switch’ten çık” demektir.
- Geçersiz input (mesela harf) girilirse `int.parse` hata verebilir. Daha güvenli olması için `int.tryParse` kullanılabilir.
- Gün numaraları genelde şu şekilde kabul edilir:
  - 1: Pazartesi
  - ...
  - 7: Pazar

---

## Örnek Çalıştırma

Giriş: `6`

Çıktı:
- Gün adı: Cumartesi
- Gün türü: Hafta Sonu

---

## Kod

```dart
import 'dart:io';

void main() {
  stdout.write("Gün sayısını giriniz: ");
  int gunSayisi = int.parse(stdin.readLineSync()!);
  String gunAdi;
  String gunTuru = (gunSayisi == 6 || gunSayisi == 7)
      ? "Hafta Sonu"
      : "Hafta İçi";

  switch (gunSayisi) {
    case 1:
      gunAdi = "Pazartesi";
      break;
    case 2:
      gunAdi = "Salı";
      break;
    case 3:
      gunAdi = "Çarşamba";
      break;
    case 4:
      gunAdi = "Perşembe";
      break;
    case 5:
      gunAdi = "Cuma";
      break;
    case 6:
      gunAdi = "Cumartesi";
      break;
    case 7:
      gunAdi = "Pazar";
      break;
    default:
      print("Geçersiz gün sayısı girdiniz");
      return;
  }
  print("Gün adı:$gunAdi");
  print("Gün türü: $gunTuru");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu program kullanıcıdan neyi girmesini istiyor?

- **A)** Ay numarası (1-12)
- **B)** Gün numarası (1-7)
- **C)** Saat (0-24)
- **D)** Sıcaklık değeri

### Soru 2

Gün türünü belirlemek için kullanılan ifade hangisidir?

- **A)** if-else
- **B)** for
- **C)** ternary (?:)
- **D)** try-catch

### Soru 3

Hafta sonu olarak kabul edilen gün numaraları hangileridir?

- **A)** 1 ve 2
- **B)** 3 ve 4
- **C)** 5 ve 6
- **D)** 6 ve 7

### Soru 4

`switch (gunSayisi)` yapısının en temel amacı nedir?

- **A)** Rastgele sayı üretmek
- **B)** Gün numarasına göre gün adını seçmek
- **C)** Liste elemanlarını yazdırmak
- **D)** Dosya okumak

### Soru 5

`default:` bloğu hangi durumda çalışır?

- **A)** gunSayisi 1-7 dışında ise
- **B)** gunSayisi 1 ise
- **C)** gunSayisi 6 ise
- **D)** gunSayisi 7 ise

### Soru 6

Program geçersiz bir gün sayısı girilince ne yapıyor?

- **A)** Programı sonsuz döngüye sokuyor
- **B)** Geçersiz mesajı basıp `return` ile bitiriyor
- **C)** 0 kabul ediyor
- **D)** 1 kabul ediyor

### Soru 7

`int.parse(stdin.readLineSync()!)` ifadesindeki `!` işaretinin anlamı (basitçe) nedir?

- **A)** Değeri negatif yapar
- **B)** Bu değer null olmayacak demektir
- **C)** Değeri ikiyle çarpar
- **D)** String'i ters çevirir

### Soru 8

Ternary operatörün genel yapısı hangisidir?

- **A)** (koşul) { } else { }
- **B)** koşul ? değer1 : değer2
- **C)** switch (x) { }
- **D)** try { } catch { }

### Soru 9

`yaslar.keys` benzeri bir ifade bu dosyada geçiyor mu?

- **A)** Evet
- **B)** Hayır
- **C)** Sadece yorum satırında
- **D)** Sadece importlarda

### Soru 10

Bu programı geliştirmek için iyi bir öneri hangisidir?

- **A)** Gün adlarını sabit bir List içinde tutup index ile erişmek
- **B)** Switch-case'i tamamen kaldırmak ve hiç gün adı yazmamak
- **C)** Gün sayısını `double` yapmak
- **D)** `dart:io` importunu silmek

## Cevap Anahtarı

1. B
2. C
3. D
4. B
5. A
6. B
7. B
8. B
9. B
10. A

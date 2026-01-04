# Dart Konsol: Random ile Sayı Tahmin Oyunu

**Kaynak dosya:** `dartkodlama0501.dart`

## Bu dosyada ne yaptık?

Bu dosyada **1 ile 100 arasında sayı tahmin oyunu** yazdık.

Bilgisayar rastgele bir sayı tutuyor, kullanıcı da **en fazla 10 tahmin hakkıyla** bu sayıyı bulmaya çalışıyor.

---

## Öğreneceğin Konular

### 1) Rastgele sayı üretme (`dart:math` ve `Random`)
Dart’ta rastgele sayı üretmek için:

```dart
import 'dart:math';
Random rnd = Random();
int tSayi = rnd.nextInt(100) + 1;
```

- `nextInt(100)` → 0 ile 99 arası üretir.
- `+1` ekleyince → 1 ile 100 arası olur.

### 2) Döngü ve sayaç mantığı
- `tahminS` → kaçıncı tahmin?
- `maxTahmin` → maksimum tahmin hakkı
- `bulundu` → doğru tahmin yapıldı mı?

Döngü koşulu:

```dart
while (tahminS < maxTahmin && !bulundu) { ... }
```

Yani:
- Hak bitmediyse
- ve sayı bulunmadıysa
devam et.

### 3) Koşullar (`if / else if / else`)
Kullanıcının tahmini:
- küçükse → “Daha büyük”
- büyükse → “Daha küçük”
- eşitse → “Tebrikler!”

---

## Adım Adım Kod Akışı

1. Program başlangıç mesajını yazar.
2. Rastgele hedef sayı belirlenir.
3. Kullanıcı her tahmininde:
   - tahmin sayısı artırılır (`tahminS++`)
   - kullanıcıdan tahmin alınır
4. Hak bittiyse ve bulunmadıysa doğru sayı söylenir.
5. Tahmin küçük/büyük/doğru durumuna göre yönlendirme yapılır.

---

## Yeni Başlayanlar İçin İpuçları

- Kullanıcı sayı yerine harf girerse `int.parse` hata verebilir. `tryParse` ile daha güvenli yapılabilir.
- Oyunu geliştirmek için:
  - “Başka oynamak ister misin?” sorusu ekleyebilirsin.
  - En kısa denemede bilme “rekor” mantığı eklenebilir.

---

## Kod

```dart
// 1-100 arası sayı tahmin oyunu (Random sayı üretme, döngü, koşul, sayaç)

import 'dart:io';
import 'dart:math';

void main() {
  print("== 1-100 arası bir sayı tahmin et! ==");
  Random rnd = Random();
  int tSayi = rnd.nextInt(100) + 1;
  int tahminS = 0;
  int maxTahmin = 10;
  bool bulundu = false;

  while (tahminS < maxTahmin && !bulundu) {
    tahminS++;
    stdout.write("Tahmin $tahminS/$maxTahmin: ");
    int tahmin = int.parse(stdin.readLineSync()!);

    if (tahminS == maxTahmin && !bulundu) {
      print("Hakkınız bitti. Doğru sayı $tSayi idi.");
      break;
    }

    if (tahmin < tSayi) {
      print("Daha büyük bir sayı söyleyin.");
    } else if (tahmin > tSayi) {
      print("Daha küçük bir sayı söyleyin.");
    } else {
      print("Tebrikler! $tahminS. denemede bildiniz.");
      bulundu = true;
    }
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu programın temel amacı nedir?

- **A)** 1-100 arasında rastgele sayı üretip kullanıcıya tahmin ettirmek
- **B)** Sayıları sıralamak
- **C)** Dosya kaydetmek
- **D)** Hava durumu göstermek

### Soru 2

Rastgele sayı üretmek için hangi kütüphane import edilmiştir?

- **A)** dart:convert
- **B)** dart:io
- **C)** dart:math
- **D)** flutter/material.dart

### Soru 3

`rnd.nextInt(100) + 1` ifadesi hangi aralıkta sayı üretir?

- **A)** 0-99
- **B)** 1-100
- **C)** 1-99
- **D)** 0-100

### Soru 4

Kullanıcının kaç hakkı olduğu hangi değişkende tutuluyor?

- **A)** tahminS
- **B)** bulundu
- **C)** maxTahmin
- **D)** tSayi

### Soru 5

`while (tahminS < maxTahmin && !bulundu)` koşulu ne anlama gelir?

- **A)** Tahmin sayısı maksimumdan küçük ve sayı bulunmamışken devam et
- **B)** Tahmin sayısı maksimumdan büyükken devam et
- **C)** Sayı bulunduğunda devam et
- **D)** Her zaman devam et

### Soru 6

Kullanıcının her tahmin denemesini sayan değişken hangisidir?

- **A)** tSayi
- **B)** tahminS
- **C)** rnd
- **D)** sonuc

### Soru 7

Tahmin doğru olduğunda hangi değişken güncelleniyor?

- **A)** maxTahmin
- **B)** bulundu
- **C)** rnd
- **D)** stdin

### Soru 8

Tahmin hedef sayıdan küçükse program ne yazar?

- **A)** Daha küçük bir sayı söyleyin.
- **B)** Daha büyük bir sayı söyleyin.
- **C)** Tebrikler
- **D)** Hata

### Soru 9

Hakkı biten kullanıcıya ne bilgi verilir?

- **A)** Sadece 'Bitti' yazar
- **B)** Doğru sayıyı da söyler
- **C)** Program kapanmaz
- **D)** Yeni oyun açar

### Soru 10

Bu programı daha güvenli yapmak için hangi geliştirme yapılabilir?

- **A)** `int.parse` yerine `int.tryParse` kullanıp geçersiz girişleri yakalamak
- **B)** `while` döngüsünü kaldırmak
- **C)** Rastgele sayı üretmeyi silmek
- **D)** `bool` yerine `double` kullanmak

## Cevap Anahtarı

1. A
2. C
3. B
4. C
5. A
6. B
7. B
8. B
9. B
10. A

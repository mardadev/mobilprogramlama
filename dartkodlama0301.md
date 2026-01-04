# Dart Konsol: Switch-Case ile Basit Hesap Makinesi

**Kaynak dosya:** `dartkodlama0301.dart`

## Bu dosyada ne yaptık?

Bu örnekte, **konsol (terminal) üzerinden çalışan basit bir hesap makinesi** yazıyoruz. Kullanıcıdan:

1. 1. sayıyı
2. 2. sayıyı
3. Yapılacak işlemi (`+`, `-`, `*`, `/`)

alıp, seçilen işleme göre sonucu hesaplayıp ekrana yazdırıyoruz.

---

## Öğreneceğin Konular

### 1) `dart:io` ile kullanıcıdan veri alma
- `stdin.readLineSync()` ile klavyeden **satır** okunur.
- `stdout.write()` ile ekrana yazı yazılır (satır sonu eklemez, imleç aynı satırda kalır).

### 2) String → Sayı dönüştürme (parse)
Kullanıcıdan gelen her şey metindir. Bu yüzden:
- `double.parse(...)` ile metni **ondalıklı sayıya** çeviriyoruz.

### 3) `switch-case` ile işlem seçimi
Kullanıcının girdiği operatöre göre farklı hesaplar yapılır:

- `case "+":` toplama
- `case "-":` çıkarma
- `case "*":` çarpma
- `case "/":` bölme
- `default:` geçersiz operatör

---

## Adım Adım Kodun Çalışma Mantığı

1. Program kullanıcıdan 1. sayıyı ister ve `double` olarak okur.
2. Program kullanıcıdan 2. sayıyı ister ve `double` olarak okur.
3. Program kullanıcıdan operatörü ister (örnek: `+`).
4. `switch (islem)` ile operatöre göre doğru işlem yapılır ve `sonuc` değişkenine yazılır.
5. Eğer operatör geçersizse, ekrana hata basılır ve `return;` ile program biter.
6. Sonuç ekrana yazdırılır.

---

## Önemli Notlar

- Şu anki kodda **toplama işlemi `sayi2 + sayi1`** şeklinde yazılmış. Toplama için fark etmez ama çıkarma ve bölmede sıra önemlidir.
- Çıkarma case’inde `sayi2 - sayi1`, bölmede ise `sayi1 / sayi2` kullanılmış. Gerçek hayatta genelde kullanıcı **“1. sayı op 2. sayı”** bekler.
  - Daha tutarlı olması için tüm işlemlerde `sayi1 op sayi2` kullanmak iyi olur.
- Kullanıcı sayı yerine harf girerse `double.parse` hata fırlatır. Bunu önlemek için `double.tryParse` tercih edilebilir.

---

## Örnek Çalıştırma

Örnek giriş:
- 1. sayı: 10
- 2. sayı: 2
- işlem: /

Örnek çıktı:
- sonuç: 5

---

## Kod

```dart
import 'dart:io';

void main() {
  stdout.write("1.Sayıyı giriniz: ");
  double sayi1 = double.parse(stdin.readLineSync()!);
  stdout.write("2.Sayıyı giriniz: ");
  double sayi2 = double.parse(stdin.readLineSync()!);
  stdout.write("İşlemi Giriniz:(+,-,*,/):");
  String islem = stdin.readLineSync()!;
  double sonuc;

  switch (islem) {
    case "+":
      sonuc = sayi2 + sayi1;
      break;
    case "-":
      sonuc = sayi2 - sayi1;
      break;
    case "*":
      sonuc = sayi2 * sayi1;
      break;
    case "/":
      sonuc = sayi1 / sayi2;
      break;
    default:
      print("Geçersiz operatör girdiniz");
      return;
  }
  print("sonuç: $sonuc");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu programda kullanıcıdan veri almak için hangi kütüphane kullanılmıştır?

- **A)** dart:math
- **B)** dart:io
- **C)** dart:convert
- **D)** flutter/material.dart

### Soru 2

`stdin.readLineSync()` fonksiyonunun görevi aşağıdakilerden hangisidir?

- **A)** Ekrana yazı yazdırmak
- **B)** Dosyadan okuma yapmak
- **C)** Kullanıcıdan klavye girdisi okumak
- **D)** Rastgele sayı üretmek

### Soru 3

`double.parse(...)` ne işe yarar?

- **A)** String'i int'e çevirir
- **B)** String'i double'a çevirir
- **C)** double'ı String'e çevirir
- **D)** Listeyi parse eder

### Soru 4

`switch (islem)` yapısının amacı nedir?

- **A)** Döngü oluşturmak
- **B)** Koşula göre farklı kod bloklarını çalıştırmak
- **C)** Liste elemanlarını sıralamak
- **D)** Fonksiyon tanımlamak

### Soru 5

Kullanıcı `*` girerse program hangi işlemi yapar?

- **A)** Toplama
- **B)** Çıkarma
- **C)** Çarpma
- **D)** Bölme

### Soru 6

`default:` bloğu ne zaman çalışır?

- **A)** Her zaman
- **B)** Hiçbir case eşleşmezse
- **C)** Sadece + girilirse
- **D)** Sadece / girilirse

### Soru 7

Programda `return;` ifadesi hangi durumda kullanılmıştır?

- **A)** Sonucu yazdırdıktan sonra
- **B)** Geçersiz operatör girildiğinde programı bitirmek için
- **C)** İki sayı aynıysa
- **D)** Bölme işlemi seçilince

### Soru 8

Bu programda işlem sonucu hangi değişkende tutuluyor?

- **A)** islem
- **B)** sonuc
- **C)** sayi1
- **D)** sayi2

### Soru 9

Programda sayıların tipi neden `double` seçilmiş olabilir?

- **A)** Sadece tam sayılarla çalışmak için
- **B)** Ondalıklı sayıları da desteklemek için
- **C)** Daha hızlı olduğu için
- **D)** Zorunlu olduğu için

### Soru 10

Aşağıdakilerden hangisi bu programın geliştirilmesi için doğru bir öneridir?

- **A)** `switch` yerine `for` döngüsü kullanmak
- **B)** Geçersiz sayı girilince çökmesin diye `tryParse` kullanmak
- **C)** `stdout.write` yerine sadece `return` kullanmak
- **D)** `double` yerine `bool` kullanmak

## Cevap Anahtarı

1. B
2. C
3. B
4. B
5. C
6. B
7. B
8. B
9. B
10. B

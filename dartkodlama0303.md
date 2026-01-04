# Dart Konsol: Do-While ile 0'a Kadar Toplama ve Ortalama

**Kaynak dosya:** `dartkodlama0303.dart`

## Bu dosyada ne yaptık?

Bu örnekte kullanıcıdan bir tam sayı alıp, **o sayıdan 0'a kadar** (0 dahil) olan tüm sayıları:

- tek tek ekrana yazdırıyoruz
- toplamını hesaplıyoruz
- ortalamasını hesaplıyoruz

Örneğin kullanıcı 3 girerse, program 3,2,1,0 sayılarını gezer.

---

## Öğreneceğin Konular

### 1) `do-while` döngüsü
`do-while` döngüsü şu mantıktadır:

1. Döngü gövdesi **en az 1 kere** çalışır.
2. Sonra koşula bakılır.
3. Koşul doğruysa devam eder, yanlışsa biter.

Bu nedenle, kullanıcı negatif bir sayı girse bile gövde **en az bir kez** çalışır.

### 2) Toplam ve ortalama hesabı
- `toplam` değişkeni adım adım artırılır.
- Ortalama için: `ortalama = toplam / elemanSayisi`

Bu programda eleman sayısı, `orijinalSayi + 1` olarak bulunuyor.
Çünkü:
- 0 dahil olduğu için toplam eleman sayısı 1 artar.

---

## Adım Adım Kod Akışı

1. Kullanıcıdan `sayi` okunur.
2. `orijinalSayi` değişkeninde başlangıç değeri saklanır.
   - Çünkü döngüde `sayi` sürekli azalacaktır.
3. `toplam = 0` ile başlangıç yapılır.
4. `do { ... } while (sayi >= 0);` döngüsü başlar:
   - Mevcut sayıyı yazdırır.
   - Toplama ekler.
   - Sayıyı 1 azaltır.
5. Döngü bitince:
   - Toplam yazdırılır
   - Ortalama yazdırılır

---

## Önemli Notlar

- Kullanıcı negatif sayı girerse ortalama hesabı mantıksız hale gelebilir (çünkü “0'a kadar” fikri bozulur). Bu durumda:
  - Negatif girişleri engellemek için başlangıçta kontrol eklemek iyi olur.
- `int.parse` yerine `int.tryParse` kullanmak programın çökmesini engeller.

---

## Örnek

Giriş: `4`

Döngüde yazdırılan sayılar: 4, 3, 2, 1, 0  
Toplam: 10  
Ortalama: 10 / 5 = 2.0

---

## Kod

```dart
import 'dart:io';
void main() {
  stdout.write("Bir sayı giriniz: ");
  int sayi = int.parse(stdin.readLineSync()!);
  int orijinalSayi = sayi;
  int toplam = 0;

  do {
    print("Sayı: $sayi");
    toplam += sayi;
    sayi--;
  } while (sayi >= 0);
  print("Toplam: $toplam");
  print("Ortalama: ${toplam / (orijinalSayi + 1)}");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu programda hangi döngü yapısı kullanılmıştır?

- **A)** for
- **B)** while
- **C)** do-while
- **D)** forEach

### Soru 2

`do-while` döngüsünün en önemli özelliği nedir?

- **A)** Koşul hiç kontrol edilmez
- **B)** Gövde en az bir kez çalışır
- **C)** Sadece listelerle çalışır
- **D)** Sonsuz döngü oluşturur

### Soru 3

Program kullanıcıdan aldığı sayıyı hangi değişkende saklıyor?

- **A)** toplam
- **B)** orijinalSayi
- **C)** sayi
- **D)** sonuc

### Soru 4

`orijinalSayi` değişkeni neden kullanılmıştır?

- **A)** Sayıyı rastgele yapmak için
- **B)** Döngüden sonra ortalama hesaplarken başlangıç değerini kaybetmemek için
- **C)** Ekrana yazı yazdırmak için
- **D)** Sayıyı 0 yapmak için

### Soru 5

Döngü her adımda `sayi` değişkenine ne yapıyor?

- **A)** 2 ile çarpıyor
- **B)** 1 artırıyor
- **C)** 1 azaltıyor
- **D)** Sabit tutuyor

### Soru 6

Bu programın amacı nedir?

- **A)** 0'dan girilen sayıya kadar toplamak
- **B)** Girilen sayıdan 0'a kadar olan sayıları toplamak
- **C)** Sadece çift sayıları toplamak
- **D)** Rastgele sayı üretmek

### Soru 7

`toplam / (orijinalSayi + 1)` ifadesindeki `+1` neden var?

- **A)** Hata, gereksiz
- **B)** 0 da dahil olduğu için eleman sayısı 1 fazla
- **C)** Bölme işlemi hızlansın diye
- **D)** Toplamı büyütmek için

### Soru 8

Kullanıcı 3 girerse toplam kaç olur? (3+2+1+0)

- **A)** 3
- **B)** 5
- **C)** 6
- **D)** 7

### Soru 9

Kullanıcı negatif bir sayı girerse do-while döngüsü ne yapar?

- **A)** Hiç çalışmaz
- **B)** En az bir kez çalışır ve sonra koşul yanlış olduğu için biter
- **C)** Sonsuza kadar çalışır
- **D)** Derleme hatası verir

### Soru 10

Bu programı daha güvenli yapmak için hangi geliştirme yapılabilir?

- **A)** `int.parse` yerine `int.tryParse` kullanmak ve null kontrolü yapmak
- **B)** `print`leri kaldırmak
- **C)** `do-while` yerine `switch` kullanmak
- **D)** `toplam` değişkenini `String` yapmak

## Cevap Anahtarı

1. C
2. B
3. C
4. B
5. C
6. B
7. B
8. C
9. B
10. A

# Dart: Exception Handling (throw, try-catch, custom exception, finally)

**Kaynak dosya:** `dartkodlama0702.dart`

## Bu dosyada ne yaptık?

Bu dosya tamamen **Hata Yönetimi (Exception Handling)** üzerine.

İki farklı örnek var:

1. Bölme işleminde bölen 0 olursa hata fırlatma
2. Yaş kontrolü yapıp geçersiz yaşlar için **özel bir exception** fırlatma

---

## 1) Exception Nedir?

Exception, program çalışırken oluşan “olağan dışı durum”dur.

Örnek:
- Kullanıcı sayı yerine harf girer
- 0’a bölme yapılır
- Yaş -5 girilir

Eğer bu hataları yakalamazsan program çöker.

---

## 2) Özel Exception Sınıfı

```dart
class YasHatasiException implements Exception {
  String mesaj;
  YasHatasiException(this.mesaj);
  @override
  String toString() => "Yaş Hatası: $mesaj";
}
```

Bu sayede “yaş hatası” için kendi hata türümüz oluyor.

---

## 3) `throw` ile hata fırlatma

### Bölme örneği:
```dart
if (bolen == 0) {
  throw ArgumentError("Bölen sıfır olamaz!");
}
```

### Yaş kontrolü örneği:
```dart
if (yas < 0) throw YasHatasiException("Yaş negatif olamaz!");
if (yas > 150) throw YasHatasiException("150 yaşından büyük olamaz!");
```

---

## 4) `try-catch` ile hatayı yakalama

```dart
try {
  // riskli kod
} catch (e) {
  // hata yakalanırsa burası çalışır
}
```

Bu sayede hata olsa bile program kontrolü bizde kalır.

---

## 5) `on ... catch` ile belirli hatayı yakalama

```dart
} on YasHatasiException catch (e) {
  print("Yaş hatası yakalandı: ${e.mesaj}");
}
```

Sadece `YasHatasiException` için özel davranış yazabiliriz.

---

## 6) `finally` bloğu

`finally`:
- hata olsa da olmasa da çalışır

Genelde:
- temizlik işlemleri
- log basma
- kapanış işleri

için kullanılır.

---

## Program Akışı

1. Önce bölme örneği denenir (`10/2` ve `10/0`).
2. Sonra bir yaş listesi tek tek dolaşılır.
3. Her yaş için `yasKontrol` denenir.
4. Hata varsa yakalanır, yoksa “geçerli yaş” yazdırılır.
5. `finally` ile her yaş hakkında “kullanılabilir mi?” mesajı basılır.

---

## İpuçları

- Exception yönetimi, gerçek hayattaki uygulamalarda “çökmeyen” sistemler için kritiktir.
- Özellikle kullanıcı input’u alınan her yerde `try-catch` veya güvenli parse yöntemleri gerekir.

---

## Kod

```dart
class YasHatasiException implements Exception {
  String mesaj;
  YasHatasiException(this.mesaj);

  @override
  String toString() => "Yaş Hatası: $mesaj";
}

double bolunme(double bolunen, double bolen) {
  if (bolen == 0) {
    throw ArgumentError("Bölen sıfır olamaz!");
  }
  return bolunen / bolen;
}

int yasKontrol(int yas) {
  if (yas < 0) {
    throw YasHatasiException("Yaş negatif olamaz!");
  } else if (yas > 150) {
    throw YasHatasiException("150 yaşından büyük olamaz!");
  }
  return yas;
}

void main() {
  try {
    double sonuc1 = bolunme(10, 2);
    print("Bölme sonucu: $sonuc1");
    double sonuc2 = bolunme(10, 0);
    print("Bölme sonucu: $sonuc2");
  } catch (e) {
    print("Hata yakalandı: $e");
  }
  print("---------- YAŞ KONTROLÜ ----------");

  List<int> tYas = [23, 19, 21, 151, 22, -5, -20, 35, -72, 20, 0, 25, 26];

  for (int yas in tYas) {
    try {
      int gYas = yasKontrol(yas);
      print("Geçerli yaş: $gYas");
    } on YasHatasiException catch (e) {
      print("Yaş hatası yakalandı: ${e.mesaj}");
    } catch (e) {
      print("Bilinmeyen hata: $e");
    } finally {
      if (yas >= 0 && yas <= 150) {
        print("Yaş: $yas kullanılabilir.\n");
      } else {
        print("Yaş: $yas geçersizdir.\n");
      }
    }
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Dart'ta hata fırlatmak için hangi anahtar kelime kullanılır?

- **A)** catch
- **B)** throw
- **C)** try
- **D)** break

### Soru 2

`YasHatasiException implements Exception` ne ifade eder?

- **A)** Bu sınıf özel bir hata türüdür
- **B)** Bu sınıf bir widget'tır
- **C)** Bu sınıf liste döndürür
- **D)** Bu sınıf JSON parse eder

### Soru 3

`bolunme(10, 0)` çağrısı ne yapar?

- **A)** 0 döndürür
- **B)** ArgumentError fırlatır
- **C)** null döndürür
- **D)** 10 döndürür

### Soru 4

`ArgumentError("Bölen sıfır olamaz!")` hangi durumda fırlatılıyor?

- **A)** Bölen 0 ise
- **B)** Bölünen 0 ise
- **C)** Yaş 0 ise
- **D)** Yaş 150 ise

### Soru 5

`try { ... } catch(e) { ... }` yapısının amacı nedir?

- **A)** Döngü kurmak
- **B)** Hataları yakalayıp programın çökmesini önlemek
- **C)** Sınıf tanımlamak
- **D)** Renk seçmek

### Soru 6

`on YasHatasiException catch (e)` ne sağlar?

- **A)** Sadece bu hata türünü özel olarak yakalamayı
- **B)** Sadece String hatalarını yakalamayı
- **C)** Hiçbir hata yakalamamayı
- **D)** Programı kapatmayı

### Soru 7

`finally` bloğu ne zaman çalışır?

- **A)** Sadece hata olursa
- **B)** Sadece hata olmazsa
- **C)** Her durumda (hata olsa da olmasa da)
- **D)** Hiç çalışmaz

### Soru 8

`yasKontrol` fonksiyonu 151 için ne yapar?

- **A)** 151 döndürür
- **B)** Yaş negatif olamaz hatası fırlatır
- **C)** 150 yaşından büyük olamaz hatası fırlatır
- **D)** 0 döndürür

### Soru 9

`int yasKontrol(int yas)` fonksiyonu geçerli yaş için ne döndürür?

- **A)** null
- **B)** Girilen yaşı aynen döndürür
- **C)** Her zaman 18 döndürür
- **D)** String döndürür

### Soru 10

Bu dosyada `for (int yas in tYas)` döngüsünün amacı nedir?

- **A)** Renk listesini dolaşmak
- **B)** Yaş listesindeki her değeri kontrol edip hataları yakalamak
- **C)** Sayıları toplamak
- **D)** UI çizmek

## Cevap Anahtarı

1. B
2. A
3. B
4. A
5. B
6. A
7. C
8. C
9. B
10. B

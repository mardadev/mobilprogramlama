# Dart: Generics (Kutu<T>, enBuyuk, listeyiFiltrele)

**Kaynak dosya:** `dartkodlama0701.dart`

## Bu dosyada ne yaptık?

Bu dosyada Dart’ta **Generics (Jenerikler)** konusunu görüyoruz.

Jenerikler şunu sağlar:
> “Aynı sınıfı / fonksiyonu farklı veri türleriyle tekrar yazmadan kullanabilirim.”

Örnek:
- `Kutu<int>` → içinde int tutan kutu
- `Kutu<String>` → içinde String tutan kutu

---

## 1) Generic Class: `Kutu<T>`

```dart
class Kutu<T> {
  T _icerik;
  Kutu(this._icerik);
}
```

Burada `T` bir “tip parametresi”dir.

Yani bu sınıf:
- `T=int` olursa int tutar
- `T=String` olursa String tutar
- `T=bool` olursa bool tutar

### Setter örneği
```dart
set icerik(T yeniIcerik) {
  _icerik = yeniIcerik;
}
```
Bu setter sayesinde kutunun içeriğini sonradan değiştirebiliyoruz ama tür güvenli şekilde.

---

## 2) Generic Function: `enBuyuk`

```dart
T enBuyuk<T extends Comparable>(T a, T b) {
  return a.compareTo(b) > 0 ? a : b;
}
```

### `extends Comparable` neden var?
Çünkü `compareTo` metodunu ancak **Comparable** olan türler destekler.
- `int`, `double`, `String` gibi türler Comparable’dır.

---

## 3) Higher-Order Function: `listeyiFiltrele`

```dart
List<T> listeyiFiltrele<T>(List<T> liste, bool Function(T) kosul)
```

Burada ikinci parametre:
- `bool Function(T)` yani “T alıp bool döndüren fonksiyon”dur.

Bu sayede:
- istediğin koşulu dışarıdan vererek filtreleme yaparsın.

Örnek:
```dart
(sayi) => sayi % 2 == 0
```

---

## Adım Adım `main()` Akışı

1. `Kutu<int>` ve `Kutu<String>` örnekleri oluşturulur.
2. İçerikleri yazdırılır.
3. `enBuyuk` fonksiyonu int ve String için kullanılır.
4. Bir sayı listesi filtrelenerek çift sayılar elde edilir.

---

## İpuçları

- Generics, özellikle koleksiyonlar ve tekrar eden şablonlarda çok kullanışlıdır.
- Tip hatalarını compile-time’da yakalamaya yardımcı olur.

---

## Kod

```dart
// Generic sınıf örneği

class Kutu<T> {
  T _icerik;

  Kutu(this._icerik);
  set icerik(T yeniIcerik) {
    _icerik = yeniIcerik;
  }

  void icerigiGoster() {
    print("Kutu içeriği: $_icerik {${T.toString()}} türündedir.");
  }
}

T enBuyuk<T extends Comparable>(T a, T b) {
  return a.compareTo(b) > 0 ? a : b;
}

List<T> listeyiFiltrele<T>(List<T> liste, bool Function(T) kosul) {
  List<T> sonuc = [];
  for (var eleman in liste) {
    if (kosul(eleman)) {
      sonuc.add(eleman);
    }
  }
  return sonuc;
}

void main() {
  Kutu<int> sayiKutusu = Kutu<int>(42);
  Kutu<String> metinKutusu = Kutu<String>("Merhaba");
  sayiKutusu.icerigiGoster();
  metinKutusu.icerigiGoster();

  int enBuyukSayi = enBuyuk<int>(10, 5);
  String enBuyukHarf = enBuyuk<String>("a", "z");
  print("En büyük sayı: $enBuyukSayi");
  print("En büyük harf: $enBuyukHarf");

  List<int> sayiListesi = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12];
  List<int> ciftSayilar = listeyiFiltrele(
    sayiListesi,
    (sayiListesi) => sayiListesi % 2 == 0,
  );
  print("Tüm sayılar: $sayiListesi");
  print("Çift sayılar: $ciftSayilar");
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Generics (jenerik) ne işe yarar?

- **A)** Kodun sadece tek bir türle çalışmasını sağlar
- **B)** Kodun farklı türlerle (int, String, vb.) tekrar yazmadan çalışmasını sağlar
- **C)** Sadece UI çizmek için kullanılır
- **D)** Hata yakalamak için kullanılır

### Soru 2

`class Kutu<T>` ifadesindeki `T` neyi temsil eder?

- **A)** Zorunlu olarak int
- **B)** Tip parametresi (kutu içeriğinin türü)
- **C)** Bir değişken adı
- **D)** Bir paket adı

### Soru 3

`Kutu<int>` kullanımı ne anlama gelir?

- **A)** Kutunun içinde String olacak
- **B)** Kutunun içinde int olacak
- **C)** Kutunun içinde sadece bool olacak
- **D)** Kutunun içinde liste olacak

### Soru 4

`T enBuyuk<T extends Comparable>(T a, T b)` ifadesindeki `extends Comparable` neden var?

- **A)** T'nin compareTo metodunu garanti etmek için
- **B)** T'nin her zaman String olması için
- **C)** T'nin null olmasını sağlamak için
- **D)** Döngü kurmak için

### Soru 5

`compareTo` sonucu 0'dan büyükse ne anlama gelir?

- **A)** a, b'den küçüktür
- **B)** a, b'ye eşittir
- **C)** a, b'den büyüktür
- **D)** a null'dır

### Soru 6

`listeyiFiltrele<T>(List<T> liste, bool Function(T) kosul)` fonksiyonunun ikinci parametresi nedir?

- **A)** Bir sayı
- **B)** Bir String
- **C)** Bir koşul fonksiyonu (predicate)
- **D)** Bir Map

### Soru 7

Filtreleme fonksiyonunda `kosul(eleman)` true dönerse ne olur?

- **A)** Eleman silinir
- **B)** Eleman sonuca eklenir
- **C)** Eleman ikiye bölünür
- **D)** Program kapanır

### Soru 8

Bu dosyada çift sayıları bulmak için kullanılan koşul hangisidir?

- **A)** `x % 2 == 0`
- **B)** `x % 2 == 1`
- **C)** `x > 10`
- **D)** `x == null`

### Soru 9

`Kutu<String>("Merhaba")` oluşturulduğunda `T` hangi tür olur?

- **A)** int
- **B)** double
- **C)** String
- **D)** bool

### Soru 10

Generics kullanmadan `enBuyuk` fonksiyonunu her tür için yazmak istersen ne olur?

- **A)** Kod tekrar eder, ayrı ayrı int/string fonksiyonları yazman gerekir
- **B)** Daha az kod yazarsın
- **C)** Hiç fonksiyon yazamazsın
- **D)** Dart derleme yapamaz

## Cevap Anahtarı

1. B
2. B
3. B
4. A
5. C
6. C
7. B
8. A
9. C
10. A

# Dart OOP: Class, Getter/Setter, Kalıtım ve Override

**Kaynak dosya:** `dartkodlama0502.dart`

## Bu dosyada ne yaptık?

Bu dosyada nesne yönelimli programlamanın (OOP) temel taşlarını görüyoruz:

- **Sınıf (class) ve nesne (object)**
- **Constructor (kurucu metot)**
- **Private alanlar (`_hiz`)**
- **Getter / Setter**
- **Kalıtım (Inheritance)**
- **Override ve `super` kullanımı**

---

## 1) Sınıf (Class) ve Nesne (Object)

`class Araba` bir “araba” nesnesinin sahip olacağı bilgileri ve davranışları tanımlar.

Bu sınıfta:
- `marka`, `model` → özellikler
- `_hiz` → hız (private)
- `bilgileriGoster()`, `hizlan()` → davranışlar (metotlar)

---

## 2) Private alan (`_hiz`)

Dart’ta bir değişkenin başına `_` koyarsan, bu değişken **sadece aynı dosya/kütüphane içinde erişilebilir** olur.

Bu yüzden:
- dışarıdan `deneme2._hiz = 200;` gibi bir şey yapılamaz
- bunun yerine **getter/setter** kullanılır

---

## 3) Getter ve Setter

### Getter
Okuma için:

```dart
int get hiz => _hiz;
```

### Setter
Yazma için ve aynı zamanda kontrol koymak için:

```dart
set hiz(int yeniHiz) {
  if (yeniHiz >= 0) {
    _hiz = yeniHiz;
  } else {
    print("Hız negatif olamaz");
  }
}
```

Bu sayede kullanıcı yanlışlıkla “-50 km/h” gibi bir değer set edemez.

---

## 4) Constructor (Kurucu metot)

Bu satır “kısaltılmış constructor” örneğidir:

```dart
Araba(this.marka, this.model, this._hiz);
```

Ayrıca **named constructor** var:

```dart
Araba.bos() : marka = "", model = "", _hiz = 0;
```

Bu, “boş araba oluştur” gibi özel bir kurucu sağlar.

---

## 5) Kalıtım (Inheritance): `extends`

`SporAraba`, `Araba` sınıfının “özel bir türü” gibi düşünülür:

```dart
class SporAraba extends Araba { ... }
```

SporAraba:
- Araba’nın tüm özelliklerine/metotlarına sahiptir
- Ek olarak `turbo` özelliği ve turbo metotları vardır

---

## 6) Override ve `super`

SporAraba, `bilgileriGoster()` metodunu kendine göre yeniden yazar:

```dart
@override
void bilgileriGoster() { ... }
```

Ayrıca gerektiğinde üst sınıftaki metodu çağırır:

```dart
super.hizlan(50);
```

Bu “Araba sınıfının hizlan metodunu kullan” demektir.

---

## Adım Adım `main()` Akışı

1. İki farklı Araba oluşturulur.
2. Getter ile hız/model okunur.
3. Setter ile hız değiştirilir.
4. `hizlan` metodu çağrılır.
5. Bir `SporAraba` oluşturulur ve turbo fonksiyonları denenir.

---

## İyileştirme Önerileri

- `hizlan(-50)` gibi bir kullanım hızın negatif olmasına neden olabilir. `hizlan` içinde de kontrol eklenebilir.
- `turboAc`/`turboKapat` hız değişimini daha mantıklı bir kuralla yapabilir.

---

## Kod

```dart
// Class yapısı ve getter/setter kullanımı

class Araba {
  String marka;
  String model;
  int _hiz;

  Araba(this.marka, this.model, this._hiz);
  Araba.bos() : marka = "", model = "", _hiz = 0;
  int get hiz => _hiz;
  String get adi => model;

  set hiz(int yeniHiz) {
    if (yeniHiz >= 0) {
      _hiz = yeniHiz;
    } else {
      print("Hız negatif olamaz");
    }
  }

  void bilgileriGoster() {
    print("Marka: $marka, Model: $model, Hız: $_hiz Km/h");
  }

  void hizlan(int artis) {
    _hiz += artis;
    print("Araba $artis Km/h hızlandı. Yeni hız: $_hiz Km/h");
  }
}

class SporAraba extends Araba {
  bool turbo;

  SporAraba(super.marka, super.model, super.hiz, this.turbo);

  @override
  void bilgileriGoster() {
    String turboDurumu = turbo ? "Açık" : "Kapalı";
    print(
      "Spor Araba - Marka: $marka, Model: $model, Hız: $hiz Km/h, Turbo: $turboDurumu",
    );
  }

  void turboAc() {
    if (!turbo) {
      turbo = true;
      print("Turbo açıldı!");
      super.hizlan(50);
    } else {
      print("Turbo zaten açık!");
    }
  }

  void turboKapat() {
    if (turbo) {
      turbo = false;
      print("Turbo kapatıldı!");
      super.hizlan(-50);
    } else {
      print("Turbo zaten kapalı!");
    }
  }
}

void ayrac() {
  print("**************************");
}

void main() {
  var deneme1 = Araba("Seat", "Ibiza", 180);
  Araba deneme2 = Araba("Renault", "Megane", 90);

  ayrac();
  deneme1.bilgileriGoster();
  ayrac();

  int a = deneme2.hiz;
  String b = deneme2.adi;
  print("2. Araba Adı: $b");
  print("2. Hızı: $a Km/h");
  ayrac();

  deneme2.hiz = 110;
  deneme2.bilgileriGoster();
  ayrac();

  deneme2.hizlan(20);
  deneme2.bilgileriGoster();
  ayrac();

  var sporAraba = SporAraba("Ferrari", "488 GTB", 350, false);
  sporAraba.turboKapat();
  sporAraba.bilgileriGoster();
  ayrac();
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

`class Araba` neyi temsil eder?

- **A)** Bir fonksiyon
- **B)** Bir veri tipi / nesne şablonu
- **C)** Bir döngü
- **D)** Bir paket

### Soru 2

Araba sınıfındaki `_hiz` değişkeninin başındaki `_` ne anlama gelir?

- **A)** Global değişken
- **B)** Private (kütüphane içi gizli) alan
- **C)** Sabit (final)
- **D)** Liste

### Soru 3

`Araba(this.marka, this.model, this._hiz);` satırı hangi kavramı gösterir?

- **A)** named constructor
- **B)** factory constructor
- **C)** kısaltılmış (shorthand) constructor
- **D)** override

### Soru 4

`Araba.bos()` nasıl bir yapıdır?

- **A)** Getter
- **B)** Setter
- **C)** Named constructor (isimli kurucu)
- **D)** Abstract method

### Soru 5

`int get hiz => _hiz;` ne yapar?

- **A)** Hızı değiştirir
- **B)** Hızı okuma (getter) sağlar
- **C)** Hızı sıfırlar
- **D)** Hızlanma yapar

### Soru 6

Setter içinde `yeniHiz >= 0` kontrolünün amacı nedir?

- **A)** Negatif hız yazılmasını engellemek
- **B)** Arabanın markasını değiştirmek
- **C)** Modeli silmek
- **D)** Turbo açmak

### Soru 7

`class SporAraba extends Araba` ifadesi ne anlama gelir?

- **A)** SporAraba, Araba'nın bir örneğidir
- **B)** SporAraba, Araba'dan kalıtım alır
- **C)** Araba, SporAraba'dan kalıtım alır
- **D)** İkisi birbirinden bağımsızdır

### Soru 8

`@override` etiketi neyi belirtir?

- **A)** Yeni bir sınıf tanımlar
- **B)** Üst sınıftaki metodu yeniden yazdığımızı belirtir
- **C)** Değişkeni sabitler
- **D)** Dosya import eder

### Soru 9

`super.hizlan(50);` ne yapar?

- **A)** SporAraba'nın kendi metodunu çağırır
- **B)** Üst sınıftaki (Araba) hizlan metodunu çağırır
- **C)** Programı kapatır
- **D)** Setter'ı çağırır

### Soru 10

`SporAraba` içindeki `turboAc()` metodu turbo zaten açıksa ne yazdırır?

- **A)** Turbo kapatıldı!
- **B)** Turbo açıldı!
- **C)** Turbo zaten açık!
- **D)** Hız negatif olamaz

## Cevap Anahtarı

1. B
2. B
3. C
4. C
5. B
6. A
7. B
8. B
9. B
10. C

# Dart OOP: Polymorphism (Çok Biçimlilik) - Hayvan/Kedi/Köpek

**Kaynak dosya:** `dartkodlama0601.dart`

## Bu dosyada ne yaptık?

Bu dosyada OOP’nin çok önemli bir konusu olan **Polymorphism (Çok Biçimlilik)** gösteriliyor.

Bir üst sınıfımız var: **Hayvan**  
Bu üst sınıftan türeyen iki alt sınıfımız var: **Kedi** ve **Kopek**

Sonra bu iki farklı türü, tek bir listede `List<Hayvan>` olarak tutup aynı döngü içinde işleterek polymorphism’i görüyoruz.

---

## 1) Üst Sınıf: `Hayvan`

Hayvan sınıfı bir “genel şablon”:

- `_ad`, `_tur`, `_yas` alanlarını tutar (private)
- Getter’lar ile okunabilir:
  - `ad`, `tur`, `yas`
- Ortak metotlar:
  - `sesCikar()` → varsayılan davranış
  - `bilgileriGoster()` → temel bilgileri yazdırır

---

## 2) Alt Sınıflar: `Kedi` ve `Kopek`

### Kedi
- `Hayvan`’dan türetilir: `extends Hayvan`
- Ek alan: `_evcilMi`
- `sesCikar()` override edilmiştir: kedi “miyavlar”
- Ek metot: `oyunOyna()`
- `bilgileriGoster()` override edilip `super.bilgileriGoster()` ile üst bilgileri de yazdırır.

### Köpek
- Ek alan: `_cins`
- `sesCikar()` override edilmiştir: köpek “havlar”
- Ek metot: `bekcilikYap()`
- `bilgileriGoster()` yine `super` ile desteklenmiştir.

---

## 3) Polymorphism Nerede?

Şu satır asıl olay:

```dart
List<Hayvan> hayvanlar = [kedi, kopek];
```

Yani:
- Listin tipi `Hayvan`
- Ama içinde `Kedi` ve `Kopek` nesneleri var

Döngüde:

```dart
for (Hayvan hayvan in hayvanlar) {
  hayvan.bilgileriGoster();
  hayvan.sesCikar();
}
```

Burada `sesCikar()` çağrısı:
- Eğer nesne Kedi ise → Kedi’nin `sesCikar`ı çalışır
- Eğer nesne Köpek ise → Köpek’in `sesCikar`ı çalışır

İşte buna **polymorphism** diyoruz.

---

## Yeni Başlayanlar İçin İpuçları

- Polymorphism, “tek bir tip gibi davran ama aslında farklı davranışlar üret” mantığıdır.
- Bu sayede kod tekrarını azaltırız ve sistem genişlemeye açık olur.
  - Yarın “Kus” sınıfı eklersen, `List<Hayvan>` mantığı bozulmadan çalışır.

---

## Kod

```dart
// Polymorphism (Çok Biçimlilik) Örneği
class Hayvan {
  String _ad;
  String _tur;
  int _yas;

  Hayvan(this._ad, this._tur, this._yas);

  String get ad => _ad;
  String get tur => _tur;
  int get yas => _yas;

  void sesCikar() {
    print("$_ad ses çıkarıyor.");
  }

  void bilgileriGoster() {
    print("Ad: $_ad, Tür: $_tur, Yaş: $_yas");
  }
}

class Kedi extends Hayvan {
  bool _evcilMi;
  Kedi(String ad, int yas, this._evcilMi) : super(ad, "Kedi", yas);

  bool get evcilMi => _evcilMi;

  @override
  void sesCikar() {
    print("$ad miyavlıyor.");
  }

  void oyunOyna() {
    print("$ad oyun oynuyor.");
  }

  @override
  void bilgileriGoster() {
    super.bilgileriGoster();
    print("Evcil mi: ${_evcilMi ? "Evet" : "Hayır"}");
  }
}

class Kopek extends Hayvan {
  String _cins;
  Kopek(String ad, int yas, this._cins) : super(ad, "Köpek", yas);

  String get cins => _cins;

  @override
  void sesCikar() {
    print("$ad havlıyor.");
  }

  void bekcilikYap() {
    print("$ad evi bekliyor.");
  }

  @override
  void bilgileriGoster() {
    super.bilgileriGoster();
    print("Cins: $_cins");
  }
}

void main() {
  Kedi kedi = Kedi("Maviş", 5, true);
  Kopek kopek = Kopek("Sülüman", 3, "Pug");
  List<Hayvan> hayvanlar = [kedi, kopek];

  for (Hayvan hayvan in hayvanlar) {
    hayvan.bilgileriGoster();
    hayvan.sesCikar();
    print("--------------------");
  }

  kedi.oyunOyna();
  kopek.bekcilikYap();
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Polymorphism (çok biçimlilik) en basit haliyle ne demektir?

- **A)** Aynı kodun farklı türde nesnelerle çalışabilmesi
- **B)** Sadece listelerle çalışmak
- **C)** Her zaman switch-case kullanmak
- **D)** Rastgele sayı üretmek

### Soru 2

Bu dosyada temel (üst) sınıf hangisidir?

- **A)** Kedi
- **B)** Kopek
- **C)** Hayvan
- **D)** Random

### Soru 3

`class Kedi extends Hayvan` ne anlama gelir?

- **A)** Kedi, Hayvan'dan kalıtım alır
- **B)** Hayvan, Kedi'den kalıtım alır
- **C)** Kedi bir fonksiyondur
- **D)** Kedi bir enumdur

### Soru 4

`@override void sesCikar()` ifadesi neyi gösterir?

- **A)** Yeni bir sınıf açmayı
- **B)** Üst sınıftaki metodu yeniden yazmayı
- **C)** Private değişkeni
- **D)** Import işlemeyi

### Soru 5

`List<Hayvan> hayvanlar = [kedi, kopek];` satırının önemi nedir?

- **A)** Sadece kedileri tutar
- **B)** Farklı alt sınıfları tek bir üst tip listesinde toplayarak polymorphism sağlar
- **C)** Listeyi Map'e çevirir
- **D)** Hata verir

### Soru 6

For döngüsünde `hayvan.sesCikar()` çağrılınca ne olur?

- **A)** Her zaman Hayvan sınıfının metodu çalışır
- **B)** Nesnenin gerçek tipine göre (Kedi/Köpek) override edilmiş metot çalışır
- **C)** Derleme hatası olur
- **D)** Hiçbir şey olmaz

### Soru 7

`super.bilgileriGoster()` çağrısı ne işe yarar?

- **A)** Alt sınıfı siler
- **B)** Üst sınıftaki bilgileriGoster metodunu çalıştırır
- **C)** Constructor'ı tekrar çağırır
- **D)** Döngüyü bitirir

### Soru 8

Kedi sınıfına özel olan metot hangisidir?

- **A)** bekcilikYap
- **B)** oyunOyna
- **C)** bilgileriGoster
- **D)** sesCikar

### Soru 9

Köpek sınıfına özel olan metot hangisidir?

- **A)** bekcilikYap
- **B)** oyunOyna
- **C)** metreKareGoster
- **D)** turboAc

### Soru 10

Bu dosyadaki `Hayvan` sınıfı hangi bilgileri tutuyor?

- **A)** ad, tur, yas
- **B)** marka, model, hiz
- **C)** şehir, ülke
- **D)** renk, opacity

## Cevap Anahtarı

1. A
2. C
3. A
4. B
5. B
6. B
7. B
8. B
9. A
10. A

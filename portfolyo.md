# Flutter: Portfolyo UI (Card, ListView, Assets, Helper Widgets)

**Kaynak dosya:** `portfolyo.dart`

## Bu dosyada ne yaptık?

Bu dosyada Flutter ile tek sayfalık bir **Portfolyo (Portfolio) ekranı** tasarladık.

Ekranda:
- Profil fotoğrafı ve isim/ünvan
- Kişisel bilgiler (eğitim, e-posta, telefon)
- Projeler listesi
- Blog yazıları (başlık, yazar, tarih, görsel, “Devamını Oku” butonu)

Bu dosya özellikle **UI düzeni (layout)** ve **bileşen (widget) kompozisyonu** pratiği için çok iyi.

---

## Projeyi Çalıştırma

1. Proje oluştur:
   ```bash
   flutter create portfolyo_app
   cd portfolyo_app
   ```

2. `lib/main.dart` içeriğini bu dosyayla değiştir.

3. Assets (resimler) için:
   - Projede `assets/images/` klasörü oluştur.
   - `profile.jpg` ve blog görsellerini bu klasöre koy.

4. `pubspec.yaml` dosyasında assets aç:
   ```yaml
   flutter:
     assets:
       - assets/images/
   ```

5. Çalıştır:
   ```bash
   flutter run
   ```

---

## 1) Uygulama Yapısı

- `MainApp` → `MaterialApp` + `Scaffold`
- `PortfolioPage` → sayfanın tüm içeriği

---

## 2) Üst Profil Kartı

Profil kısmı bir `Card` içinde:

- `CircleAvatar` ile yuvarlak profil fotoğrafı
- `Text` ile isim ve ünvan

```dart
CircleAvatar(
  radius: 50,
  backgroundImage: AssetImage('assets/images/profile.jpg'),
)
```

---

## 3) Kaydırılabilir İçerik: `Expanded + ListView`

Sayfada üstte profil kartı var, altta uzun bir içerik (kişisel bilgiler, projeler, bloglar) var.
Bu yüzden:

- Column içinde
- altta `Expanded(child: ListView(...))` kullanılmış.

Bu, “alt kısım kaydırılabilir olsun” demektir.

---

## 4) Tekrarlı UI’ları Fonksiyonla Üretmek

Projeler ve bilgiler için tekrar eden kartlar var.
Bunları tek tek yazmak yerine yardımcı fonksiyon kullanılmış:

- `_buildProjectCard(title, description, icon)`

Bu yaklaşım:
- kod tekrarını azaltır
- bakımını kolaylaştırır

---

## 5) Blog Post Kartı

Blog kartı içinde:

- Üstte görsel (`Image.asset`)
- Görselin köşeleri yuvarlansın diye `ClipRRect`
- Yazar ve tarih satırı (`Row`)
- İçerik metni
- “Devamını Oku” butonu (`TextButton`)

`errorBuilder` ile resim bulunamazsa yerine ikon gösteriliyor. Bu, kullanıcı deneyimini iyileştirir.

---

## Yeni Başlayanlar İçin İpuçları

- Flutter’da layout’un temeli: `Row`, `Column`, `Padding`, `SizedBox`, `Expanded`
- Scroll gereken yerde `ListView` veya `SingleChildScrollView` kullanırsın.
- Assets kullanıyorsan mutlaka `pubspec.yaml` ayarlarını kontrol et.

---

## İyileştirme Önerileri

- “Devamını Oku” butonuna basınca yeni sayfaya gitmek (`Navigator.push`)
- Projeleri dinamik bir listeden üretmek
- Gerçek blog içeriğini model sınıfıyla yönetmek

---

## Kod

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: const Text(
            'Mustafa Arda Düşova',
            style: TextStyle(color: Colors.white),
            textAlign: TextAlign.center,
          ),
          backgroundColor: const Color.fromARGB(255, 208, 164, 6),
        ),
        body: const PortfolioPage(),
      ),
    );
  }
}

class PortfolioPage extends StatelessWidget {
  const PortfolioPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16.0),
      child: Column(
        children: [
          Card(
            elevation: 4,
            child: Padding(
              padding: const EdgeInsets.all(16.0),
              child: Column(
                children: [
                  CircleAvatar(
                    radius: 50,
                    backgroundColor: Colors.grey[300],
                    backgroundImage: const AssetImage(
                      'assets/images/profile.jpg',
                    ),
                  ),
                  const SizedBox(height: 16),
                  const Text(
                    'Mustafa Arda Düşova',
                    style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                  ),
                  const Text(
                    'Front-End Web Developer & Digital Content Editor',
                    textAlign: TextAlign.center,
                  ),
                ],
              ),
            ),
          ),
          const SizedBox(height: 16),
          Expanded(
            child: ListView(
              children: [
                const Text(
                  'Kişisel Bilgiler',
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 8),
                _buildProjectCard(
                  'Eğitim',
                  'Kırklareli Üniversitesi Bilgisayar Programcılığı (2024 - Devam Ediyor)',
                  Icons.school,
                ),
                _buildProjectCard(
                  'E-posta Adresi',
                  'ayberkilcan2003@gmail.com',
                  Icons.email,
                ),
                _buildProjectCard(
                  'Telefon Numarası',
                  '+90 533 255 8657',
                  Icons.phone,
                ),
                const SizedBox(height: 16),
                const Text(
                  'Projeler',
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 8),
                _buildProjectCard('Proje 1', 'Proje 1 açıklama', Icons.web),
                _buildProjectCard(
                  'Proje 2',
                  'Proje 2 açıklama',
                  Icons.design_services,
                ),
                _buildProjectCard(
                  'Proje 3',
                  'Proje 3 açıklama',
                  Icons.design_services,
                ),
                const SizedBox(height: 24),
                const Text(
                  'Blog Yazıları',
                  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
                ),
                const SizedBox(height: 16),
                _buildBlogPost(
                  'Flutter ile Modern Mobil Uygulamalar',
                  'Flutter, Google tarafından geliştirilen açık kaynaklı bir mobil uygulama geliştirme framework\'üdür...',
                  'Mustafa Arda Düşova',
                  '17 Kasım 2025',
                  'assets/images/blog1.png',
                ),
                _buildBlogPost(
                  'Web Geliştirmede Yeni Trendler',
                  'Web geliştirme dünyası sürekli değişiyor ve 2025 yılında da bu değişim hızla devam ediyor...',
                  'Mustafa Arda Düşova',
                  '17 Kasım 2025',
                  'assets/images/blog2.png',
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  Widget _buildProjectCard(String title, String description, IconData icon) {
    return Card(
      elevation: 2,
      margin: const EdgeInsets.only(bottom: 12),
      child: ListTile(
        leading: Icon(
          icon,
          size: 40,
          color: const Color.fromARGB(209, 208, 164, 6),
        ),
        title: Text(title, style: const TextStyle(fontWeight: FontWeight.bold)),
        subtitle: Text(description),
        trailing: const Icon(Icons.arrow_forward_ios),
      ),
    );
  }

  Widget _buildBlogPost(
    String title,
    String content,
    String author,
    String date,
    String imagePath,
  ) {
    return Card(
      elevation: 4,
      margin: const EdgeInsets.only(bottom: 20),
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          ClipRRect(
            borderRadius: const BorderRadius.vertical(top: Radius.circular(12)),
            child: Container(
              height: 200,
              width: double.infinity,
              color: Colors.grey[300],
              child: Image.asset(
                imagePath,
                fit: BoxFit.cover,
                errorBuilder: (context, error, stackTrace) {
                  return Container(
                    color: Colors.grey[300],
                    child: const Icon(
                      Icons.image,
                      size: 50,
                      color: Colors.grey,
                    ),
                  );
                },
              ),
            ),
          ),
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  title,
                  style: const TextStyle(
                    fontSize: 18,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                const SizedBox(height: 12),
                Row(
                  children: [
                    CircleAvatar(
                      radius: 16,
                      backgroundColor: Colors.grey[300],
                      backgroundImage: const AssetImage(
                        'assets/images/profile.jpg',
                      ),
                      onBackgroundImageError: (exception, stackTrace) {},
                      child: const Icon(Icons.person, size: 16),
                    ),
                    const SizedBox(width: 8),
                    Text(
                      author,
                      style: const TextStyle(
                        fontWeight: FontWeight.w500,
                        fontSize: 14,
                      ),
                    ),
                    const SizedBox(width: 16),
                    Icon(
                      Icons.calendar_today,
                      size: 16,
                      color: Colors.grey[600],
                    ),
                    const SizedBox(width: 4),
                    Text(
                      date,
                      style: TextStyle(fontSize: 14, color: Colors.grey[600]),
                    ),
                  ],
                ),
                const SizedBox(height: 12),
                Text(
                  content,
                  style: const TextStyle(fontSize: 14, height: 1.5),
                ),
                const SizedBox(height: 12),
                Align(
                  alignment: Alignment.centerRight,
                  child: TextButton(
                    onPressed: () {},
                    child: const Text(
                      'Devamını Oku →',
                      style: TextStyle(
                        color: Color.fromARGB(255, 208, 164, 6),
                        fontWeight: FontWeight.w500,
                      ),
                    ),
                  ),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## Kendini Test Et: 10 Çoktan Seçmeli Soru

### Soru 1

Bu dosyadaki uygulamanın amacı nedir?

- **A)** Sayı toplamak
- **B)** Kişisel portfolyo sayfası UI'ı göstermek
- **C)** API'den todo çekmek
- **D)** Rastgele renk seçmek

### Soru 2

Profil fotoğrafını göstermek için hangi widget kullanılmış?

- **A)** ListTile
- **B)** CircleAvatar
- **C)** RadioListTile
- **D)** FutureBuilder

### Soru 3

`AssetImage('assets/images/profile.jpg')` ne anlama gelir?

- **A)** İnternetten resim çeker
- **B)** Proje içindeki assets klasöründen resim yükler
- **C)** Kamerayı açar
- **D)** Dosya siler

### Soru 4

Column içinde kaydırılabilir içerik için hangi yapı kullanılmış?

- **A)** Expanded + ListView
- **B)** Switch-case
- **C)** do-while
- **D)** try-catch

### Soru 5

`Card` widget'ı genelde ne için kullanılır?

- **A)** Rastgele sayı üretmek
- **B)** Yükseltilmiş (elevation) görünümlü kart tasarımı için
- **C)** HTTP isteği için
- **D)** Dosya okumak için

### Soru 6

Projeler/Kişisel bilgiler için tekrar eden kartları üretmek amacıyla hangi yaklaşım kullanılmış?

- **A)** Her kartı kopyala-yapıştır
- **B)** Yardımcı fonksiyon: _buildProjectCard
- **C)** Sadece print
- **D)** Enum

### Soru 7

Blog post kartında üstteki görselin köşelerini yuvarlamak için hangi widget kullanılmış?

- **A)** ClipRRect
- **B)** Expanded
- **C)** SizedBox
- **D)** Center

### Soru 8

`Image.asset(..., errorBuilder: ...)` ne işe yarar?

- **A)** Resmi internetten indirir
- **B)** Resim yüklenemezse alternatif UI gösterir
- **C)** Resmi siler
- **D)** Resmi büyütür

### Soru 9

`TextButton` ile yapılan 'Devamını Oku →' butonunun amacı nedir?

- **A)** Sayacı artırmak
- **B)** Kullanıcı etkileşimi/aksiyon butonu göstermek (şu an boş)
- **C)** Rastgele renk seçmek
- **D)** JSON parse etmek

### Soru 10

Assets resimlerinin çalışması için Flutter projesinde hangi dosyada ayar yapılır?

- **A)** main.dart
- **B)** pubspec.yaml
- **C)** android/app/build.gradle
- **D)** README.md

## Cevap Anahtarı

1. B
2. B
3. B
4. A
5. B
6. B
7. A
8. B
9. B
10. B

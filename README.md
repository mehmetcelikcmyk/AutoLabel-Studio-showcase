<div align="center">
  <img src="assets/logo.png" alt="AutoLabel Studio Logo" width="96" />
  <h1>AutoLabel Studio</h1>
  <p>Tarayıcı üzerinden çalışan yapay zeka destekli nesne tespiti ve görüntü etiketleme platformu</p>

  <p>
    <a href="https://autolabelstudio.com/">
      <img src="https://img.shields.io/badge/Canl%C4%B1%20Platform-autolabelstudio.com-2563eb?style=for-the-badge" alt="Canlı Platform" />
    </a>
    <img src="https://img.shields.io/badge/Model-YOLOv8--World%20v2-0284c7?style=for-the-badge" alt="YOLOv8-World v2" />
    <img src="https://img.shields.io/badge/Backend-FastAPI-059669?style=for-the-badge" alt="FastAPI" />
    <img src="https://img.shields.io/badge/Altyap%C4%B1-Cloudflare%20Pages%20%26%20D1-0f172a?style=for-the-badge" alt="Cloudflare Pages ve D1" />
  </p>

  <br />
  <img src="assets/banner.png" alt="AutoLabel Studio Editör Vitrin Görseli" width="100%" />
</div>

<br />

> Bu depo projenin halka açık tanıtım vitrinidir. Uygulamanın kaynak kodları, servis katmanı ve model ağırlıkları özel bir depoda tutulmaktadır. Canlı platforma [autolabelstudio.com](https://autolabelstudio.com/) adresinden ulaşabilirsiniz.

## Proje Hakkında

AutoLabel Studio, bilgisayarlı görü projelerinde en fazla zaman alan veri seti hazırlama sürecini hızlandırmak için geliştirilmiş web tabanlı bir etiketleme stüdyosudur. Masaüstüne herhangi bir paket kurmadan doğrudan tarayıcıda proje oluşturabilir, görsellerinizi yükleyebilir, hem manuel hem de sıfır-öğrenme destekli yapay zeka modeliyle etiketleme yapabilir ve çıktınızı doğrudan eğitime hazır paket olarak indirebilirsiniz.

Platform bireysel geliştiricilerin yanında araştırma ve yarışma ekiplerinin çakışmasız çalışabilmesi için çoklu çalışma alanı, görev dağıtımı ve aktif oturum güvenliği sunar.

## Öne Çıkan Özellikler

| Modül | Sağladığı İmkan |
| --- | --- |
| **Otomatik AI Etiketleme** | `YOLOv8-World v2` modelleriyle `s`, `m`, `l` ve `x` seçeneklerinde metin komutu vererek ön eğitim gerektirmeden tek görselde veya toplu arka plan akışında otomatik tespit |
| **Klasik Kutu ve Poligon** | Nesne tespiti için dikdörtgen kutu çizimi, segmentasyon için çokgen çizimi, akıllı tıkla modu ve tek tuşla kutu sıkılaştırma |
| **AI Asistan** | Sohbet tabanlı yardımcı üzerinden proje sınıflarını ve nesne algılama komutlarını planlama |
| **Çoklu Dışa Aktarma** | `train`, `val` ve `test` ayrımı ile otomatik `data.yaml` içeren YOLO TXT ZIP, ayrıca COCO JSON ve Pascal VOC XML çıktıları |
| **Görsel ve Medya Havuzu** | Çalışma alanındaki tüm projelerin görsellerini tek ekranda arama, proje ve etiket durumuna göre filtreleme |
| **Ekip ve Görev Dağıtımı** | Çalışma alanları oluşturma, e-posta ile üye davet etme, kaptanlık devri, çakışmasız görsel dağıtma ve teslim takibi |
| **Hazır Şablonlar** | Farklı bilgisayarlı görü senaryoları için hızlı başlangıç şablonlarını inceleme ve projeye uyarlama |
| **Hesap ve Oturum Güvenliği** | Resend üzerinden 6 haneli e-posta doğrulama, DNS MX ve A alan adı kontrolü, Google OAuth, kayan oturum süresi ve diğer cihaz oturumlarını tek tıkla kapatma |

## Çalışma Akışı

1. **Hesap ve Çalışma Alanı Oluşturma** Kullanıcı 6 haneli e-posta doğrulaması veya Google hesabı ile giriş yapıp kişisel ya da ekip çalışma alanını başlatır.
2. **Proje Planlama ve Görsel Yükleme** Sınıflar manuel olarak veya AI asistan desteğiyle tanımlanır, ardından görseller sürükle bırak yöntemiyle projeye eklenir.
3. **Etiketleme ve İyileştirme** Tuval üzerinde otomatik etiketleme çalıştırılır, gerekiyorsa kutu ve poligon araçlarıyla ince ayar yapılır, kılavuz çizgileri ve netleştirme filtresiyle doğruluk artırılır.
4. **Dışa Aktarma** Etiketlenen veri seti istenen `train`, `val` ve `test` oranlarıyla bölünüp `data.yaml` dosyasıyla birlikte ZIP olarak indirilir veya COCO JSON ve Pascal VOC XML biçiminde dışa aktarılır.

## Mimari Özeti

| Katman | Teknoloji | Görev |
| --- | --- | --- |
| **Web Arayüzü** | HTML, CSS, Modüler JavaScript ve Cloudflare Pages | Tuval editörü, çalışma alanı paneli, AI asistan ve medya havuzu |
| **API Servisi** | Python ve FastAPI, Railway üzerinde barındırma | Kimlik doğrulama, proje yönetimi, etiketleme, dışa aktarma ve ekip akışı |
| **Yapay Zeka Motoru** | YOLOv8-World v2 ve klasik YOLOv8 ailesi | Metin tabanlı sıfır-öğrenme nesne tespiti ve toplu etiketleme |
| **Veritabanı** | Cloudflare D1 | Kullanıcılar, oturumlar, çalışma alanları, projeler, şablonlar ve görev kayıtları |
| **Dosya Depolama** | Cloudflare R2 | Görseller ve oluşturulan veri seti arşivleri |
| **E-posta Servisi** | Resend HTTPS API | Kayıt doğrulama kodları, şifre sıfırlama ve ekip davetleri |

## Editör Klavye Kısayolları

Aşağıdaki kısayollar doğrudan aktif editör tuvalinden doğrulanmıştır.

| Kısayol | İşlev |
| --- | --- |
| `B` veya `C` | Dikdörtgen kutu çizim moduna geçiş |
| `P` | Poligon çizim moduna geçiş, `Enter` ile tamamlama ve `Backspace` ile son köşeyi silme |
| `V` veya `S` | Seçim ve taşıma moduna geçiş |
| `W` veya `Q` | Akıllı tık moduna geçiş |
| `H` | El ve tuval kaydırma moduna geçiş |
| `R` | Seçili kutuyu sıkılaştırma |
| `A` veya Sol Ok | Önceki görsele geçme |
| `D` veya Sağ Ok | Sonraki görsele geçme |
| `Ctrl+S` | Mevcut görsel etiketlerini manuel kaydetme |
| `Ctrl+I` | Otomatik etiketleme veya seçili kutu varsa sıkılaştırma |
| `Ctrl+Z` ve `Ctrl+Y` | İşlemi geri alma ve ileri alma |
| `Ctrl+C` ve `Ctrl+V` | Seçili kutuları kopyalama ve yapıştırma |
| `Ctrl+Shift+V` | Önceki görseldeki kutuları mevcut görsele kopyalama |
| `Delete` veya `Backspace` | Seçili kutuyu silme |
| `E` | Otomatik netleştirme ve kontrast filtresini açıp kapatma |
| `X` | Görseli inceleme için işaretleme |
| `F` | Tam ekran çalışma modunu açıp kapatma |
| `[` ve `]` | Sol ve sağ yan panelleri gizleyip gösterme |

## Erişim ve İletişim

Bu depoda yalnızca tanıtım içeriği ve vitrin görselleri yer alır. Platformu canlı olarak denemek için [autolabelstudio.com](https://autolabelstudio.com/) adresini ziyaret edebilir, iş birliği veya teknik sorularınız için GitHub profili üzerinden iletişime geçebilirsiniz. Tüm hakları saklıdır.

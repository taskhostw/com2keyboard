# 🧾 Barcode Reader (COM to Keyboard)

[English](#-english) · [Türkçe](#-türkçe)

---

## 🇬🇧 English

Windows desktop application that reads barcode data from a serial port (COM) and types it into the active window as keyboard input.

> **Note:** The application interface is in Turkish. Button labels are given in parentheses throughout this README.

### 📸 Screenshots

| Ready to connect | Connected, Enter mode ACTIVE |
| :---: | :---: |
| ![Disconnected state](screenshots/01-disconnected.png) | ![Connected state with received barcodes](screenshots/02-connected-enter-active.png) |

### ✨ Features

- 🔎 Auto-scan and list available COM ports
- ⚙️ Configurable baud rate (default `9600`)
- 🖥️ Real-time log output panel
- ⌨️ Sends incoming barcode text as keyboard input
- Enter mode:
  - **ACTIVE** (`AKTİF`): sends barcode text + Enter
  - **PASSIVE** (`PASİF`): sends only barcode text
- 🧩 System tray support
- ℹ️ One-time info message on first window close (minimize-to-tray behavior)
- Tray menu actions:
  - **Show** (`Göster`): restore main window
  - **Exit** (`Çıkış`): fully close application
- 🖱️ Double-click tray icon to restore window

### 🧱 Project Structure

```text
com2keyboard/
├─ COM2Keyboard.py
├─ requirements.txt
├─ LICENSE
└─ README.md
```

### 📌 Requirements

- Windows 10 / 11
- Python 3.10+
- A barcode scanner connected via COM/serial

### 🚀 Installation

**1. Clone the repository**

```bash
git clone https://github.com/taskhostw/com2keyboard.git
cd com2keyboard
```

**2. Create a virtual environment (recommended)**

```bash
python -m venv .venv
```

PowerShell activation:

```powershell
.\.venv\Scripts\Activate.ps1
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

### ▶️ Run

```bash
python COM2Keyboard.py
```

### 📦 Build a standalone `.exe` (optional)

```bash
pip install pyinstaller
pyinstaller --onefile --noconsole --name COM2Keyboard --collect-all customtkinter COM2Keyboard.py
```

The executable is created in the `dist/` folder.

> Unsigned executables that use keyboard hooks are sometimes flagged by antivirus software. If this happens, run the app from source instead.

### 🧭 Usage

1. Open the app.
2. Click **Port Scan** (`Port Tara`).
3. Select a COM port.
4. Set baud rate if needed (default: `9600`).
5. Click **Connect** (`Bağlan`).
6. Scan a barcode.
7. Toggle Enter mode (`Enter: AKTİF/PASİF`) as needed.

### 🧩 Tray Behavior

- Clicking the **System Tray** button (`Sistem Tepsisine Al`) hides the app to tray.
- Clicking window **X** does not exit; it minimizes to tray.
- On first close action, a one-time info dialog is shown.
- To fully exit, right-click tray icon and choose **Exit** (`Çıkış`).
- Double-click tray icon restores the window.

### 🛠️ Libraries

- [`pyserial`](https://pypi.org/project/pyserial/)
- [`keyboard`](https://pypi.org/project/keyboard/)
- [`customtkinter`](https://pypi.org/project/customtkinter/)
- [`pystray`](https://pypi.org/project/pystray/)
- [`Pillow`](https://pypi.org/project/pillow/)

### 🧪 Troubleshooting

**COM port not visible**

- Verify the scanner is connected
- Check Device Manager for COM number
- Click **Port Scan** again
- Try running as administrator

**Data is received but not typed**

- Make sure target window is focused
- Security software may block keyboard hooks
- Try running as administrator (needed when the target window is itself running as administrator)

**Tray icon not visible**

- Check hidden tray icons (`^` menu)
- Restart the app

### 📄 License

Released under the [MIT License](LICENSE).

---

## 🇹🇷 Türkçe

Windows üzerinde çalışan bu uygulama, seri porttan (COM) gelen barkod verilerini aktif pencereye klavye girdisi olarak yazar.

> **Not:** Uygulama arayüzü Türkçedir.

### 📸 Ekran Görüntüleri

| Bağlanmaya hazır | Bağlı, Enter modu AKTİF |
| :---: | :---: |
| ![Bağlantı yok](screenshots/01-disconnected.png) | ![Bağlı ve barkodlar alınmış](screenshots/02-connected-enter-active.png) |

### ✨ Özellikler

- 🔎 COM portlarını otomatik tarar ve listeler
- ⚙️ Baudrate değeri ayarlanabilir (varsayılan `9600`)
- 🖥️ Gerçek zamanlı log ekranı
- ⌨️ Gelen barkod verisini klavye olarak yazar
- Enter modu:
  - **AKTİF**: barkod metni + Enter
  - **PASİF**: yalnızca barkod metni
- 🧩 Sistem tepsisi desteği
- ℹ️ İlk kapatma denemesinde tek seferlik bilgilendirme
- Tepsi menüsü:
  - **Göster**: ana pencereyi geri açar
  - **Çıkış**: uygulamayı tamamen kapatır
- 🖱️ Tepsi ikonuna çift tıklayınca pencere açılır

### 🧱 Proje Yapısı

```text
com2keyboard/
├─ COM2Keyboard.py
├─ requirements.txt
├─ LICENSE
└─ README.md
```

### 📌 Gereksinimler

- Windows 10 / 11
- Python 3.10+
- COM/seri bağlantılı barkod okuyucu

### 🚀 Kurulum

**1. Depoyu klonla**

```bash
git clone https://github.com/taskhostw/com2keyboard.git
cd com2keyboard
```

**2. Sanal ortam oluştur (önerilir)**

```bash
python -m venv .venv
```

PowerShell aktivasyonu:

```powershell
.\.venv\Scripts\Activate.ps1
```

**3. Bağımlılıkları yükle**

```bash
pip install -r requirements.txt
```

### ▶️ Çalıştırma

```bash
python COM2Keyboard.py
```

### 📦 Tek dosyalık `.exe` oluşturma (isteğe bağlı)

```bash
pip install pyinstaller
pyinstaller --onefile --noconsole --name COM2Keyboard --collect-all customtkinter COM2Keyboard.py
```

Çıktı `dist/` klasöründe oluşur.

> İmzasız ve klavye hook'u kullanan exe dosyaları bazen antivirüs yazılımlarınca işaretlenebilir. Böyle bir durumda uygulamayı kaynak koddan çalıştır.

### 🧭 Kullanım

1. Uygulamayı aç.
2. **Port Tara** butonuna tıkla.
3. COM port seç.
4. Gerekirse baudrate gir (varsayılan: `9600`).
5. **Bağlan** butonuna tıkla.
6. Barkod okut.
7. İhtiyaca göre `Enter: AKTİF/PASİF` modunu değiştir.

### 🧩 Tepsi Davranışı

- **Sistem Tepsisine Al** ile pencere gizlenir.
- Pencere **X** ile kapanmaz, tepsiye alınır.
- İlk seferde tek seferlik bilgilendirme mesajı gösterilir.
- Tam kapatma için tepsi ikonuna sağ tıklayıp **Çıkış** seç.
- Tepsi ikonuna çift tıklayınca pencere geri açılır.

### 🛠️ Kütüphaneler

- [`pyserial`](https://pypi.org/project/pyserial/)
- [`keyboard`](https://pypi.org/project/keyboard/)
- [`customtkinter`](https://pypi.org/project/customtkinter/)
- [`pystray`](https://pypi.org/project/pystray/)
- [`Pillow`](https://pypi.org/project/pillow/)

### 🧪 Sorun Giderme

**COM port görünmüyor**

- Cihaz bağlantısını kontrol et
- Aygıt Yöneticisi’nden COM portunu doğrula
- **Port Tara** butonuna tekrar tıkla
- Gerekirse yönetici olarak çalıştır

**Veri geliyor ama yazmıyor**

- Hedef pencerenin aktif olduğundan emin ol
- Güvenlik yazılımı keyboard hook’u engelliyor olabilir
- Yönetici olarak çalıştırmayı dene (hedef pencere yönetici olarak çalışıyorsa gereklidir)

**Tepsi ikonu görünmüyor**

- Gizli ikonlar menüsünü (`^`) kontrol et
- Uygulamayı yeniden başlat

### 📄 Lisans

[MIT Lisansı](LICENSE) ile yayımlanmıştır.

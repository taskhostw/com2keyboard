# COM2Keyboard

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platform: Windows](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-lightgrey)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)

[English](README.md) | Türkçe

COM2Keyboard, seri (COM) portu üzerinden çalışan bir barkod okuyucudan gelen veriyi okur ve aktif pencereye klavye girdisi olarak yazar. Eski RS-232 ve USB-seri okuyucuların, metin kabul eden herhangi bir uygulamayla ek bir entegrasyon gerekmeden çalışmasını sağlar.

<p align="center">
  <img src="screenshots/02-connected-enter-active.png" alt="COM2Keyboard ana penceresi: bağlı, alınan barkodlar günlükte görünüyor" width="480">
</p>

## Özellikler

- Kullanılabilir COM portlarını listeler, varsayılan olarak ilkini seçer
- Ayarlanabilir baudrate (varsayılan 9600; 8 veri biti, eşlik biti yok, 1 durdurma biti)
- Her barkoddan sonra isteğe bağlı Enter tuşu
- Alınan verinin canlı günlüğü
- Sistem tepsisinde çalışır; tepsi simgesi bağlantı durumunu gösterir (kırmızı: bağlı değil, yeşil: bağlı)

## Gereksinimler

- Windows 10 veya 11
- Python 3.10 veya üzeri
- COM portu olarak görünen bir barkod okuyucu

## Kurulum

```powershell
git clone https://github.com/taskhostw/com2keyboard.git
cd com2keyboard
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Kullanım

```powershell
python COM2Keyboard.py
```

1. **Port Tara**'ya tıklayın ve okuyucunun COM portunu seçin.
2. Baudrate varsayılan 9600'dan farklıysa girin.
3. **Bağlan**'a tıklayın.
4. Girdinin yazılacağı pencereyi aktif hâle getirin ve barkodu okutun.

**Enter** düğmesi satır sonu davranışını değiştirir:

| Durum | Davranış |
| --- | --- |
| `Enter: PASİF` (kapalı, kırmızı) | Yalnızca barkodu yazar |
| `Enter: AKTİF` (açık, yeşil) | Barkodu yazar, ardından Enter'a basar |

### Sistem tepsisi

Pencereyi **X** ile kapatmak veya **Sistem Tepsisine Al**'a tıklamak uygulamayı kapatmaz, sistem tepsisine gizler. Pencereyi geri açmak için tepsi simgesine çift tıklayın veya **Göster**'i seçin. Uygulamadan çıkmak için tepsi menüsünden **Çıkış**'ı seçin.

## Çalıştırılabilir dosya oluşturma

[PyInstaller](https://pyinstaller.org) ile tek dosyalık bir exe oluşturmak için:

```powershell
pip install pyinstaller
pyinstaller --onefile --noconsole --name COM2Keyboard --collect-all customtkinter COM2Keyboard.py
```

Çıktı `dist\COM2Keyboard.exe` olarak oluşur. Klavye hook'u kuran imzasız exe dosyaları bazen antivirüs yazılımlarınca işaretlenir; böyle bir durumda uygulamayı kaynak koddan çalıştırın.

## Sorun giderme

**COM portu listede yok.** Okuyucunun bağlı olduğunu ve Aygıt Yöneticisi'nde bir COM portu olarak göründüğünü kontrol edin, ardından **Port Tara**'ya tekrar tıklayın.

**Veri günlükte görünüyor ama yazılmıyor.** Hedef pencerenin aktif olduğundan emin olun. Hedef uygulama yönetici olarak çalışıyorsa COM2Keyboard'u da yönetici olarak çalıştırın. Güvenlik yazılımları da klavye hook'unu engelleyebilir.

**Tepsi simgesi görünmüyor.** Görev çubuğundaki gizli simgeler menüsüne bakın veya uygulamayı yeniden başlatın.

## Bağımlılıklar

[pyserial](https://pypi.org/project/pyserial/), [keyboard](https://pypi.org/project/keyboard/), [customtkinter](https://pypi.org/project/customtkinter/), [pystray](https://pypi.org/project/pystray/) ve [Pillow](https://pypi.org/project/pillow/).

## Lisans

[MIT Lisansı](LICENSE) ile yayımlanmıştır.

## Yazar

**Behçet Akbulut**, yapay zekâ ve full-stack yazılım geliştirici.

- Proje sayfası: [behcet.tr/projeler/com2keyboard](https://behcet.tr/projeler/com2keyboard)
- Web sitesi: [behcet.tr](https://behcet.tr)
- LinkedIn: [linkedin.com/in/behcet-akbulut](https://www.linkedin.com/in/behcet-akbulut)
- GitHub: [github.com/taskhostw](https://github.com/taskhostw)

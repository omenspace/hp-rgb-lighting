# HP RGB Lighting Driver Documentation Hub / Sürücü Dökümantasyon Merkezi

Welcome to the official developer and user documentation for the `hp-rgb-lighting` Linux companion driver. This driver provides a dedicated interface to control the RGB keyboard backlights on HP Omen and Victus laptops via WMI without interfering with the main `hp-wmi` driver.

HP Omen ve Victus dizüstü bilgisayarların RGB klavye arka aydınlatmasını kontrol etmek amacıyla WMI protokolünü kullanan `hp-rgb-lighting` yardımcı Linux sürücüsünün resmi geliştirici ve kullanıcı dökümantasyon merkezine hoş geldiniz.

---

## 🌐 Select Language / Dil Seçin

Please choose your preferred language to read the highly-detailed technical documentation:

Lütfen son derece detaylı hazırlanmış teknik dökümantasyonu okumak için tercih ettiğiniz dili seçin:

*   **[Türkçe (Turkish)](docs/documentation_tr.md)** - Detaylı Türkçe Sürücü Dökümantasyonu
*   **[English (English)](docs/documentation_en.md)** - Detailed English Driver Documentation
*   **[简体中文 (Simplified Chinese)](docs/documentation_zh.md)** - 简体中文 详细驱动程序文档
*   **[Español (Spanish)](docs/documentation_es.md)** - Documentación Detallada del Controlador en Español
*   **[Français (French)](docs/documentation_fr.md)** - Documentation Détaillée du Pilote en Français
*   **[Deutsch (German)](docs/documentation_de.md)** - Detaillierte Treiberdokumentation auf Deutsch

---

## 🛠️ Quick Status Overview / Hızlı Durum Özeti

The `hp-rgb-lighting` driver establishes a platform device and exposes a clean interface under the Linux sysfs virtual file system:

`hp-rgb-lighting` sürücüsü, bir platform aygıtı oluşturarak Linux sysfs sanal dosya sistemi altında temiz bir kontrol arayüzü sunar:

| Path / Yol | Access / Erişim | Description / Açıklama | Values / Değerler |
| :--- | :--- | :--- | :--- |
| `/sys/class/leds/hp::kbd_zoned_backlight-*` | Read / Write | Multicolor 4-zone RGB (`left`, `center`, `right`, `wasd`) | `R G B` (`multi_intensity`) + `0–255` (`brightness`) |
| `/sys/class/leds/hp::kbd_backlight` | Read / Write | Single-zone RGB keyboard backlight | `R G B` (`multi_intensity`) + `0–255` (`brightness`) |
| `/sys/class/leds/hp::lightbar-{0..3}` | Read / Write | Chassis lightbar zones | `R G B` (`multi_intensity`) + `0–255` (`brightness`) |
| `/sys/class/leds/omen::kbd_backlight` | Read / Write | Desktop brightness slider sync | `0–100` |
| `/sys/devices/platform/hp-rgb-lighting/win_lock` | Read / Write | Gaming Key (Win Lock) / Oyun Tuşu | `1` (Locked/Kilitli), `0` (Unlocked/Açık) |

*Note: Legacy `zone0`–`zone7` sysfs attributes were replaced by standard Linux `led-class-multicolor` LEDs in v2.8.2 (`omenspace/hp-rgb-lighting`). The older documentation files under `docs/` cover historical sysfs usage.*

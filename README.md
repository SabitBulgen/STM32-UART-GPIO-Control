# STM32 UART ile Çoklu GPIO Kontrol Sistemi

Bu proje, bir host bilgisayar üzerinden asenkron seri haberleşme (UART) protokolü kullanılarak STM32 mikrodenetleyicisi üzerindeki birden fazla donanım pininin (GPIO) gerçek zamanlı ve bağımsız olarak kontrol edilmesi amacıyla geliştirilmiştir.

## Donanım ve Sistem Mimarisi
* **Mikrodenetleyici:** STM32F401CCU6 (ARM Cortex-M4)
* **Haberleşme Arayüzü:** USART2 (Asenkron, 115200 Baud Rate, 8-bit, 1 Stop Bit)
* **Giriş/Çıkış Birimleri:** PA5 ve PA6 pinleri (GPIO_Output)
* **Geliştirme Ortamı:** STM32CubeIDE (v2.1.1) ve HAL Kütüphanesi

## Algoritma ve Çalışma Mantığı
Sistem, `HAL_UART_Receive` fonksiyonu ile terminalden gelen kesintisiz 2 Byte (karakter) uzunluğundaki mesaj setlerini `rx_buffer` dizisine alarak çalışır. Gelen setin ilk karakteri PA5 pinini, ikinci karakteri ise PA6 pinini kontrol eden eşzamanlı `switch-case` yapılarını tetikler.

**Kontrol Komutları (Karakter Setleri):**
* `'0'` -> İlgili GPIO pinini Lojik 0 (RESET) seviyesine çeker.
* `'1'` -> İlgili GPIO pinini Lojik 1 (SET) seviyesine çeker.
* `'2'` -> İlgili GPIO pininin durumunu tersler (TOGGLE).

*Örnek Kullanım:* Terminalden `10` gönderildiğinde; PA5 pini HIGH (3.3V) olurken, eşzamanlı olarak PA6 pini LOW (0V) seviyesine çekilmektedir. Proje "0 Error, 0 Warning" çıktısı ile donanıma gömülmeye hazır statüdedir.

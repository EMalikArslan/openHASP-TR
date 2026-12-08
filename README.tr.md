# openHASP: dokunmatik ekrandan akıllı ev paneli (Türkçe uyarlama)

openHASP, ESP32 tabanlı dokunmatik ekranları MQTT üzerinden yönetilen bir akıllı ev paneline çeviren açık kaynak bir yazılımdır. Düğmeleri, kaydırıcıları ve sayfaları kendiniz tanımlarsınız; panel ev otomasyon sisteminizle (örneğin Home Assistant ya da openHAB) MQTT üzerinden haberleşir. Ekran, [LVGL](https://github.com/lvgl/lvgl) grafik kitaplığıyla doğrudan mikrodenetleyicide çizilir; ayrı bir Nextion ekran gerekmez.

Bu depo, [HASwitchPlate/openHASP](https://github.com/HASwitchPlate/openHASP) projesinin çatalıdır. Cihazın arayüz metinleri (web ayar sayfaları ve ekrandaki kurulum yazıları) Türkçeye çevrildi; yazılımın çalışma biçimine dokunulmadı. Özgün proje MIT lisanslıdır; lisans ve yazar bilgisi aynen korunmuştur ([LICENSE](LICENSE)). Özgün belgeler (İngilizce): [openhasp.com](https://www.openhasp.com/).

Yapmak için gerekenler:

- openHASP'ın desteklediği dokunmatik bir ESP32 ekran. Bu depo, **ESP32-2432S028R** kartı için Türkçe derleme üretir (2,8 inç, 320×240, dirençli dokunmatik; "Cheap Yellow Display" adıyla da bilinir).
- USB veri kablosu ve bir bilgisayar
- Evde çalışan bir MQTT sunucusu (broker)

Kart USB'den 5 V ile beslenir, şebeke gerilimi taşımaz. Panelin yöneteceği priz, röle gibi şebeke gerilimli cihazların bağlantısı bu belgenin kapsamı dışındadır; o işi ehil birine bırakın.

## Bu uyarlamada ne değişti?

Çatal, özgün projenin 13 Kasım 2026 tarihli `c4fb5a7` durumundan (sürüm 0.7.2) alındı. Değişikliklerin hepsi 8 Aralık 2026 tarihlidir.

| Ne | Durum |
| --- | --- |
| Arayüz dili | Yeni dil dosyası `src/lang/tr_TR.h`: özgün `en_US.h` dosyasındaki 209 metnin tamamı Türkçe. Derlemede `-D HASP_LANGUAGE=tr_TR` ile seçilir. |
| Ayar şablonu | `include/user_config_override-template.h` dosyasına Türkçe seçeneği satırı eklendi (yorum satırı olarak). |
| Derleme | Yazılımı Türkçe arayüzle derleyen bir GitHub Actions iş akışı eklendi (`turkce-derleme.yml`). Özgün projenin iş akışları bu çatalda kapalıdır. |
| Belge | Bu dosya (`README.tr.md`) |
| Varsayılan dil | Değişmedi: bayrak verilmezse yazılım özgün projedeki gibi İngilizce derlenir. |
| Ekran sürme, dokunmatik, MQTT ve ağ kodu | Değişmedi |
| Seri port günlükleri | Günlük iletilerinin dil dosyasından gelenleri Türkçe; kodun içinde sabit yazılmış olanlar İngilizce kaldı. |

Türkçeye özgü harfler (ç, ğ, ı, İ, ö, ş, ü) özgün yazılımın yerleşik yazı tiplerinde bulunduğu için ek yazı tipi gerekmedi.

Özgün projede çeviriler Crowdin üzerinden yürütülüyor ve özgün depoda Türkçe dil dosyası yok. Bu dosya oraya aktarılabilecek biçimde, özgün dosyayla aynı sırada ve aynı adlarla yazıldı.

### Sınama durumu

Bilgisayarda yapılan denetimler:

- `tr_TR.h`, `en_US.h` ile karşılaştırıldı: aynı 209 tanım, aynı sırada; biçim belirteçleri (`%s`, `%d` gibi) birebir aynı.
- Bütün harfler yerleşik yazı tipinin kapsadığı aralıkta.

Derleme: yazılım GitHub Actions üzerinde ESP32-2432S028R kartının dört türü için Türkçe arayüzle derlendi ve Türkçe metinlerin derlenen dosyaların içinde bulunduğu doğrulandı. Güncel sonuç deponun [Actions sekmesindedir](https://github.com/EMalikArslan/openHASP-TR/actions/workflows/turkce-derleme.yml).

**Gerçek kartta henüz denenmedi.** Denerseniz sonucu [sorun kaydı](https://github.com/EMalikArslan/openHASP-TR/issues) olarak yazmanız çok işe yarar.

## Kurulum

### A yolu: hazır Türkçe derlemeyi yükle

1. [Türkçe derleme](https://github.com/EMalikArslan/openHASP-TR/actions/workflows/turkce-derleme.yml) sayfasında en son başarılı koşuyu açın, alttaki `openHASP-TR-esp32-2432s028r` paketini indirin. İndirmek için GitHub hesabıyla giriş yapmış olmanız gerekir; paketler bir süre sonra silinir, silinmişse B yolunu kullanın.
2. Paketten kartınıza uyan dosyayı seçin. Dört tür, ekran sürücüsüne göre ayrılır:

   | Dosya adı başlangıcı | Ekran sürücüsü |
   | --- | --- |
   | `esp32-2432s028r_` | ILI9341 |
   | `esp32-2432s028r_v2_` | ILI9341 (ikinci sürüm kart) |
   | `esp32-2432s028r-st7789_` | ST7789 |
   | `esp32-2432s028r-ili9342_` | ILI9342 |

   Kartınızın hangisi olduğunu bilmiyorsanız ilkinden başlayın; görüntü ters, aynalı ya da renkleri bozuksa bir sonrakini deneyin. Yanlış dosya karta zarar vermez, yeniden yükleyebilirsiniz.
3. İlk yüklemede adında `full` geçen dosya, seri porttan `0x0` adresine yazılır. Bu dosya önyükleyiciyi ve bölüm tablosunu da içerir:

   ```sh
   esptool.py --port COM1 erase_flash
   esptool.py --port COM1 --baud 921600 write_flash 0x0 esp32-2432s028r_full_4MB_v0.7.2_<kod>.bin
   ```

   `COM1` yerine kendi portunuzu yazın (Linux'ta çoğunlukla `/dev/ttyUSB0`). Sonda hata alırsanız hızı düşürün, örneğin `460800`.
4. Sonraki güncellemelerde adında `ota` geçen dosya, cihazın web arayüzünden yüklenir.

Özgün (İngilizce) yazılımı denemek isterseniz Chrome ya da Edge ile [install.openhasp.com](https://install.openhasp.com) adresinden doğrudan tarayıcıdan yükleyebilirsiniz.

### B yolu: kendin derle

```sh
git clone --recursive https://github.com/EMalikArslan/openHASP-TR
cd openHASP-TR
pip install platformio dulwich
cp platformio_override-template.ini platformio_override.ini
```

`platformio_override.ini` dosyasında `user_setups/esp32/*.ini` satırının başındaki `;` işaretini kaldırın, sonra:

```sh
PLATFORMIO_BUILD_FLAGS="-D HASP_LANGUAGE=tr_TR" pio run -e esp32-2432s028r_4MB
```

Dosyalar `build_output/firmware/` klasöründe oluşur. Başka bir kart için `-e` değerini değiştirin; ortam adları `user_setups/esp32/` altındaki dosyalardadır. `--recursive` unutulduysa: `git submodule update --init --recursive`.

## İlk açılış

Kayıtlı Wi-Fi ayarı yoksa cihaz geçici bir erişim noktası açar; ekranda bir QR kod ile geçici ağ adı ve parolası görünür. İki yol var:

- **Ekrandan:** ekrana dokunun, dokunmatik ayarı için gösterilen dört köşeye sırayla basın, ekran klavyesiyle evinizdeki ağın adını ve parolasını girin, sağ alttaki onay düğmesiyle kaydedin.
- **Telefondan ya da bilgisayardan:** QR kodu okutarak geçici ağa bağlanın. Tarayıcı kendiliğinden `http://192.168.4.1` adresini açar; ağ adını ve parolayı yazıp kaydedin.

Cihaz yeniden başlar ve ev ağınıza bağlanır. Bundan sonra web arayüzüne cihazın ağdaki adresinden girilir; MQTT sunucusu bilgileri oradan yazılır.

## Sayfaları tasarlamak

Ekranda ne görüneceği, cihazın dosya sistemindeki `/pages.jsonl` dosyasıyla belirlenir. Dosyada her satır tek bir JSON nesnesidir; bir satır bir nesneyi (düğme, yazı, kaydırıcı) tanımlar. Dosya web arayüzünden yüklenir.

```json
{"page":1,"id":1,"obj":"btn","x":20,"y":20,"w":200,"h":80,"text":"Salon"}
```

Dikkat: satırlar virgülle değil satır sonuyla ayrılır ve bozuk bir satırdan sonrası işlenmez. Nesne eksikse günlükte en son işlenen satıra bakın; hata çoğunlukla bir sonraki satırdadır.

Nesne türleri ve özellikleri için özgün belgeler: [openhasp.com](https://www.openhasp.com/).

## Katkı

Çeviri düzeltmeleri ve cihazda deneme sonuçları için [sorun kaydı](https://github.com/EMalikArslan/openHASP-TR/issues) açabilirsiniz. Yazılımın kendisiyle ilgili hatalar özgün projeye aittir: [HASwitchPlate/openHASP](https://github.com/HASwitchPlate/openHASP).

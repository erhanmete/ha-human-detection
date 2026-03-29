# HA Human Detection – AI Destekli Insan Tespiti

[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.x%2B-blue?logo=home-assistant)](https://www.home-assistant.io/) [![Google AI](https://img.shields.io/badge/Google%20AI-Gemini-orange)](https://ai.google.dev/) [![Python](https://img.shields.io/badge/Python-3.9%2B-yellow?logo=python)](https://python.org) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Home Assistant icin yapay zeka destekli insan tespit otomasyonu. Kapi kamerasindan snapshot alir, **Google Gemini AI** ile resimde insan olup olmadigini analiz eder. Insan tespit edilirse koordinatlari alir, Python ile kirmizi **bounding box** cizer ve cerceveli goruntuyu mobil bildirim olarak gonderir.

---

## Ozellikler

- **AI tabanli insan tespiti** – Google Gemini ile kamera goruntusunde insan arama
- - **Otomatik bounding box** – Tespit edilen her insanin etrafina kirmizi cerceve cizimi
  - - **Mobil bildirim** – Cerceveli goruntu ile anlik bildirim (HA Companion App)
    - - **Hareket tetiklemeli** – Kapi motion sensoru tetiklendiginde otomatik calisir
      - - **Coklu kisi destegi** – Birden fazla kisii ayni anda tespit eder ve etiketler
       
        - ---

        ## On Gereksinimler

        | Gereksinim | Aciklama |
        |---|---|
        | Home Assistant | 2024.x veya uzeri |
        | Google AI Task entegrasyonu | `ai_task.google_ai_task` (Gemini API) |
        | Kamera entegrasyonu | Snapshot alabilen bir kamera |
        | Motion sensoru | `binary_sensor` turunde hareket sensoru |
        | Python 3 + Pillow | `pip3 install Pillow` |
        | HA Companion App | Mobil bildirim icin |
        | Studio Code Server | HA add-on – dosya duzenleme icin |

        ---

        ## Dosya Yapisi

        ```
        /config/
        ├── python_scripts/
        │   └── insan_cerceve.py       # Bounding box cizme scripti
        ├── configuration.yaml         # shell_command tanimi eklenmeli
        └── automations.yaml           # Otomasyon buraya eklenir

        /media/anlik/
        ├── home-door-human.jpg        # Ham kamera snapshot
        └── home-door-human-boxed.jpg  # Cerceveli cikti goruntusu
        ```

        ---

        ## Kurulum

        ### 1. Python scriptini kopyala

        ```bash
        mkdir -p /config/python_scripts
        # insan_cerceve.py dosyasini bu klasore kopyala
        ```

        ### 2. Pillow kutuphanesini kur

        Studio Code Server terminalinden:

        ```bash
        pip3 install Pillow
        ```

        ### 3. configuration.yaml'a shell_command ekle

        ```yaml
        shell_command:
          insan_cerceve: python3 /config/python_scripts/insan_cerceve.py '{{ koordinatlar }}'
        ```

        ### 4. Media dizinini olustur

        ```bash
        mkdir -p /media/anlik
        ```

        ### 5. Otomasyonu ice aktar

        `automation.yaml` icerigini YAML modunda yapistir. Su degerleri kendi kurulumunuza gore degistirin:

        | Deger | Aciklama |
        |---|---|
        | `binary_sensor.home_door_motion_alarm` | Kendi motion sorensorunuz |
        | `camera.home_door_sub` | Kendi kameraniz |
        | `notify.mobile_app_emutel` | Kendi bildirim servisiniz |

        ### 6. HA'yi yeniden baslat

        Gelistirici Araclari → YAML'i Yeniden Yukle → Yeniden Baslat

        ---

        ## Otomasyon Akisi

        ```
        Hareket Sensoru Tetiklenir
                |
                v
        [Kamera Snapshot Al]  -->  /media/anlik/home-door-human.jpg
                |
                v
        [10 Saniye Bekle]
                |
                v
        [AI Task #1 - Google Gemini]
            "Resimde insan var mi?"
            --> cevapinsan_text = "true" / "false"
                |
                |-- "false" --> [Islem Yok]
                |
                `-- "true"  -->
                                |
                                v
                         [AI Task #2 - Google Gemini]
                             "Bounding box koordinatlarini JSON ver"
                             --> koordinat_text = {"persons": [...]}
                                |
                                v
                         [Shell Command - insan_cerceve.py]
                             --> home-door-human-boxed.jpg olusturulur
                                |
                                v
                         [3 Saniye Bekle]
                                |
                                v
                         [Mobil Bildirim Gonder]
                             "Kapida insan tespit edildi!"
                             + cerceveli goruntu eki
        ```

        ---

        ## AI Task Talimatlari

        ### AI Task #1 – Insan Tespiti

        ```
        Eger goruntude insan varsa cevap olarak sadece true yaz.
        Eger insan yok ise cevap olarak sadece false yaz.
        ```

        ### AI Task #2 – Koordinat Tespiti

        ```
        Bu resimde insan(lar) tespit et. Her insan icin yuzde cinsinden
        bounding box koordinatlarini JSON formatinda ver. Sadece su formatta
        cevap ver, baska hicbir sey yazma:
        {"persons": [{"x_min": 10, "y_min": 5, "x_max": 40, "y_max": 80}]}
        x_min, y_min, x_max, y_max degerleri 0-100 arasinda yuzde olmali.
        ```

        ---

        ## Python Script Aciklamasi

        `insan_cerceve.py` su adimlari gerceklestirir:

        1. **JSON koordinatlari okur** – `{"persons": [{"x_min": 10, "y_min": 5, "x_max": 40, "y_max": 80}]}`
        2. 2. **Yuzde → piksel donusumu** – Koordinatlar orijinal resim boyutuna gore hesaplanir
           3. 3. **Kirmizi cerceve cizer** – Her kisi icin 4px kalinliginda kirmizi dikdortgen
              4. 4. **Etiket ekler** – "INSAN 1", "INSAN 2" etiketi
                 5. 5. **Kayit eder** – Cikti olarak `home-door-human-boxed.jpg` uretir
                   
                    6. ### Beklenen Koordinat Formati
                   
                    7. ```json
                       {
                         "persons": [
                           {"x_min": 20, "y_min": 10, "x_max": 45, "y_max": 85},
                           {"x_min": 55, "y_min": 15, "x_max": 75, "y_max": 90}
                         ]
                       }
                       ```

                       > Tum degerler **0-100 arasi yuzde** cinsinden olmalidir.
                       >
                       > ---
                       >
                       > ## Sorun Giderme
                       >
                       > | Sorun | Cozum |
                       > |---|---|
                       > | `shell_command` bulunamiyor | HA yeniden baslat, `configuration.yaml` kontrol et |
                       > | `Pillow ImportError` | `pip3 install Pillow` calistir |
                       > | Bildirimde cercevesiz resim | AI Task #2 talimatini netlestir |
                       > | JSON parse hatasi | Gemini'nin tam JSON dondurdugundan emin ol |
                       > | Resim dosyasi bulunamiyor | `/media/anlik/` dizininin mevcut oldugunu kontrol et |
                       >
                       > ---
                       >
                       > ## Katki
                       >
                       > Pull request ve issue acabilirsiniz. Gelistirme onerileri:
                       >
                       > - [ ] Farkli kamera entegrasyonlari destegi
                       > - [ ] - [ ] Telegram/Discord bildirim secenekleri
                       > - [ ] - [ ] Tespit sayisina gore farkli uyari seviyeleri
                       > - [ ] - [ ] Yuz tanima ile bilinen kisileri atlama
                       >
                       > - [ ] ---
                       >
                       > - [ ] ## Lisans
                       >
                       > - [ ] MIT License – bkz. [LICENSE](LICENSE)
                       >
                       > - [ ] ---
                       >
                       > - [ ] *Made with love for the Home Assistant community*

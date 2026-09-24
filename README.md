# DeskFinder
### Tr
DeskFinder, kütüphane veya çalışma alanlarındaki masaların doluluk durumunu gerçek zamanlı olarak izlemek için geliştirilmiş bir görüntü işleme projesidir.
### En
DeskFinder is a computer vision project developed to monitor the real-time occupancy status of desks in libraries or study areas.

---
<img width="826" height="558" alt="Ekran Resmi 2025-10-30 14 55 24" src="https://github.com/user-attachments/assets/04edf085-03c0-46c2-80ac-79abe2afac2f" />
<img width="826" height="558" alt="Ekran Resmi 2025-10-30 14 54 19" src="https://github.com/user-attachments/assets/4f6fb110-dded-4c81-b257-d486ec9de3ad" />
<img width="826" height="558" alt="Ekran Resmi 2025-10-30 14 53 56" src="https://github.com/user-attachments/assets/711c221f-439a-4848-a3d7-d94ebb15170f" />
---

## Geliştirilme Amacı
Bu proje, öğrencilerin veya kullanıcıların bir çalışma alanına girmeden önce hangi masaların boş olduğunu anında görmelerini sağlamayı amaçlar. Amacı, kütüphane girişlerine yerleştirilecek bir panel aracılığıyla boş masa aramakla kaybedilen zamanı en aza indirmektir.

Sistem, masaları izleyen bir kamera akışını kullanır. Bir masa üzerinde kitap, laptop, çanta veya bir kişi gibi nesneler algılandığında, o masa "DOLU" olarak işaretlenir. Aksi takdirde "BOŞ" olarak kabul edilir.

## Project Goal
This project aims to allow students or users to instantly see which desks are available before entering a study area. Its purpose is to minimize the time wasted searching for an empty desk by providing a display panel at the library entrance.

The system uses a camera feed monitoring the desks. When objects such as a book, laptop, backpack, or a person are detected on a desk, that desk is marked as "OCCUPIED". Otherwise, it is considered "AVAILABLE".


## Özellikler
- Gerçek zamanlı doluluk tespiti.

- Yüksek doğruluklu nesne tespiti için YOLO (Ultralytics) modeli.

- Harici config.json dosyası ile kalıcı masa alanı (ROI) yapılandırması.

- İnteraktif "Düzenleme Modu": Çalışma sırasında klavye tuşları ile masa alanlarını yeniden çizme.

- Ayarlanabilir güven eşiği (confidence threshold).

- Sadece masa alanları içindeki nesneleri işaretleyerek temiz bir arayüz sunar.

## Features
- Real-time occupancy detection.

- YOLO (Ultralytics) model for high-accuracy object detection.

- Persistent desk area (ROI) configuration via an external config.json file.

- Interactive "Edit Mode": Redraw desk areas on the fly using keyboard shortcuts.

Adjustable confidence threshold.

Provides a clean interface by only highlighting objects found within the defined desk areas.


## Kullanılan Teknolojiler (Technologies Used)

* **Python 3**
* **OpenCV:** Görüntü işleme, kamera akışı ve arayüz için. (For image processing, camera feed, and UI).
* **Ultralytics YOLO:** Nesne tespiti modeli için. (For the object detection model).
* **Numpy:** Koordinat işlemleri için. (For coordinate manipulation).
* **JSON:** Yapılandırma ve ayarların saklanması için. (For storing configuration and settings).


## Kurulum (Installation)
Bu depoyu klonlayın (Clone this repository):

```bash
    git clone https://github.com/Yukseltt/DeskFinder
    cd DeskFinder
```

Gerekli Python kütüphanelerini kurun (Install necessary Python libraries):

```bash
    pip install ultralytics opencv-python numpy
```

## Kullanım (Usage)

```bash
python main.py
```

Varsayılan olarak `cv2.VideoCapture(0)` ile bilgisayarın kamerasını kullanır; farklı bir kaynak
için `main.py` içindeki bu satırı bir video dosyası yolu veya RTSP adresiyle değiştirin.

By default it reads from the local camera via `cv2.VideoCapture(0)`; change that line in
`main.py` to a video file path or RTSP URL for a different source.

### Masa alanlarını ayarlama (Configuring desk areas)

Masa alanları `config.json` içinde, her masa için dört köşe koordinatı olarak tutulur:

```json
{
  "Masa_1/Desk_1": [[166, 498], [395, 671], [859, 502], [615, 387]],
  "Masa_2/Desk_2": [[648, 384], [869, 485], [1104, 398], [904, 328]]
}
```

Dosya yoksa program varsayılan koordinatlarla yeni bir `config.json` oluşturur. Kendi
kameranız için koordinatları görüntüdeki masa köşelerine göre güncelleyin.

The desk areas live in `config.json` as four corner points per desk. If the file is missing,
the program creates one with default coordinates — update them to match your camera view.

### Ayarlar (Settings)

| Değişken | Varsayılan | Açıklama |
|---|---|---|
| `CONF_THRESHOLD` | 0.40 | YOLO tespit güven eşiği (detection confidence threshold) |
| `CONFIG_FILE` | `config.json` | Masa alanı yapılandırma dosyası (desk ROI configuration file) |

## Model ağırlığı (Model weights)

`main.py`, `YOLO("yolo11s.pt")` çağrısıyla modeli yükler. Ağırlık dosyası yoksa **Ultralytics
otomatik olarak indirir**, bu yüzden depoda tutulmaz.

`main.py` loads the model via `YOLO("yolo11s.pt")`. If the weight file is missing, **Ultralytics
downloads it automatically**, so it is not kept in this repository.

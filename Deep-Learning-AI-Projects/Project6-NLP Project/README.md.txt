# Object Detection (OpenCV + YOLO)

## Problem
Görüntü üzerinde nesneleri tespit etmek ve kutu içine almak (bounding box)  

## Dataset
- Hazır dataset veya webcam görüntüleri  
- YOLO önceden eğitilmiş model kullanıldı  
- Nesneler sınıflara ayrılmış (COCO dataset 80 sınıf)  

## Model
- YOLOv5 / YOLOv8 (pretrained)
- Sıfırdan eğitim yok, sadece inference (tahmin)  
- Model input: 640x640 veya 416x416  
- Output: Bounding box, sınıf, confidence score  

## Implementation
- OpenCV ile görüntüleri al ve göster  
- YOLO ile tahmin yap → kutu çiz  
- Kod kısa ve hızlı, gerçek zamanlı çalışabilir  

## Sonuç
- Nesneler resimde kutu içine alındı  
- Basit ve hızlı object detection uygulaması  

## Örnek Görseller
- images klasörüne ekle ve link ver
- Kutular ve tahmin edilen nesneleri göster
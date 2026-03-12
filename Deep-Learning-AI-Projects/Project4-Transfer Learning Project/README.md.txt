# CIFAR10 Image Classifier (CNN)

## Problem
Renkli 32x32 resimlerden oluşan CIFAR10 datasetindeki 10 sınıfı (Uçak, Araba, Kuş, Kedi, Geyik, Köpek, Kurbağa, At, Gemi, Kamyon) tanıyacak bir CNN modeli geliştirmek.

## Dataset
- CIFAR10 dataset
- 60.000 renkli resim, boyut: 32x32x3
- 10 sınıf: Uçak, Araba, Kuş, Kedi, Geyik, Köpek, Kurbağa, At, Gemi, Kamyon
- 50.000 eğitim, 10.000 test resmi
- DataLoader kullanılarak batch halinde modele verildi
- Normalization: (0.5,0.5,0.5), (0.5,0.5,0.5) → RGB kanallarını -1 ile 1 arası ölçekledik

## Model
CNN (Convolutional Neural Network):
- Conv1 → 3 kanaldan 32 filtre
- Conv2 → 32 → 64 filtre
- Conv3 → 64 → 128 filtre
- ReLU aktivasyonu
- MaxPooling her conv sonrası
- Fully Connected → 128*4*4 → 256 → 10 sınıf

## Training
- Loss: CrossEntropyLoss
- Optimizer: Adam
- Epochs: 5
- Batch size: 64
- GPU kullanımı (cuda) ile hızlandırıldı

## Sonuç
- Test Accuracy: ~75% (basit CNN ile)
- Model tüm pipeline’ı öğrendi:
  - Dataset ve DataLoader kullanımı
  - CNN mimarisi
  - Training loop, backpropagation
  - Evaluation ve accuracy hesaplama
- Görselleştirme: Tahmin edilen ve gerçek sınıfları matplotlib ile gösterdik

## Accuracy
- Yaklaşık %75 test doğruluğu
- Daha derin CNN veya Data Augmentation ekleyerek artırılabilir

## Örnek Görseller
Klasöre yüklendi.
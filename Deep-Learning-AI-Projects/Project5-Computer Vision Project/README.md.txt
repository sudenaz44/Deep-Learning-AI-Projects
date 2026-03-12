# Cats vs Dogs Classifier (Transfer Learning with ResNet)

## Problem
Kedi ve köpek resimlerini ayırt edebilen bir model geliştirmek.  
- Gerçek dünya görüntüleri (Kaggle dataset) kullanıldı.  
- Binary classification: Kedi vs Köpek  

## Dataset
- Kaggle “Dogs vs Cats” dataset
- 25.000 eğitim, 12.500 test resmi  
- Boyutlar farklı → tüm resimler 224x224’e resize edildi (ResNet input standardı)
- DataLoader ile batch halinde verildi  
- Data Augmentation: Random horizontal flip, rotation vb. ile çeşitlendirme  

## Model
- Pretrained ResNet (ör. ResNet18) kullanıldı
- Fully connected katman sonu → 2 sınıf (Kedi/Köpek)
- Transfer Learning:
  - Önceden öğrenilmiş ağırlıklar kullanıldı  
  - Son katman yeniden eğitildi  

## Training
- Loss: CrossEntropyLoss  
- Optimizer: Adam  
- Epochs: 5-10  
- Batch size: 32-64  
- GPU kullanıldı (cuda)

## Sonuç
- Model yüksek doğrulukla Kedi/Köpek ayırt edebiliyor  
- Transfer learning sayesinde **daha az veri ile yüksek performans**  

## Accuracy
- Test doğruluğu: ~95%+ (önceden eğitilmiş ResNet sayesinde)  

## Örnek Görseller
- images klasörüne ekle ve link ver
- Tahmin edilen ve gerçek sınıfları göster
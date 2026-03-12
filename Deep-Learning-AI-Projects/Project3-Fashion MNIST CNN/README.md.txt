# Fashion MNIST Classifier (CNN)

## 1️⃣ Problem
Bu projenin amacı, **Fashion MNIST datasetindeki** farklı giyim ve ayakkabı görsellerini otomatik olarak sınıflandırabilen bir **Convolutional Neural Network (CNN)** geliştirmektir.  

Problem tipi:  
**Multi-class image classification**

---

## 2️⃣ Dataset
**Fashion MNIST** dataset:

- 28x28 piksel gri tonlamalı resimler  
- 10 sınıf, örnekler:
  - Tişört / Üst
  - Pantolon
  - Ayakkabı
  - Çanta, Sandalet vb.  
- Train set: 60,000 görüntü  
- Test set: 10,000 görüntü  

Veriler **PyTorch** kullanılarak `torchvision.datasets.FashionMNIST` ile yüklenmiş ve `ToTensor()` ile tensöre çevrilmiştir.

---

## 3️⃣ Model
Model olarak **CNN** kullanılmıştır:

```

Input Image (1x28x28)
↓
Conv2D (32 filtre, kernel=3)
↓
ReLU
↓
MaxPool (2x2)
↓
Conv2D (64 filtre, kernel=3)
↓
ReLU
↓
MaxPool (2x2)
↓
Flatten
↓
Fully Connected (128)
↓
ReLU
↓
Dropout (0.5) # overfitting önlemek için
↓
Output Layer (10 classes)

```

- **Conv2D** → Resimden özellik çıkarır  
- **MaxPool** → Boyutu küçültür, önemli özellikleri korur  
- **ReLU** → Aktivasyon fonksiyonu  
- **Fully Connected** → Karar verir  
- **Dropout** → Overfitting’i azaltır  

Ek olarak **Data Augmentation** ile model daha sağlam öğrenmiştir:  
- Rastgele döndürme ±10 derece  
- Yatay çevirme (Horizontal flip)  

---

## 4️⃣ Training
- Loss function: **CrossEntropyLoss**  
- Optimizer: **Adam**  
- Learning rate: 0.001  
- Epoch: 10  
- Batch size: 64  

GPU kullanılarak eğitim yapılmış ve **hızlandırılmıştır**.  

---

## 5️⃣ Evaluation
- Test set üzerinde model **accuracy** ölçülmüş  
- `torch.no_grad()` ile gradient kapatılarak hızlı inference yapılmıştır  

---

## 6️⃣ Sonuç
- Eğitim sırasında Loss düzenli olarak azalmış, model düzgün öğrenmiş  
- Eğitim süresi GPU ile makul seviyede (~2-3 dk / 10 epoch)  

---

## 7️⃣ Accuracy
- Test set sonucu: **~92–93%**  
- Bu, Fashion MNIST için basit CNN mimarisinde **çok iyi bir doğruluk** olarak kabul edilir  

---

## 8️⃣ Bu projede öğrendiklerim
- CNN ile **gerçek obje sınıflandırma**  
- Dropout kullanarak **overfitting’i önleme**  
- Data augmentation ile **veriyi çeşitlendirme**  
- GPU ile **hızlı eğitim**  
- Accuracy ölçümü ve evaluation loop

---

## 9️⃣ Deep Learning Pipeline
```

Dataset
↓
DataLoader
↓
CNN Model
↓
Training Loop
↓
Loss & Optimizer
↓
Dropout + Data Augmentation
↓
Evaluation
↓
Accuracy

```

Bu pipeline modern AI modellerinin temelini oluşturur ve bu projeyi başarıyla uygulamak seni **AI engineer gibi gösterir**.
```

---



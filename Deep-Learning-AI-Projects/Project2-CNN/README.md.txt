# MNIST Digit Classifier (CNN)

## 1️⃣ Problem
Bu projenin amacı **el yazısı rakamları (0-9)** otomatik olarak tanıyabilen bir **Convolutional Neural Network (CNN)** modeli geliştirmektir.

MNIST datasetindeki 28x28 boyutlu gri tonlamalı görüntüler kullanılarak modelin her görüntüdeki rakamı doğru şekilde sınıflandırması hedeflenmiştir.

Problem tipi:  
**Multi-class image classification**

---

## 2️⃣ Dataset

Bu projede **MNIST dataset** kullanılmıştır.

Özellikleri:

- 28x28 piksel gri tonlamalı görüntüler
- 10 sınıf (0-9 rakamları)

Dataset boyutu:

Train set → **60,000 görüntü**  
Test set → **10,000 görüntü**

PyTorch kullanılarak yüklenmiştir:

```python
torchvision.datasets.MNIST
````

Veriler `ToTensor()` transformu ile tensöre çevrilmiştir.

---

## 3️⃣ Model

Bu projede **Convolutional Neural Network (CNN)** kullanılmıştır.

Model mimarisi:

```
Input Image (1x28x28)
↓
Conv2D (32 filters, kernel=3)
↓
ReLU
↓
MaxPool (2x2)
↓
Conv2D (64 filters, kernel=3)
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
Output Layer (10 classes)
```

Kullanılan temel katmanlar:

* **Conv2D** → Görüntüden özellik çıkarma
* **MaxPool** → Boyut küçültme ve önemli özellikleri koruma
* **ReLU** → Aktivasyon fonksiyonu
* **Fully Connected Layer** → Son sınıflandırma

---

## 4️⃣ Training

Model PyTorch kullanılarak eğitilmiştir.

Kullanılan ayarlar:

Loss Function

```
CrossEntropyLoss
```

Optimizer

```
Adam
```

Learning Rate

```
0.001
```

Epoch sayısı

```
5
```

Batch Size

```
64
```

Training sırasında **backpropagation** kullanılarak model ağırlıkları güncellenmiştir.

---

## 5️⃣ Evaluation

Model test dataset üzerinde değerlendirilmiştir.

Test sırasında:

```
torch.no_grad()
```

kullanılarak gradient hesaplaması kapatılmış ve daha hızlı inference yapılmıştır.

Accuracy hesaplama:

```
Accuracy = correct_predictions / total_predictions
```

---

## 6️⃣ Sonuç

Model MNIST dataset üzerinde yüksek doğruluk elde etmiştir.

Training Loss çıktısı:

```
Epoch 1 → Loss: 0.052
Epoch 2 → Loss: 0.031
Epoch 3 → Loss: 0.011
Epoch 4 → Loss: 0.010
Epoch 5 → Loss: 0.0008
```

Loss değerinin sürekli azalması modelin başarılı şekilde öğrendiğini göstermektedir.

---

## 7️⃣ Accuracy

Test dataset sonucu:

```
Accuracy: 99.19%
```

CNN modeli MNIST datasetinde **çok yüksek doğruluk** elde etmiştir.

---

## 8️⃣ Bu projede öğrendiklerim

* PyTorch ile **dataset kullanımı**
* **DataLoader** ile batch training
* **CNN mimarisi**
* **Conv2D ve MaxPooling**
* **Training loop**
* **Loss function**
* **Optimizer**
* **Backpropagation**
* **Model evaluation**
* **Accuracy hesaplama**

---

## 9️⃣ Deep Learning Pipeline

Bu projede tam bir **Deep Learning pipeline** uygulanmıştır:

```
Dataset
↓
Model (CNN)
↓
Training Loop
↓
Evaluation
↓
Accuracy
```

Bu yapı modern AI sistemlerinin temel çalışma prensibidir.

```


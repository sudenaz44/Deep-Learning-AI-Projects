# MNIST Digit Classifier (MLP)

## 1️⃣ Problem
El yazısı rakamları (0-9) tanıyacak bir yapay sinir ağı (MLP – Fully Connected Network) geliştirmek.

- Amaç: Model, verilen bir resimdeki rakamın hangi sınıfa ait olduğunu tahmin edebilsin.
- Problem tipi: Çok sınıflı sınıflandırma (multi-class classification)

---

## 2️⃣ Dataset
- **MNIST** veri seti kullanıldı.
- 28x28 gri tonlamalı el yazısı rakam görüntüleri.
- Train set: 60.000 resim  
- Test set: 10.000 resim  
- Veri dönüştürme: `ToTensor()` ile resimler tensörlere çevrildi.

---

## 3️⃣ Model
- Kullanılan model: **Fully Connected Neural Network (MLP)**

```python
nn.Sequential(
    nn.Flatten(),          # 28x28 -> 784 boyut
    nn.Linear(28*28, 128),
    nn.ReLU(),
    nn.Linear(128, 64),
    nn.ReLU(),
    nn.Linear(64, 10)      # 10 sınıf için çıktı
)

Loss function: CrossEntropyLoss()

Optimizer: Adam (lr=0.001)

Epoch sayısı: 5

Batch size: 64

4️⃣ Eğitim Döngüsü (Training Loop)

Her batch için:

Model çalıştırılır → tahmin alınır

Loss hesaplanır (criterion(outputs, labels))

Gradient sıfırlanır (optimizer.zero_grad())

Geri yayılım (loss.backward())

Model güncellenir (optimizer.step())

Her epoch sonunda kayıp (loss) ekrana yazdırılır.

5️⃣ Sonuçlar

Test seti üzerinde tahmin yapıldı.

Doğruluk (accuracy) hesaplandı: ~97-98%

Bazı örnek görselleştirmeler:

Resim	Model Tahmini	Gerçek Etiket

	7	7

	2	2

	1	1

	0	0

	4	4

	9	9
6️⃣ Öğrendiklerim

PyTorch ile dataset ve DataLoader kullanımı

MLP (Fully Connected Neural Network) tasarımı

Training loop mantığı

Modelin accuracy ile değerlendirilmesi

Görselleştirme ile tahmin ve gerçek değerleri karşılaştırma

Basit bir proje ile AI engineer gibi GitHub sunumu oluşturma
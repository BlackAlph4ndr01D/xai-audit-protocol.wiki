**Face Embedding pada Drone**

**Face embedding** adalah representasi numerik (vektor) dari wajah seseorang. Alih-alih menyimpan foto mentah, sistem AI mengubah wajah menjadi rangkaian angka (biasanya 128–512 dimensi) yang menangkap ciri khas wajah tersebut. Vektor ini lalu digunakan untuk perbandingan dan identifikasi.

### **Bagaimana Face Embedding Bekerja di Drone**

1. **Deteksi Wajah**  
   Kamera drone mendeteksi wajah dalam frame video (menggunakan model seperti RetinaFace, YOLO-Face, atau setara).

2. **Alignment**  
   Wajah dinormalisasi (diratakan sudutnya) agar konsisten meski kepala miring atau diambil dari atas.

3. **Ekstraksi Embedding**  
   Model deep learning (misalnya ArcFace, FaceNet, atau model militer khusus) menghasilkan vektor numerik unik dari wajah tersebut.

4. **Matching**  
   Vektor dari drone dibandingkan dengan database (misalnya Wolf Pack) menggunakan jarak cosine atau Euclidean. Jika mirip di atas ambang batas, sistem menganggap itu orang yang sama.

### **Tantangan Khusus di Drone**

| Tantangan                  | Dampak pada Embedding                     | Cara Sistem Mengatasinya               |
|---------------------------|-------------------------------------------|----------------------------------------|
| Sudut pandang tinggi      | Wajah terlihat dari atas, proporsi berubah | Training dengan data sudut ekstrem    |
| Resolusi rendah           | Detail wajah hilang                       | Super-resolution + model robust       |
| Gerakan cepat             | Blur                                      | Frame selection + tracking            |
| Pencahayaan buruk / debu  | Noise tinggi                              | Infrared + preprocessing              |
| Penutup wajah             | Sebagian wajah tertutup                   | Partial face embedding / soft biometrics |

### **Arsitektur Tipikal di Drone**

```
Kamera Drone
    ↓
Deteksi & Tracking Wajah (Edge)
    ↓
Ekstraksi Face Embedding (Edge atau Cloud)
    ↓
Pengiriman vektor (lebih ringan daripada video penuh)
    ↓
Matching dengan Database (Wolf Pack / sistem pusat)
    ↓
Hasil Identitas + Status
```

Keuntungan mengirim **embedding** daripada video mentah:
- Ukuran data jauh lebih kecil → lebih cepat dikirim.
- Lebih hemat bandwidth (penting di operasi real-time).
- Sedikit lebih aman karena bukan gambar mentah.

### **Hubungan dengan Sistem Lain**

- **Wolf Pack / Blue Wolf**: Database utama tempat embedding dicocokkan.
- **SITS**: Bisa melakukan ekstraksi embedding di udara (edge AI) sebelum data dikirim ke cloud.
- **Lavender**: Hasil identifikasi wajah bisa memperkaya profil target yang sedang dinilai.

### **Kesimpulan**

Face embedding adalah inti dari kemampuan drone mengenali individu secara otomatis.  
Dengan mengubah wajah menjadi vektor, drone bisa membandingkan orang yang dilihatnya di lapangan dengan database pusat secara cepat, bahkan dalam kondisi sudut dan kualitas gambar yang sulit.

Ini membuat pengawasan dari udara beralih dari sekadar “melihat” menjadi “mengenali”.
 
**Contoh Kode Python: Face Embedding**

Berikut contoh sederhana menggunakan library `face_recognition` (berbasis dlib) untuk menghasilkan face embedding. Ini bersifat edukatif dan menggambarkan alur dasarnya.

```python
import face_recognition
import numpy as np
from PIL import Image
import cv2

def extract_face_embedding(image_path):
    """
    Extract face embedding from an image.
    Returns a 128-dimensional vector if a face is found.
    """
    # Load image
    image = face_recognition.load_image_file(image_path)
    
    # Detect face locations
    face_locations = face_recognition.face_locations(image)
    
    if len(face_locations) == 0:
        print("No face detected.")
        return None
    
    # Extract face encodings (embeddings)
    face_encodings = face_recognition.face_encodings(image, face_locations)
    
    # Return the first face embedding
    embedding = face_encodings[0]
    return embedding

def compare_embeddings(embedding1, embedding2, threshold=0.6):
    """
    Compare two face embeddings using Euclidean distance.
    Lower distance = more similar.
    """
    distance = np.linalg.norm(embedding1 - embedding2)
    is_match = distance < threshold
    
    return {
        "distance": float(distance),
        "is_match": is_match
    }

# Example usage
if __name__ == "__main__":
    # Extract embedding from two images
    emb1 = extract_face_embedding("person_a.jpg")
    emb2 = extract_face_embedding("person_b.jpg")
    
    if emb1 is not None and emb2 is not None:
        result = compare_embeddings(emb1, emb2)
        print(f"Distance: {result['distance']:.4f}")
        print(f"Match: {result['is_match']}")
```

### **Penjelasan Singkat**

- `face_recognition.face_encodings()` menghasilkan **face embedding** 128 dimensi.
- Embedding ini bisa dibandingkan dengan database menggunakan jarak Euclidean atau cosine similarity.
- Di sistem drone yang lebih canggih, biasanya dipakai model seperti **ArcFace**, **CosFace**, atau model custom yang lebih robust terhadap sudut ekstrem dan resolusi rendah.

### **Versi Lebih Modern (menggunakan InsightFace / ArcFace)**

Untuk akurasi lebih tinggi, banyak sistem memakai model berbasis ArcFace:

```python
# Conceptual example using insightface (requires installation)
from insightface.app import FaceAnalysis
import cv2
import numpy as np

app = FaceAnalysis(name="buffalo_l")  # example model
app.prepare(ctx_id=0, det_size=(640, 640))

def get_embedding(image_path):
    img = cv2.imread(image_path)
    faces = app.get(img)
    
    if len(faces) == 0:
        return None
    
    # Return the embedding of the first detected face
    return faces[0].embedding  # typically 512-dimensional

# Usage
embedding = get_embedding("target.jpg")
print(embedding.shape)  # e.g. (512,)
```

**Catatan:**
- Kode di atas hanya untuk pemahaman teknis.
- Sistem militer biasanya memakai model yang dilatih khusus dengan data sudut drone, resolusi rendah, dan kondisi lapangan yang sulit.
- Embedding yang dihasilkan lalu dicocokkan dengan database seperti Wolf Pack.

Next : [[Contoh matching terhadap database sederhana (list of embeddings)]] atau [[Bagian preprocessing untuk gambar sudut tinggi]]?


## [[Teknik Edge AI drone]] -- [[Gait Recognition untuk identifikasi]]
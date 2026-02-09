# Olivetti Faces Classification

## Dataset

- **400 grayscale images** of size 64×64  
- **40 individuals** (10 images per person)  
- Publicly available from [AT&T Laboratories Cambridge](https://www.cl.cam.ac.uk/research/dtg/attarchive/facedatabase.html)

---

## Approach

- Implemented a **custom Convolutional Neural Network (CNN)**:
  - 3 convolutional layers with increasing filters  
  - Max pooling + global average pooling  
  - Dropout for regularization  
  - Dense classifier for 40 classes
- Applied **data augmentation** to improve generalization:
  - Random rotation  
  - Random zoom  
  - Horizontal flip  
  - Random contrast
- Stratified train/validation/test split to ensure class balance

---

## Results

- **Validation accuracy:** ~65%  
- Outperforms naive random guessing (2.5%)  
- Demonstrates the ability to generalize despite a very small dataset

---

## Tools & Libraries

- Python  
- TensorFlow / Keras  
- NumPy  
- scikit-learn  
- Matplotlib (for visualization)

---

## Key Takeaways

- **Custom CNN architectures** can outperform large pretrained models on very small datasets  
- Proper **data augmentation and regularization** are critical for generalization  
- Provides a foundation for further experiments in **facial recognition** with small datasets

---

## License

This project is open-source under the MIT License.

# Time Series Averaging Methods: EDA, WEDA, DBA, WDBA, PISA

This repository implements and compares several **time series averaging methods**, which play an important role in tasks such as clustering, classification, and representation learning. The methods focus on producing representative average sequences that preserve key characteristics of time series data.

---

## 📌 Implemented Methods

### 1. Euclidean Distance Averaging (EDA)
- A simple averaging method using Euclidean distance.
- Each time point in the average sequence is computed as the mean of corresponding points across the aligned series.
- Efficient but sensitive to temporal misalignments.

### 2. Weighted Euclidean Distance Averaging (WEDA)
- An extension of EDA that applies **weights** to enhance robustness against outliers.
- Helps in reducing the influence of noise or less relevant regions.

### 3. Dynamic Time Warping Barycenter Averaging (DBA)
- A DTW-based method that computes an average sequence (barycenter) by iteratively aligning all sequences to the current average and updating it.
- Handles temporal misalignments effectively, making it robust for time series with shifts or distortions.

### 4. Weighted Dynamic Time Warping Barycenter Averaging (WDBA)
- A weighted variant of DBA.
- Uses the **query time series** as the initial average to keep the final barycenter closer to the query.
- Weights are multiplied with aligned coordinates, improving efficiency and classification accuracy.

### 5. Perceptually & Position-aware Important Subsequence Averaging (PISA)
- Extends the concept of subsequence importance into the averaging process.
- Extracts **important subsequences** based on perceptual and positional relevance, then averages them to form a representative sequence.
- Particularly effective for tasks requiring discrimination between subtle time series variations.

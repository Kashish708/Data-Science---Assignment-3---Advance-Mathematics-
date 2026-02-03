# Data-Science---Assignment-3---Advance-Mathematics-

# Learning Probability Density Function using Non-Linear Transformation

## Project Overview
This project focuses on learning a probability density function (PDF) from real-world air quality data using a roll-number-parameterized non-linear transformation. The NO₂ (Nitrogen Dioxide) concentration from the India Air Quality Dataset is used as the input feature.

---

## Dataset Description
- **Dataset:** India Air Quality Dataset (Kaggle)
- **Feature Used:** no2 concentration
- **Type of Data:** Continuous numerical data

NO₂ values are treated as realisations of a random variable, making them suitable for probability density estimation.

---

## Methodology

### Step 1: Non-Linear Transformation
Each NO₂ value `x` is transformed into a new variable `z` using:

\[
z = x + a_r \sin(b_r x)
\]

Where:
- \( a_r = 0.05 \times (r \bmod 7) \)
- \( b_r = 0.3 \times ((r \bmod 5) + 1) \)
- `r` is the university roll number

This transformation introduces controlled non-linearity and ensures uniqueness for each student.

---

### Step 2: Probability Density Function Model
The transformed variable `z` is modelled using the following PDF:

\[
\hat{p}(z) = c \cdot e^{-\lambda (z - \mu)^2}
\]

Where:
- μ = mean of transformed data
- λ = spread controlling parameter
- c = normalization constant

---

### Step 3: Parameter Estimation
The parameters are estimated as follows:

- **Mean**
\[
\mu = \frac{1}{N} \sum z_i
\]

- **Variance**
\[
\sigma^2 = \frac{1}{N} \sum (z_i - \mu)^2
\]

- **Lambda**
\[
\lambda = \frac{1}{2\sigma^2}
\]

- **Normalization Constant**
\[
c = \sqrt{\frac{\lambda}{\pi}}
\]

This ensures the PDF integrates to 1.

---

## Result Visualisation

A histogram of the transformed variable `z` is plotted along with the learned probability density function.

- Histogram shows empirical distribution
- The PDF curve shows the learned model
- Close overlap indicates good density estimation

---

## Result Table

| Parameter | Description              | Value    |
|-----------|--------------------------|----------|
| μ         | Mean of transformed data | 25.813270|
| λ         | Spread parameter         | 0.001461 |
| c         | Normalization constant   | 0.021562 |



---

## Tools & Technologies
- Python
- NumPy
- Pandas
- Matplotlib


---

## Conclusion
The assignment successfully demonstrates how probability density functions can be learned from real-world data using non-linear transformations. The roll-number-based parameterisation ensures individual uniqueness, while the learned PDF effectively models the transformed NO₂ distribution.


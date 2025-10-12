# Formative2---Principle-Component-Analysis

# PCA CO2 Emissions Analysis

This project implements Principal Component Analysis (PCA) on an Africanized CO2 emissions dataset. The notebook demonstrates dimensionality reduction using advanced linear algebra concepts, including covariance, eigenvalues, and eigenvectors, while handling missing and non-numeric data. It includes visualization and explained variance analysis to guide the selection of principal components.

Features:
- Handles datasets with missing values and non-numeric columns.
- Standardizes features before applying PCA.
- Computes covariance matrix, eigenvalues, and eigenvectors from scratch.
- Dynamically selects the number of principal components based on explained variance.
- Visualizes the original feature space and PCA-reduced space.
- Fully annotated with outputs and plots for clarity.

Installation:
1. Ensure Python 3.8+ is installed.
2. Clone the repository or download the notebook:
   git clone https://github.com/f-Ayuk/Formative2---Principle-Component-Analysis
   cd Formative2---Principle-Component-Analysis
3. Install required Python packages (preferably in a virtual environment):
   pip install -r requirements.txt
   # requirements.txt should include:
   # numpy
   # pandas
   # matplotlib
   # scikit-learn

Usage:
1. Open the Jupyter Notebook:
   jupyter notebook PCA_CO2_Emissions.ipynb
2. Place your dataset (`co2 Emission Africa.csv`) in the same directory as the notebook.
3. Run all cells sequentially to:
   - Clean the data (handle missing and non-numeric values)
   - Standardize numeric features
   - Compute covariance matrix, eigenvalues, and eigenvectors
   - Perform PCA and select principal components dynamically
   - Visualize the original and reduced datasets
   - Analyze the explained variance and interpret results
4. The notebook outputs:
   - Standardized data
   - Covariance matrix and eigenvalues
   - Number of principal components to retain 90% variance
   - PCA-reduced dataset
   - Scatter plots of original features vs. principal components
   - Interpretative summary of PCA results

Example Output:
- Standardized data (first 5 rows)
- Covariance matrix (first 5x5)
- Reduced data projected onto principal components
- Scatter plot of original vs PCA-reduced data
- Number of components to retain 90% of variance

Contributing:
Contributions are welcome! To contribute:
1. Fork the repository
2. Create a new branch: git checkout -b feature-name
3. Make your changes and commit: git commit -m "Description"
4. Push to the branch: git push origin feature-name
5. Open a Pull Request

License:
This project is licensed under the African Leadership University.

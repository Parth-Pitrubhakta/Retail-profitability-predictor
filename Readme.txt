# Performance of Hybrid Clustering Techniques in Market Segmentation(Develop a market segmentation tool using hybrid clustering techniques.)

This project develops and evaluates a market segmentation tool using hybrid clustering techniques. In our project by using geospatial data (shop latitude/longitude), census demographics (population, literacy, worker types), and business data (shop category, revenue), we build a robust segmentation model.

1. Problem Statement

Choosing a new retail location is a high-risk, high-cost decision. Traditional market segmentation often fails by either focusing only on demographics ignoring location and competition or only on location ignoring the type of customer. This project develops and evaluates market segmentation tool using hybrid clustering techniques for retail location clustering in Mumbai Metropolitan Region (MMR -Mumbai and nearby cities).

2. Tech Stack & Libraries

Python 3.9+**
Data Manipulation:** pandas, geopandas
Clustering:** scikit-learn (KMeans, SCHC, Spectral), hdbscan, kmodes
Data Preprocessing:** scikit-learn (StandardScaler, OneHotEncoder, PCA)
Predictive Modeling:** scikit-learn (RandomForestClassifier)
Visualization:** matplotlib, seaborn, pyploty

3. How to Run This Project

a.  Download the .ipynb file of the .py file and open in any python editor .
  
b. Install dependencies , libraries mention in the Tech Stack & Libraries section either using pip install or for anaconda environment using conda install comand 
    
c. Load the dataset named Final_dataset.csv and start running the python file either one cell at a time or run all as the project is placed in a orderd piplined manner .
d.The results would be visible there after execution of the cell , the images(plots) obtained is also saved and the intermediatary dataset obatined after clustering is also saved and loaded for validation stage .

4. Dataset and Files uploaded are :- 
1) Final_dataset.csv:- intial dataset that need to be loaded with the  code.
2)final_dataset_engineered_multihub.csv:- Obtained after datacleanig and feature engineering used for EDA 
3)outputclustering.csv:- Obtained after clustering algorithm implementation used for Validation and cluster prediction .
4)hybrid_clustering.py:- Python file of code to execute intially with Final_dataset.csv

5. Conclusion & Future Work
This project successfully demonstrated the superiority of a hybrid clustering (SCHC , GROWER+DBSCAN) approach over standard clustering algorithm. By fusing business, demographic, and geospatial data, we were able to move beyond simple "salt-and-pepper" segmentation and identify  distinct, contiguous, and economically significant market zones in the Mumbai and nearby regions(Mumbai Metroploian Region).Future scope of this project is to implement this project on full India Map.

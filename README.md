# K-Means-Customer-Segmentation
Customer segmentation using K-Means clustering on income and spending score, with an interactive Gradio app and cluster visualization.
# K-Means Customer Segmentation

An unsupervised machine learning project that groups customers by **Monthly Income** and **Spending Score**, with a Gradio web app to find which cluster a new customer belongs to.

## Features
- Feature scaling with `StandardScaler`
- K-Means clustering with 3 clusters
- Scatter plot showing clusters, centroids and the new customer
- Elbow method plot (WCSS for k = 1 to 10)
- Interactive web interface built with Gradio

## Tech Stack
Python, pandas, Matplotlib, scikit-learn, Gradio, Google Colab

## Dataset
The script expects `kmeans_customer_dataset.csv` with these columns:

| Column | Description |
|--------|-------------|
| `Monthly_Income` | Customer's monthly income |
| `Spending_Score` | Customer's spending score |

## How to Run
1. Open the script in Google Colab.
2. Upload `kmeans_customer_dataset.csv` to `/content/`.
3. Install Gradio if needed: `pip install gradio`
4. Run all cells.
5. Open the Gradio link and enter an income and spending score.

## Future Improvements
- Give each cluster a meaningful name, such as "High income, low spending"
- Evaluate cluster quality with the silhouette score
- Include more features, such as age and purchase frequency

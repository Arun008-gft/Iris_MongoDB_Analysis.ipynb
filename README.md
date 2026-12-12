# Iris Dataset Analysis Using MongoDB and Python

## Project Overview

This project analyzes the Iris Flower Dataset using Python, Pandas, and MongoDB. The dataset is loaded into Google Colab, stored in MongoDB Atlas using PyMongo, and retrieved back into a Pandas DataFrame for analysis and visualization.

The project helps understand how Python can connect with MongoDB to store, retrieve, and analyze data.

## Dataset Details

- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

### Dataset Columns

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal |
| sepal_width | Width of the sepal |
| petal_length | Length of the petal |
| petal_width | Width of the petal |
| species | Type of Iris flower |

### Flower Species

1. Iris-setosa
2. Iris-versicolor
3. Iris-virginica

## Technologies Used

- Python
- Google Colab
- Pandas
- PyMongo
- MongoDB Atlas
- Matplotlib
- Seaborn

## Project Workflow

1. Select and download the Iris dataset from the UCI repository.
2. Open Google Colab and load the dataset using Pandas.
3. Display the first five rows using `df.head()`.
4. Display the dataset dimensions using `df.shape`.
5. Connect Google Colab to MongoDB Atlas using PyMongo.
6. Store the Iris dataset in a MongoDB collection.
7. Retrieve the stored records from MongoDB into a Pandas DataFrame.
8. Create charts to visualize the dataset.
9. Analyze the results and write observations.

## MongoDB Database Details

- **Database Name:** iris_database
- **Collection Name:** iris_collection
- **Database Platform:** MongoDB Atlas

The MongoDB database is used to store the Iris flower records. PyMongo is used to insert and retrieve the records.

## Installation

Install the required Python libraries in Google Colab:

```python
!pip install pandas pymongo certifi matplotlib seaborn
```

## Data Visualization

The project includes charts to understand the Iris dataset.

Examples:

- Bar Chart: Displays the number of flowers in each species.
- Scatter Plot: Shows the relationship between petal length and petal width.

Each chart includes a title and axis labels.

## Findings

- The Iris dataset contains 150 records and 5 columns.
- There are three different Iris flower species.
- Each species contains 50 records.
- Petal length and petal width help visualize differences between the flower species.
- MongoDB can store and retrieve the dataset for further analysis.

## Project Structure

```text
Iris-MongoDB-Analysis/
│
├── Iris_MongoDB_Analysis.ipynb
├── README.md
│
└── Dataset/
    └── iris.csv
```

## How to Run the Project

1. Open the Google Colab notebook.
2. Install the required libraries.
3. Configure the MongoDB Atlas connection using Colab Secrets.
4. Run the notebook cells in order.
5. Load the Iris dataset.
6. Store and retrieve the records using MongoDB.
7. Generate and view the charts.

**Note:** Keep your MongoDB connection string and password private. Do not upload database credentials to GitHub.

## Conclusion

This project demonstrates how Python and MongoDB can work together for data storage and analysis. The Iris dataset is stored in MongoDB Atlas, retrieved using PyMongo, and analyzed using Pandas and visualization libraries.

The project provides practical experience with database connectivity, data handling, querying, and visualization.

## Author

**Arun B.**

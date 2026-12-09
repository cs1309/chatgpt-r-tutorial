# Using ChatGPT for Data Analysis and Machine Learning in R

## Introduction

ChatGPT is an artificial intelligence tool developed by OpenAI that can help users write code, understand statistical concepts, troubleshoot errors, and interpret results. This tutorial is designed for students who are new to R and machine learning.

The goal is to demonstrate how ChatGPT can assist with data analysis while allowing the user to understand and verify the results independently.

## 1. Setup

To follow this tutorial, you will need:

- A computer with internet access
- A ChatGPT account
- R
- RStudio

Visit the following websites:

- ChatGPT: https://chatgpt.com/
- R: https://cran.r-project.org/
- RStudio: https://posit.co/download/rstudio-desktop/

This tutorial uses the ChatGPT web interface. No API key or additional R packages are required.

## 2. Worked Example

We will use the iris dataset, which is already available in R. It contains measurements from 150 flowers belonging to three different species.

### Step 1: Understanding the dataset

Open ChatGPT and enter the following prompt:

> I am a beginner learning R and machine learning. Help me load the iris dataset, examine its structure, and explain each line of code in simple terms.

Example R code:

```r
data(iris)
head(iris)
dim(iris)
str(iris)
```

Copy the code into RStudio and run it.

Expected output from dim(iris):

```text
[1] 150 5
```

This means that the dataset contains 150 observations and five variables.

<img width="617" height="339" alt="step1_dataset png" src="https://github.com/user-attachments/assets/d5e016d7-7ce7-4849-ba00-59660b773aeb" />


### Step 2: Exploring the data

Enter the following prompt into ChatGPT:

> Show me how to calculate descriptive statistics, identify missing values, and count the number of observations in each species using R.

Example R code:

```r
summary(iris)
sum(is.na(iris))
table(iris$Species)
```

Expected output for missing values:

```text
[1] 0
```

Expected species counts:

```text
setosa     versicolor     virginica
    50             50            50
```

The dataset has no missing values and contains an equal number of observations from each species.

<img width="616" height="344" alt="step2_exploration png" src="https://github.com/user-attachments/assets/1400f409-5164-4088-b3d8-d4537f2b7e5a" />


### Step 3: Visualizing the data

Enter the following prompt:

> Help me create a scatter plot in R showing the relationship between petal length and petal width. Use different colors for each species and explain how to interpret the graph.

Example R code:

```r
plot(
  iris$Petal.Length,
  iris$Petal.Width,
  col = as.numeric(iris$Species),
  pch = 19,
  xlab = "Petal Length",
  ylab = "Petal Width",
  main = "Petal Length vs. Petal Width"
)

legend(
  "topleft",
  legend = levels(iris$Species),
  col = 1:3,
  pch = 19
)
```

Expected output:

A scatter plot showing the relationship between petal length and petal width. Setosa forms a relatively distinct group, while versicolor and virginica show some overlap.

<img width="537" height="475" alt="step3_scatterplot" src="https://github.com/user-attachments/assets/6bef096a-b39f-48e7-b059-3d68bcf4805e" />


### Step 4: Applying machine learning

Enter the following prompt:

> Show me how to perform k-means clustering on the iris dataset using three clusters. Explain why scaling is important and how to compare the clusters with the original species.

Example R code:

```r
iris_scaled <- scale(iris[, 1:4])

set.seed(123)

km <- kmeans(
  iris_scaled,
  centers = 3,
  nstart = 25
)

table(
  Cluster = km$cluster,
  Species = iris$Species
)
```

Expected output:

A table comparing the three clusters with the original flower species.

<img width="632" height="337" alt="step4_clustering" src="https://github.com/user-attachments/assets/edeac2a9-c2a3-4e8e-9ed0-c4ffd3d5c45a" />


K-means is an unsupervised machine learning method. It groups observations based on similarities without using the original species labels.

Scaling prevents variables with larger numerical ranges from having too much influence on the clustering.

### Step 5: Interpreting the results

Copy the actual clustering table from RStudio into ChatGPT and enter the following prompt:
> Explain these clustering results in simple terms. Which species were separated well, and which species showed overlap? Base your interpretation only on the output I provided.

**Example ChatGPT response:**

The clustering results show that all 50 setosa flowers ended up together in Cluster 1, so setosa is clearly separated from the other two species. Cluster 2 had 39 versicolor and 14 virginica flowers, and Cluster 3 had 11 versicolor and 36 virginica flowers. This means that versicolor and virginica have similar characteristics, making them more difficult to separate using k-means clustering. These results match the scatter plot from Step 3.

ChatGPT can help explain the results, but the interpretation should always be checked against the actual R output.

## 3. Tips and Common Pitfalls

- Be specific when writing prompts.
- Tell ChatGPT your experience level.
- Ask for a line-by-line explanation of unfamiliar code.
- Run the code in RStudio to verify that it works.
- Provide the exact error message when troubleshooting.
- Use set.seed() when reproducibility is important.
- Do not assume that every AI-generated answer is correct.
- Do not upload confidential patient information or unpublished research data without authorization.
- Verify scientific claims using reliable sources.

## 4. Strengths and Limitations

ChatGPT is useful for learning programming, generating example code, troubleshooting errors, and explaining complex machine learning concepts in simpler terms.

However, it can generate incorrect code, inaccurate explanations, and unreliable references. Its responses may also vary when the same prompt is submitted more than once.

ChatGPT should be used as a learning and research assistant rather than a replacement for independent thinking and scientific judgment.

## 5. Conclusion

ChatGPT can make learning R and machine learning more accessible, especially for beginners. It can help students understand each step of an analysis, identify errors, and interpret results. However, users remain responsible for verifying the accuracy of the code and conclusions.

## 6. References

- OpenAI Help Center: https://help.openai.com/
- OpenAI Data Analysis Guide: https://help.openai.com/en/articles/9213685-extracting-insights-with-chatgpt-data-analysis
- R Documentation: https://cran.r-project.org/manuals.html
- RStudio: https://posit.co/products/open-source/rstudio/

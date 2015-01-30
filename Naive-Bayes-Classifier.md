## Steps of Classification

- Read training data into an array
- Scan down the training data, and generate all possible N-grams, use a hash table as the counter for each N-gram, and increment it.
- For each document in the training data, sort the counts into reverse order by the number of occurrences, and keep just the N-grams themselves. These sorted lists are used as the training data here.
- Read the test data, and do the previous steps for the test data. This sorted list is used as the test data.
- Use Naive Bayes Classifier to classify the test example.

## Naive Bayes Classifier
Accoring to Bayes Rule:
```
P(c_i |d)=(P(d|c_i)∙P(c_i))/(P(d))
```

In Naive Bayes Model, conditional independence is assumed, so this formula becomes:
```
P(c_j |d)=((∏(P(x_i |c_j)))∙P(c_j))/(P(d))
```

`P(x_i |c_j)` can be computed as the the count of `x_i` in the class of `c_j` divided by the total number of N-grams in the class of `c_j`.

`P(c_j)` can be computed as the count of training documents in class `c_j` divided by the total number of training documents.

The final goal of this model is to find the class with the highest probability.

Since `P(d)` is constant and same with all the classes, we only need to compare `(∏(P(x_i |c_j)))∙P(c_j)`. Taking the log of expression, we only need to compare `(∑(ln P(x_i |c_j)))+P(c_j)`.

So in this project, the system chooses the category with the higher value of `(∑(ln P(x_i |c_j)))+P(c_j)` as the selected category of the test document.

## Laplacian Smoothing

If the classifier encounters an N-gram that doesn't exist in the training set, the probability of both the categories would become zero and there won't be anything to compare between. [1] This problem can be solved by Laplacian smoothing:
```
P(x_i |c_j)=(Count(x_i)+k)/(# of grams in class c_j+k∙# of possible values of x_i )
```

In this project, k is chosen as 1.

## Analysis of Complexity

For the training part, reading all the training samples requires `O(n)`. Scanning and incrementing N-grams require `O(n)`. Sorting the N-grams requires `O(nlogn)`. Computing the feature length list takes `O(kn)`, where k is the average length of the training document. So the training part of this model has a time complexity of `O(nlogn)` or `O(kn)`, whichever is bigger. In this project, k is about 2000, and n is also about 2000. So the time complexity would be `O(kn)` which is bigger than the time complexity of out-of-place model.

For the classification part, computing the logged sum takes `O(n)`. So the classification part of this model has a time complexity of `O(n)`. 

[1] Narayanan, V., Arora, I., & Bhatia, A. (2013). Fast and Accurate Sentiment Classification Using an Enhanced Naive Bayes Model. Intelligent Data Engineering and Automated Learning – IDEAL 2013, 8206(Chapter 24), 194–201. doi:10.1007/978-3-642-41278-3_24
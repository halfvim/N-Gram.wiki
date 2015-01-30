## Steps of Classification

- Read training data into an array
- Scan down the training data, and generate all possible N-grams, use a hash table as the counter for each N-gram, and increment it.
- For either category, sort the counts into reverse order by the number of occurrences, and keep just the N-grams themselves. The sorted lists of positive and negative categories are called category profiles.
- Read the test data, and do the previous steps for the test data. The sorted list of the test data is called document profile.
- Compare the distance between the document profile, and category profiles, then choose the category with a smaller distance as the selected category.
 
Here is the dataflow for these steps:
![1](https://cloud.githubusercontent.com/assets/2714382/5969518/db625226-a7f2-11e4-9630-2f408611b9e7.png)

## Out-of-place Distance Measure

The out-of-place distance measure is a very simple measure. However, it turns out to be very efficient.

For each N-gram in the document profile, we find the corresponding N-gram in the category profile, and calculate their place difference. For example, if an N-gram ranks the 2nd in the document profile, and the 10th in the category profile, the out of place is 8 in this case. If the N-gram doesn't exist in the category profile, the out of place is the length of the category profile. The sum of all the out-of-place values for all the N-grams in the document profile is the out-of-place distance measure here.

The following figure explains the out-of-place distance measure.
![2](https://cloud.githubusercontent.com/assets/2714382/5969517/db62145a-a7f2-11e4-8cc9-cd9be3b5dc2b.png)

## Analysis of Complexity

For the training part, reading all the training samples requires `O(n)`. Scanning and incrementing N-grams require `O(n)`. Sorting the N-grams requires `O(nlogn)`. So the training part of this model has a time complexity of `O(nlogn)`.
For the classification part, computing the distances requires O(n). So the classification part of this model has a time complexity of `O(n)`.
# Data Mining Lab using WEKA

Procedures and expected results for 12 data mining experiments using the **Weka Explorer / Experimenter** (Weka 3.8+).

## Requirements

- Weka 3.8 or later (https://www.cs.waikato.ac.nz/ml/weka/)
- Java installed
- Sample datasets come with Weka, in the `data` folder of the installation: `weather.nominal.arff`, `iris.arff`, `supermarket.arff`, `labor.arff`, `diabetes.arff`

## Weka Basics

1. Open Weka and click **Explorer**.
2. **Preprocess** tab → **Open file...** → choose the dataset.
3. Tabs used in these experiments:

| Tab | Used for |
|-----|----------|
| Preprocess | Load data, apply filters, view summary |
| Classify | J48, ID3, NaiveBayes, IBk, MultilayerPerceptron |
| Cluster | SimpleKMeans |
| Associate | Apriori, FPGrowth |
| Select attributes | Information gain, feature subset selection |
| Visualize | Scatter plot matrix |

## Experiments

1. [Information Gain and Feature Selection](#experiment-1-information-gain-and-feature-selection)
2. [Compare Performance of Algorithms](#experiment-2-compare-performance-of-algorithms)
3. [J48 Decision Tree](#experiment-3-j48-decision-tree)
4. [FP-Growth](#experiment-4-fp-growth)
5. [ID3 Decision Tree](#experiment-5-id3-decision-tree)
6. [Apriori](#experiment-6-apriori)
7. [Bayesian Classification](#experiment-7-bayesian-classification)
8. [k-Nearest Neighbor](#experiment-8-k-nearest-neighbor)
9. [Backpropagation Neural Network](#experiment-9-backpropagation-neural-network)
10. [k-Means Clustering](#experiment-10-k-means-clustering)
11. [Summarization and Visualization](#experiment-11-summarization-and-visualization)
12. [Data Pre-processing](#experiment-12-data-pre-processing)

## Roll Number Allocation

| Roll No  | Experiment Numbers |
|----------|--------------------|
| ALL ODD  | 1, 2, 3, 4, 5, 11, 12 |
| ALL EVEN | 6, 7, 8, 9, 10, 11, 12 |

---

## Experiment 1: Information Gain and Feature Selection

**Aim:** To evaluate the information gain of an attribute and select prominent feature subsets of various datasets.

**Procedure:**
1. Open Weka Explorer → **Preprocess** → open `weather.nominal.arff`.
2. Go to the **Select attributes** tab.
3. **Attribute Evaluator** → Choose → `InfoGainAttributeEval`. Click **Yes** when asked to switch the search method to `Ranker`.
4. Under Attribute Selection Mode choose **Use full training set**.
5. Click **Start**.
6. For feature *subset* selection: choose Attribute Evaluator → `CfsSubsetEval` and Search Method → `BestFirst`, then click **Start**.
7. Repeat for other datasets (`iris.arff`, `diabetes.arff`).

**Expected Output (weather.nominal, InfoGainAttributeEval + Ranker):**

| Rank | Information Gain | Attribute |
|------|------------------|-----------|
| 1 | 0.247 | outlook |
| 2 | 0.152 | humidity |
| 3 | 0.048 | windy |
| 4 | 0.029 | temperature |

**Result:** `outlook` has the highest information gain, so it is the most prominent attribute and becomes the root of the decision tree. `CfsSubsetEval` returns the best feature subset for each dataset.

---

## Experiment 2: Compare Performance of Algorithms

**Aim:** To compare the performance of various data mining algorithms on a given database.

**Procedure (Experimenter):**
1. Open Weka → **Experimenter**.
2. **Setup** tab → **New**.
3. Experiment Type: **Cross-validation**, 10 folds, 10 repetitions.
4. **Datasets** → Add new... → `iris.arff`.
5. **Algorithms** → Add new... → add `ZeroR`, `OneR`, `J48`, `NaiveBayes`, `IBk`, `SMO`.
6. **Run** tab → **Start**.
7. **Analyse** tab → **Experiment** → **Perform test**.

**Procedure (quick way, Explorer):** In the **Classify** tab, run each classifier with **Cross-validation, Folds = 10** and note *Correctly Classified Instances* and *Kappa*.

**Expected Output (iris, approximate):**

| Algorithm | Accuracy (%) |
|-----------|--------------|
| ZeroR | 33.3 |
| OneR | 92.0 |
| J48 | 96.0 |
| NaiveBayes | 96.0 |
| IBk (k=1) | 96.0 |
| SMO | 96.0 |

**Result:** ZeroR (the baseline) performs worst. J48, NaiveBayes, IBk and SMO perform best on this dataset. Exact values vary slightly between runs.

---

## Experiment 3: J48 Decision Tree

**Aim:** To demonstrate the classification rule process using the J48 decision tree algorithm.

**Procedure:**
1. **Preprocess** → open `weather.nominal.arff`.
2. Go to the **Classify** tab.
3. **Classifier** → Choose → `trees` → `J48`.
4. Test options → **Use training set** (or Cross-validation, 10 folds).
5. Click **Start**.
6. To view the tree: right-click the result in the Result list → **Visualize tree**.

**Expected Output:**
```
J48 pruned tree
------------------
outlook = sunny
|   humidity = high: no (3.0)
|   humidity = normal: yes (2.0)
outlook = overcast: yes (4.0)
outlook = rainy
|   windy = TRUE: no (2.0)
|   windy = FALSE: yes (3.0)

Number of Leaves  : 5
Size of the tree  : 8
```

**Classification Rules:**
- IF outlook = sunny AND humidity = high THEN play = no
- IF outlook = sunny AND humidity = normal THEN play = yes
- IF outlook = overcast THEN play = yes
- IF outlook = rainy AND windy = TRUE THEN play = no
- IF outlook = rainy AND windy = FALSE THEN play = yes

**Result:** The tree has 5 leaves and size 8. With "Use training set", all 14 instances are correctly classified (100%). With 10-fold cross-validation the accuracy is lower, since the dataset is tiny.

---

## Experiment 4: FP-Growth

**Aim:** To demonstrate mining of frequent patterns using the FP-Growth algorithm.

**Note:** FP-Growth in Weka works only on **binary (market-basket style)** attributes, so use `supermarket.arff`, not `weather.nominal`.

**Procedure:**
1. **Preprocess** → open `supermarket.arff` (in Weka's `data` folder).
2. Go to the **Associate** tab.
3. **Associator** → Choose → `FPGrowth`.
4. Click the algorithm name to set parameters, for example:
   - `lowerBoundMinSupport` = 0.3
   - `metricType` = Confidence
   - `minMetric` = 0.9
   - `numRulesToFind` = 10
5. Click **Start**.

**Expected Output (format):**
```
FPGrowth found 10 rules (displaying top 10)

1. [biscuits=t, frozen foods=t, fruit=t, total=high]: 788 ==> [bread and cake=t]: 723   <conf:(0.92)> lift:(1.27) lev:(0.03) conv:(3.35)
2. [baking needs=t, biscuits=t, fruit=t, total=high]: 760 ==> [bread and cake=t]: 696   <conf:(0.92)> ...
...
```

**Result:** FP-Growth builds an FP-tree in two scans and finds frequent itemsets and association rules **without candidate generation**. The rules show items that are bought together, with confidence and lift.

---

## Experiment 5: ID3 Decision Tree

**Aim:** To demonstrate the classification rule process using the ID3 decision tree algorithm.

**Note:** ID3 is not in the default Weka install (3.8+). Install it first: Weka GUI Chooser → **Tools** → **Package manager** → search `simpleEducationalLearningSchemes` → **Install** → restart Weka. ID3 works only with **nominal attributes and no missing values**, so use `weather.nominal.arff`.

**Procedure:**
1. **Preprocess** → open `weather.nominal.arff`.
2. **Classify** tab → Choose → `trees` → `Id3`.
3. Test options → **Use training set**.
4. Click **Start**.

**Expected Output:**
```
Id3

outlook = sunny
|  humidity = high: no
|  humidity = normal: yes
outlook = overcast: yes
outlook = rainy
|  windy = TRUE: no
|  windy = FALSE: yes
```

**Result:** ID3 selects the attribute with the highest information gain at each node (`outlook` at the root). It classifies the 14 training instances 100% correctly and gives the same rules as J48 on this dataset.

---

## Experiment 6: Apriori

**Aim:** To demonstrate mining of frequent patterns using the Apriori algorithm.

**Procedure:**
1. **Preprocess** → open `weather.nominal.arff`.
2. Go to the **Associate** tab.
3. **Associator** → Choose → `Apriori`.
4. Default parameters: `lowerBoundMinSupport` = 0.1, `upperBoundMinSupport` = 1.0, `delta` = 0.05, `minMetric` = 0.9 (confidence), `numRules` = 10.
5. Click **Start**.

**Expected Output (sample):**
```
Minimum support: 0.15 (2 instances)
Minimum metric <confidence>: 0.9

Best rules found:
 1. outlook=overcast 4 ==> play=yes 4              <conf:(1)>
 2. temperature=cool 4 ==> humidity=normal 4       <conf:(1)>
 3. humidity=normal windy=FALSE 4 ==> play=yes 4   <conf:(1)>
 4. outlook=sunny play=no 3 ==> humidity=high 3    <conf:(1)>
 5. outlook=sunny humidity=high 3 ==> play=no 3    <conf:(1)>
 ...
```

**Result:** Apriori generates frequent itemsets level by level and prunes with the Apriori property. It outputs strong association rules ranked by confidence.

---

## Experiment 7: Bayesian Classification

**Aim:** To predict the class using the Bayesian (Naive Bayes) classification.

**Procedure:**
1. **Preprocess** → open `iris.arff` (or `weather.nominal.arff`).
2. **Classify** tab → Choose → `bayes` → `NaiveBayes`.
3. Test options → **Cross-validation, Folds = 10**.
4. Click **Start**.
5. To predict new samples: Test options → **Supplied test set** (or use **More options** → **Output predictions**).

**Expected Output (iris, approximate):**
```
Correctly Classified Instances     144     96 %
Incorrectly Classified Instances     6      4 %
Kappa statistic                    0.94

=== Confusion Matrix ===
  a  b  c   <-- classified as
 50  0  0 |  a = Iris-setosa
  0 48  2 |  b = Iris-versicolor
  0  4 46 |  c = Iris-virginica
```

**Result:** Naive Bayes uses P(C|X) = P(X|C)·P(C)/P(X) and predicts the class with the highest posterior probability. It achieves about 96% accuracy on iris.

---

## Experiment 8: k-Nearest Neighbor

**Aim:** To predict the class using the k-Nearest Neighbor classification.

**Procedure:**
1. **Preprocess** → open `iris.arff`.
2. **Classify** tab → Choose → `lazy` → `IBk`.
3. Click the classifier name and set `KNN` = 1, then repeat with 3 and 5.
4. Test options → **Cross-validation, Folds = 10**.
5. Click **Start** and note the accuracy for each k.

**Expected Output (iris, approximate):**

| KNN | Correctly Classified (%) |
|-----|--------------------------|
| 1 | 96.0 |
| 3 | 96.0 |
| 5 | 96.0 |

**Result:** IBk assigns a test instance the majority class of its k nearest neighbours (Euclidean distance). Choosing a suitable k gives about 96% accuracy on iris.

---

## Experiment 9: Backpropagation Neural Network

**Aim:** To implement weight and bias updating using the Backpropagation Neural Network.

**Procedure:**
1. **Preprocess** → open `iris.arff`.
2. **Classify** tab → Choose → `functions` → `MultilayerPerceptron`.
3. Click the classifier name and set:
   - `learningRate` = 0.3
   - `momentum` = 0.2
   - `trainingTime` (epochs) = 500
   - `hiddenLayers` = `a` (or e.g. `3`)
   - `GUI` = **True** (to watch training and the network structure)
4. Test options → **Use training set** or **Cross-validation (10 folds)**.
5. Click **Start**. In the GUI window click **Start** to train, then **Accept**.
6. In the output, read the **Sigmoid Node** weights and **Threshold** (bias) values.

**Weight update rules used by Weka:**
- Output error: δ = o(1 − o)(t − o)
- Hidden error: δ_j = h_j(1 − h_j) Σ w_jk δ_k
- Weight: Δw = η·δ·input + α·Δw_previous (η = learning rate, α = momentum)
- Bias (threshold): updated the same way, with input = 1

**Expected Output (format, values vary):**
```
Sigmoid Node 0
    Inputs    Weights
    Threshold    -3.5
    Node 3        6.2
    Node 4       -4.1
...
Correctly Classified Instances     ~146     ~97 %
```

**Result:** The network adjusts weights and biases by backpropagating the output error over 500 epochs, and classifies iris with about 97% accuracy.

---

## Experiment 10: k-Means Clustering

**Aim:** To demonstrate the clustering process using the k-Means algorithm.

**Procedure:**
1. **Preprocess** → open `iris.arff`.
2. Go to the **Cluster** tab.
3. **Clusterer** → Choose → `SimpleKMeans`.
4. Click the name and set `numClusters` = 3, `seed` = 10.
5. Cluster mode → **Classes to clusters evaluation** → select `(Nom) class`.
   (Or use *Use training set* and click **Ignore attributes** → select `class`.)
6. Click **Start**.
7. To view the clusters: right-click the result → **Visualize cluster assignments**.

**Expected Output (iris, approximate):**
```
Cluster centroids:
Attribute      Cluster 0  Cluster 1  Cluster 2
sepallength      5.9016     5.006      6.85
sepalwidth       2.7484     3.418      3.0737
petallength      4.3935     1.464      5.7421
petalwidth       1.4339     0.244      2.0711

Clustered Instances
0     62 ( 41%)
1     50 ( 33%)
2     38 ( 25%)

Incorrectly clustered instances : ~16 %
```

**Result:** k-Means separates the data into 3 clusters. The Setosa cluster is perfectly separated, while Versicolor and Virginica overlap slightly.

---

## Experiment 11: Summarization and Visualization

**Aim:** To summarize and visualize various datasets.

**Procedure:**
1. **Preprocess** → open `iris.arff` (repeat for `weather.nominal.arff`, `diabetes.arff`).
2. **Summary:** On the left, click each attribute. The right panel shows **Name, Type, Missing, Distinct, Unique** and, for numeric attributes, **Minimum, Maximum, Mean, StdDev**, along with a histogram.
3. Click **Visualize All** (bottom right) to see histograms of all attributes.
4. Go to the **Visualize** tab to see the **scatter plot matrix**.
   - Use the **PlotSize** and **PointSize** sliders; set **Jitter** to see overlapping points.
   - Click a single plot to open it enlarged. Choose X and Y attributes and colour by class.
5. After classification, right-click the result → **Visualize classifier errors** / **Visualize tree** / **Visualize margin curve** / **Visualize threshold curve**.

**Expected Output (iris, sepallength):**

| Statistic | Value |
|-----------|-------|
| Instances | 150 |
| Attributes | 5 |
| Minimum | 4.3 |
| Maximum | 7.9 |
| Mean | 5.843 |
| StdDev | 0.828 |

**Result:** Statistical summaries and graphs help understand the distribution, ranges and class separation. Petal length and petal width separate the three iris classes best.

---

## Experiment 12: Data Pre-processing

**Aim:** To demonstrate various data pre-processing techniques.

**Procedure:** Open `labor.arff` (contains missing values) in the **Preprocess** tab. Click **Choose** under Filter, apply one filter at a time with **Apply**, and use **Undo** to go back.

| Technique | Filter path | Steps |
|-----------|-------------|-------|
| Replace missing values | `filters → unsupervised → attribute → ReplaceMissingValues` | Apply. The Missing count becomes 0 (mean for numeric, mode for nominal). |
| Normalization (0 to 1) | `filters → unsupervised → attribute → Normalize` | Apply. Numeric values are scaled to the range [0,1]. |
| Standardization (z-score) | `filters → unsupervised → attribute → Standardize` | Apply. Mean becomes 0 and StdDev becomes 1. |
| Discretization | `filters → unsupervised → attribute → Discretize` | Set `bins` = 3 and Apply. Numeric attributes become nominal ranges. |
| Nominal to binary | `filters → unsupervised → attribute → NominalToBinary` | Apply. Each nominal value becomes a 0/1 attribute. |
| Remove attributes | `filters → unsupervised → attribute → Remove` | Enter the attribute index and Apply. |
| Remove duplicates | `filters → unsupervised → instance → RemoveDuplicates` | Apply. |
| Sampling | `filters → unsupervised → instance → Resample` | Set `sampleSizePercent` and Apply. |
| Attribute selection | `filters → supervised → attribute → AttributeSelection` | Choose evaluator and search method, then Apply. |

Finally click **Save...** to store the pre-processed dataset as a new `.arff` file.

**Expected Output (labor.arff):** Before `ReplaceMissingValues`, many attributes show a non-zero **Missing** count. After the filter, **Missing: 0 (0%)** for all attributes.

**Result:** The data is cleaned and transformed (missing values handled, scaled, discretized, encoded), making it suitable for mining.

---

## Notes

- Values marked *approximate* depend on the Weka version, random seed and test options, so run each experiment yourself and copy your actual output into your record.
- Screenshots of each Weka output can be added to this repo, for example in a `screenshots/` folder.

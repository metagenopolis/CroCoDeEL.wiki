CroCoDeEL is a tool that detects cross-sample (aka well-to-well) contamination in shotgun metagenomic data.
It accurately identifies contaminated samples but also pinpoints contamination sources and estimates contamination rates.

CroCoDeEL relies on species abundance tables and performs pairwise comparisons.

Let $X = \{x_1, x_2, ..., x_n\}$ and $Y = \{y_1, y_2, ..., y_n\}$ be the abundance of $n$ species in two samples denoted $X$ and $Y$. In this example, $X$ is a suspected contaminated sample and $Y$ the potential source of contamination. 

<img style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 50%;" 
    src="./images/crocodeel_step0.png">
</img>

<h2>Step 1. Detection of candidate points for a contamination line</h2>

Contamination-specific species are necessarily more abundant in the contamination source. Thus, only species present in both samples but more abundant in the potentially contamination source are considered. Graphically, it refers to the set of points above the identity line, which can be formally defined as: 
```math
S_{upper} = \{(x_i, y_i) | i ∈ \{1, ..., n\}, 0 < x_i < y_i\}
```

When contamination occurs the abundance ratio of the species shared between both samples is at least equal to the contamination rate. Graphically, this means that there cannot be a point above the contamination line. Thereby, all species in $`S_{upper}`$ are screened and those with fewer than $`l`$ other species in their upper left quadrant are selected. In other words, a species $s$ is kept if $x_s > 0, y_s > 0$ and there are less than $l$ species $`q_i (i ∈ \{1, ... , l\})`$ where both $`x_s > x_{q_i}`$ and $`y_s < y_{q_i}`$ . These selected species form a set $`S_{candidates}`$.

<img style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 100%;" 
    src="./images/crocodeel_step1.png">
</img>

<h2>Step 2. Detection of the candidate contamination line</h2>

The RANSAC (Random Sample Consensus) algorithm is applied to the points in $`S_{candidates}`$ to search for a contamination line. In our settings, this algorithm iteratively selects random subsets of Scandidates to fit a linear model $`y = x + b`$ where $`b`$ is supposed to be the $`log_10`$ of the contamination rate. Points that fit well are considered inliers, while those that do not are treated as outliers. RANSAC repeats this process a fixed number of times
($`k`$), ultimately choosing the linear model with the highest number of inliers ($`S_{candidate\_inliers}`$) as the best fit.

<img style="display: block; 
           margin-left: auto;
           margin-right: auto;
           width: 20%;" 
    src="./images/crocodeel_step2.png">
</img>

<h2>Step 3.  Extraction of features from the contamination line and its context</h2>

To validate an identified contamination line, nine characteristic features, empirically found as relevant, are calculated from the line itself and the points around it:
- The difference between $b$ and the median of the top-10 abundancies in sample $Y$ having abundancies equal to 0 in $X$. In other words, the distance between the most abundant species specific to the source and the intercept.
- Number of species in the contamination line (number of inliers).
- Average distance of the nearest neighbors for each point on the contamination line.
- Average distance of the farthest neighbors for each point on the contamination line.
- Number of species above the contamination line.
- Spearman's $\rho$  correlation between $X$ and $Y$.
- Average distance of points from the contamination line.
- Ratio: feature 2 divided by the number of shared species.
- Ratio: feature 4 divided by the number of shared species.

<h2>Step 4. Validation of the candidate pattern against a reference model</h2>

The previously described features are provided as input to a random forest model pre-trained with semi-simulated and real data, to classify the current pair of samples as contaminated or not.
- If the model returns a probability above $0.5$, the pair of samples is classified as contaminated. This probability provides a level of confidence. Moreover, contrary to a neural network, the employed model can output decision trees to ensure interpretability of the results.
- If the model refutes the contamination pattern, the candidate species are updated to $`S_{candidates}=\{S_{candidates} \setminus S_{candidate\_inliers}\}`$ because these inliers species candidates fail to evidence contamination. When $\mathcal{S}_{candidates}=\emptyset$, the pair of samples is classified as non-contaminated, otherwise, the algorithm goes to step 2.
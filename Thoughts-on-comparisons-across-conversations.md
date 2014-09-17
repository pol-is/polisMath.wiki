
Imagine a set of N participants and a series of conversations in which most of those participants participated in each conversation.
For any two conversations, we can compute a distance metric between the two conversations as follows:

* Take PCA reductions for conversations A and B, proj_A and proj_B, respectfully
* Consider the [affine transformation] of proj_B, such that the MSE (Mean Squared Error) between the number of participants in common is minimized; let proj_B' be the transformed projection
    * Affine transformations could be limited to translations, rotations, and scaling
* Scale both projections, proj_A and proj_B' such that the variance in the 1st PC is some uniform value, such as 1
* Take the MSE between the resulting two projections, as described, as the distance between the two conversations

We will refer to this as the Distance Minimizing Affine Transformation (DMAT) value.

In effect, this distance metric measures the degree to which two conversations reflect the same distribution of opinions among the participants.
For example, imagine conversations A and B each break up into two well separated opinion groups on two different issues.
Is there a clear association between groups in the two conversations?
Or is there no structure?

## Illustrative example

To further illustrate, suppose one conversation is on marijuana legalization and another is about bee-keeping practices in urban areas.
These are very different conversation topics which wouldn't make sense in the same conversation.
However, one might want to know whether there is any correlation between opinions in one group versus the other.
A high distance between these two conversations would suggest there is very little shared structure in opinions between the two conversations, whereas a low distance would imply that one way or the other, there are some shared patterns about how people feel about the two different topics.

## Statistical significance

Actual statistical significance could be computed by looking at a distribution of such distance values where the assignments between participants were randomized.
If it was found these values varied only insignificantly between conversation comparisons, the significance thresholds could be computed once and used for all comparisons.
Otherwise, the significance evaluation could be performed for each comparison separately.
In this manner, one could determine statistically whether there was any similarity between two opinion groups.

## Cluster analyses

Given the clusterings from two analyses, we can also directly analyze clustering similarity.
In particular, mutual information, and adjusted mutual information can be used to analyze the similarity of clusterings.
These measures can also be used as an alternative to the DMAT measure.
However, while this may have computation cost benefits, it might perform less well in identifying shared structure, as it's possible to construct conversations with highly congruent structure as measured by DMAT, that nonetheless cluster quite differently.

Additionally, the details of relationships between two clusterings can be determined heuristically.
At a given clustering level, the two clusters sharing the most overlap can similar groups of people between the conversations.
For instance, it may be discovered that the pro-legalization and pro-bee individuals coreespond with one another.

## Looking at conversations together as a sort of meta scatterplot

If we take the whole set of pairwise distances between conversations, as obtained by either the mutual information scores or DMAT, we can obtain an MxM distance matrix.
Using [Multidimensional Scaling](http://en.wikipedia.org/wiki/Multidimensional_scaling) (MDS), one can obtain a M' <= M dimensional projection of the conversations, such that the distances in M are as well reflected as possible in the location of points in the projected space.
Using this method, one could obtain a meta-level visualization of how a series of conversation topics relate to one another with respect to how participants tend to vote on them.
The visualization would entail a scatter plot of points, each representing a conversation.
Conversations would be closer together if participants tend to cluster similarly within the two conversations.
Conversations themselves could be clustered together based on this distance matrix, and these clusters could be shown overlaying the dots representing conversations.

Pending reference from Erick


Users may wish to compare the correlation _between_ disparate issues as discussed in separate conversations among a common group of participants.
Supposing conversations A and B each break up into two well separated opinion groups, we may wish to know:
* Whether participants who tend to agree in one conversation tend to agree in the other conversation.
* Whether there is a natural correspondence between opinion groups in one conversation and those in another.
* Given other conversations with the same participants, which conversations share the most structure in how participants responded.

## Projection analysis using PCD

The first step towards a solution to these problems is having a measure of similarity between two conversations.
One approach to this is to directly look at lower-dimensional space projections of participants for shared structure.

Imagine a set of N participants and a series of conversations involving these participants.
We define the Procrustes Conversation Distance (PCD) between two such conversations as the [Mean Squared Error](http://en.wikipedia.org/wiki/Mean_squared_error) of the [Procrustes superimposition](http://en.wikipedia.org/wiki/Procrustes_analysis) of the conversations.
Intuitively, this Procrustes analysis finds the best possible overlapping of the two conversation shapes as defined by participant locations.
The MSE of such an overlapping therefore gives a measure of similarity between the conversations.

## Statistical significance of PCD

Statistical significance of a PCD measure could be determined by looking at a distribution of such values when participant assignments are randomized.
The fraction of such randomizations leading to PCD values _less_ than the actual PCD value is a P-value and suitable for standard statistical analysis.
If it was found these values did not vary significantly between conversation comparisons, the significance thresholds could be computed once with a large number of randomizations, for greater accuracy and lower computational load.
Otherwise, the significance evaluation could be performed for each comparison separately.

## Cluster analyses

Given the clusterings from two analyses, we can also directly analyze clustering similarity.
In particular, [mutual information](http://en.wikipedia.org/wiki/Mutual_information), and [adjusted mutual information](http://en.wikipedia.org/wiki/Adjusted_mutual_information) can be used to analyze the similarity of clusterings.
These measures can also be used as an alternative to the DMAT measure.
However, this may perform less well in identifying shared structure, as it's possible to construct conversations with highly congruent structure as measured by DMAT, that nonetheless cluster quite differently.
On the other hand, they may present advantage with respect to uncovering relationships as described in the next paragraph.

Assuming that strong clustering correspondences are found, the details of these relationships can be determined heuristically.
The opinion group clusters identified as having the greatest participant overlap can be identified as representing opinions that correlate across topics within the participant group.
Labelling of group clusters via interfaces described in [reference] allows for the results of these analyses to expose these relationships as such.
For instance, it could be displayed that pro-legalization and pro-bee opinions correspond with each other.

## Visualization meta-opinion space

Given M conversations with overlapping groups of participants, meta analysis could be done at the level of all such conversations to determine the meta-structure of conversation shapes.
The basis of this would be an MxM distance matrix, using either the PCD or a mutual information index.
(Note that this measure is not a distance metric, but rather a similarity measure, which must be transformed to obtain a distance metric).
Using [Multidimensional Scaling](http://en.wikipedia.org/wiki/Multidimensional_scaling) (MDS), one can obtain a M' <= M dimensional projection of the conversations, such that the distances in M are as well reflected as possible in the location of points in the projected space.
This has strong analogy to the methods of PCA used to analyze individual participants in a conversation.
Using this method, one could obtain a meta-level visualization of how a series of conversation topics relate to one another with respect to how participants tend to vote on them.
The visualization would entail a scatter plot of points, each representing a conversation.
Conversations would be closer together if participants tend to vote and cluster similarly within the two conversations.
Conversations themselves could be clustered together based on this distance matrix, and these clusters could be shown overlaying the dots representing conversations just as in the main visualization.
By exposing the specific opinion group correspondences underlying these relationships, users could build annotations of what various meta issues are driving the behaviour in different topics of discussion.
For example, it might be found that one group of conversations shared similar voting structure based on social liberalism versus conservatism, whereas another group of conversations were driven more by economic values.



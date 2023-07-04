
## Token Minting
Token minting in the Jsonic ecosystem occurs at Solstice upon successful creation of a main-chain block. The amount and value of tokens to mint and assign, is determined with the DAO valuation method (explained in section 4.2) which is similar to the PageRank method in terms of the use of Spectral Graph Theory applied to B2B transactions. This token minting process ensures that the creation of new tokens is tied directly to the economic activity within the Jsonic ecosystem, promoting a stable and sustainable token supply. 

## DAO Valuation Method
DAO valuation method is based on the proprietary DAO business ranking method. The method analyzes the links created via transactions, among DAOs, and assigns a rank value to each DAO in the network. The rank value assigned to each DAO becomes one of the factors to determine the amount of tokens to issue to the DAO at Solstice, because it makes sense to reward a DAO having higher reputation within the network.

Present approach to determine business ranks of DAOs looks at the structure of interconnectivity amongst members in the Jsonic network. The structure of interconnectivity can be stored on a database in the form of a matrix, where element $[i, j]$, i.e. element in i<sup>th</sup> row and j<sup>th</sup> column of the matrix, in the matrix indicates the presence of a connection between DAO $j$ and DAO $i$.

An example of a connectivity matrix used to describe the interconnectivity among DAOs in the Jsonic network is as follows. For illustrative purposes, suppose the universe of the Jsonic network consists of only five DAOs namely D1, D2, D3, D4, and D5. Following are the linkages among the DAOs, where a linkage between two DAOs means there’s at least one transaction recorded between the two DAOs.

D1 has a linkage to D2, D3, and D4.  

D2 has a linkage to D1 and D4.  

D3 has a linkage D1, D4, and D5.  

D4 has a linkage to D1, D2, D3, and D5.  

D5 has a linkage to D3 and D4.  

In the example, this interconnectivity is described by the matrix M:

$$\begin{bmatrix}
    0&1&1&1&0\\
    1&0&0&1&0\\
    1&0&0&1&1\\
    1&1&1&0&1\\
    0&0&1&1&0\\
    \end{bmatrix}$$

Thus, the Jsonic network can be represented by a graph G, where each node of graph G corresponds to a member of the network. If DAO-1 and DAO-2, who are members of the network, are linked to each other, there is an arc between nodes representing DAO-1 and DAO-2 respectively. On the other hand, if two DAOs are not linked to each other, then there is no arc between nodes representing them. In the inter-connectivity matrix M, also known as Adjacency matrix of graph G, element $[i, j]$ is denoted by $M_ij$. $M_ij$ is equal to 1 if there is an arc between node $i$ and node $j$, otherwise $M_ij$ is equal to 0.

When we divide all the elements of $i$<sup>th</sup> row; the matrix M by sum of elements in the $i$<sup>th</sup> row, we get a normalized Adjacency matrix P. Thus, sum of all elements of each row of matrix P equals 1. For graph inherited from the network illustrated by Figure 3 the normalized Adjacency matrix P is

$$\begin{bmatrix}
    0& 1/3 & 1/3 & 1/3 &0\\
     1/3 &0&0& 1/3 &0\\
     1/3 &0&0& 1/3 & 1/3 \\
     1/3 & 1/3 & 1/3 &0& 1/3 \\
    0&0& 1/3 & 1/3 &0\\
    \end{bmatrix}$$

In the following a method to predict the business ranks of a given DAO X, using information gathered from the linkage structure of the network graph G, and the profile information of other DAOs in X’s network is described.

The process can be understood as rank vector propagation through the graph G. The rank vector of a node is calculated using the rank vectors of the neighboring nodes, which in turn are calculated using the rank vectors of their neighbors. The following provides a mathematical realization of the procedure equivalent to the explanation described above, but provides a more direct and concise characterization of the procedure.

For each node $j$, we define a rank vector $x^j$ consisting of probabilities ($x^j_1$, $x^j_2$, $x^j_3$,…, $x^j_n$) where summation over the subscript yields 1. Since the value of a component of a rank vector $x^1$, of a particular node, say node 1, depends upon its neighbor in the graph, say node 2, we define another score associated with all the nodes which determines how much they contribute to their neighboring nodes. This score is associated with the node $j$ is called the contribution statistic $x^j$. This statistic represents a measure of how much a particular neighbor of node $j$ contributes to the value of each $x_k^j$. We define $x_k^j$ as the weighted average of all $x^i_k$ of neighboring nodes $i$.

Hence,

$$x^j_k = \sum_{i{\varepsilon}NBD(j)}\frac{x^j_k}{|Nbd(j)|}\tag*{...(1)}$$

$Nbd(X)$ is a set of DAOs that are linked to DAO $X$ in the network. In terms of graph theory, $Nbd(X)$ is a collection of nodes, each of which has an arc connecting to node $X$. $|Nbd(X)|$ is the number of arcs going out from the node $X$ i.e. number of elements in the set $Nbd(X)$. Thus, $|Nbd(X)|$ corresponds to the degree of the group $X$ and may also be written as $deg(X)$.

The _contribution statistic_ $y^i_k$ of the node $i$ depends recursively on the rank vector components $x^i_k$ of all its neighbors. The contribution statistic seeks to normalize the probability distribution and match it to a preset value $P$.

The method predicts the probability of a node having a particular rank value that is not known for the DAO represented by the node. The desired probability is represented by $x^u_j$ for node $j$. The method takes into account the nodes for which the particular rank value is provided by the DAO represented by the node, by assigning a probability score of 1 or 0 to $x_i$ for nodes $i$ with known rank values depending upon whether that rank value is possessed or not. For such nodes the probability is denoted by $x^k_i$.

For a given rank value, if the probability scores for all the nodes in the network are combined, we get a vector $x_i$. It can be seen that:

$$x_i = x^u_i + x^k_i$$

Therefore, from the above equation (1):

$$x_i^u = \frac{1}{deg(i)} \sum_{j\epsilon{Nbd}(i)}^{}y_{j}$$

$$x_i^u = \sum_{j=1}^{n}M_{ij}.y_{j}$$

In Vector form, this is equivalent to

$$x^u = My \tag*{...(2)}$$

The contribution statistic seeks to normalize the distribution of the particular rank value according to a predetermined distribution p. Therefore,

$$y_i + \sum_{j=1}^{n}A_{ij}.x_{j} = pd_{i}$$

Where $d_i$ represents the number of linkages connected to node $i$. Which is equivalent to:

$$y_i + \sum_{j=1}^{n}A_{ij}.x_{j}^{u} + \sum_{j=1}^{n}A_{ij}.x_{j}^{k}  = pd_{i}$$

In Vector form this is equivalent to:

$$y + Ax^u + Ax^k = pd$$

Therefore using (2):

$$(AM+1)y=pd-Ax^k\tag*{...(3.1)}$$

A Gaussian Reduction algorithm can be used to solve 3.1 efficiently. We call the solution S. The solution S is coupled with the actual rank data, i.e. from the profiles where the rank values are known for sure and need not be predicted. The known data about a particular rank vector component can be represented in the form of a vector vk, having N components, one for each DAO.

## Method for Evaluating Relevance Score

The following is a Graph Theoretic Method for evaluating relevance score of a given transaction with a given DAO by evaluating probability of the transaction to be performed by said DAO.

The said probability can be influenced by the following factors:

1. The first factor is the probability of transition from a previous transaction to the current one (as empirically observed from the transaction behavior of the said DAO and other DAOs). For example, given that a DAO last recorded on an invoice for Brand-1 of toothpaste, it will be very probable that he/she will record on an invoice for Brand-2 of toothpaste. It is important here to note how it would be possible to decide whether two such brands have such a feature in common (both of them being popular brands of toothpaste). The answer lies in the behavior of all members of the relationship network. If many DAOs transact invoice-2 after they transact invoice-1, it is highly probable that the two invoices are related as in the preceding example. This is how such information about common features between two invoices can be indirectly found from DAO behavior.

2. The second factor is the correlation of a DAO with the other DAOs. Suppose DAO1 and DAO2 be two of the DAOs from a relationship network. This correlation in terms of transaction behavior can be found by calculating the ratio of the number of transactions that DAO1 and DAO2 both transacted, to the number of transactions that DAO1 or DAO2 individually transacted. This factor takes into consideration the fact that although a large number of DAOs may have transacted two transactions in sequence, thereby increasing the probability of transition mentioned in the first factor, yet it does not necessarily translate into a similar probability of transition for the given DAO; as the said large number of DAOs may have a behavior totally unrelated to the given DAO.

    For example, DAO-1 has transacted on invoice-1 earlier, and there are about 100 DAOs who have transacted invoice-1 followed by invoice-2, but invoice-1 is the only invoice they have transacted that is common with the invoices that DAO-1 has transacted. If one considers only the first factor, the probability of DAO-1 transaction on invoice-2 would increase. But since the 100 DAOs are not correlated to DAO-1 in that they do not have a large number of transacted invoices in common, their influence on the said probability should decrease. Therefore we take into consideration a factor of correlation between two DAOs. For example, if DAO-2 and DAO-3 have a lot of invoices they have transacted in common; DAO-3 will influence DAO-2’s probability of transition from a previously transacted invoice to the current one more than other DAOs.


3. The third factor we take into consideration is the nearness of other DAOs to the said DAO in the relationship network. Continuing with the previous example, we can see that DAO-3 should influence DAO-2’s decision of transaction the invoice more if he is an associate of DAO-2 rather than if he was an associate of an associate of DAO-2.
   
    Said probabilities are calculated by accessing the invoice database D, which consists of lists of invoices transacted by each DAO of the relationship network and which is stored in the merchant's device’s memory.


    Step 1. From the Invoice database which corresponds to the invoice interaction history data 134 shown in Figure 1, find the invoice that DAO X transacted last and call this invoice B.


    Step 2.1. Prepare a list of DAOs who transacted on invoice $A$ and call it $L_A$.

    Step 2.2. For each DAO $x{\varepsilon} L_A$, from the relationship network graph G, find the Shortest distance between $x$ and $X$, call it $d_x$.

    Step 2.3. For each DAO $x{\varepsilon} L_A$, from the relationship network graph G, find the shortest path between $x$ and $X$, let its length be denoted by ${\lambda}$. Let $M$ denote the Adjacency-matrix of graph G.
    Compute $M_{\lambda}$ and let $n_{\lambda}$ denote its $(i,j)$<sup>th</sup> entry, where $x$ is the i<sup>th</sup> node and $X$ is the j<sup>th</sup> node in the Adjacency matrix M. Here $n$ denotes the number of paths of length ${\lambda}$.

Similarly, find $n_{{\lambda}+1}$ and $n_{{\lambda}+2}$ from $M_{{\lambda}+1}$ and $M_{{\lambda}+2}$.

Compute:

$$S_x=\frac{1}{\lambda}\left[\sum^2_{k=0}\frac{1}{\lambda+k}*n_{\lambda+k}\right]$$

Here $S_x$ is a metric denoting the strength of the linkage between $x$ and $X$.


Step 3. From the Invoice-database calculate

$$P_{BA}\ = \frac{Number\ of\ invoices\ for\ item\ A\ after\ invoices\ for\ item\ B} {Number\ of\ invoices\ for\ item\ B}$$

Step 4. For each DAO $x{\varepsilon}L_A$, find

$$P_{x,X} = \frac{Number\ of\ invoices\ between\ x\ and\ X} {Number\ of\ total\ invoices\ by\ x\ or\ X}$$

The desired **relevance score**:

$$R_{XA}=\frac{1}{|L_A|}\left[\sum_{x{\epsilon}L_{A}}P_{xX}*\omega(d_x,S_x)\right]*P_{BA}$$

Where ${\omega}(d_x, S_x)$ is a weight function depending on distance of $x$ from $X$, and strength of linkage between $x$ and $X$.

$$Token\ value\ allocated\ at\ Solstice= Relevance\ Score\ *\ Value\ of\ Invoices\ in\ the\ block$$

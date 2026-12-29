---
layout: post
title: "Synergy of the Brain with Information Theory"
date: 2026-12-01
categories: complex
---

Brain is one of the most complex systems in the human body. The meaning of complex system relies on emergence and synergy. With the help of graph theory which explains source and sink pairs developing a connectivity. Standard functional connectivity only relies on nodal pairs or establish connection between only two regions. But pairwise (bivariate) statistical correlation does not give use the whole view of the information exchange while inferring the multivariate information. 

Network neuroscientist modelled brain for almost three decades with pairwise functional connectivity. But complex system as we know is a combination of three or more nodal deployment which can be neural computation, consciousness, and the brain's balance between segregation and integration between nodes. 

With the help of [Williams and Beer's Partial Information Decomposition](https://arxiv.org/pdf/2508.05530) and [Rosas et al.'s O-information](https://arxiv.org/html/2402.09090v1), information theory helped to extract information or from the top relation/correlation between multivariate dependencies into redundancy and synergy. Mathematically, O information ($\ohm$) was derived using the TSE complexity and geometric information was extracted to understand the system if it is redundant ($\ohm > 0$) or synergic ($\ohm < 0$). An experiment on 200 cortical nodes on human subject fMRI dataset applying closed form Gaussian estimator of O-information alongside random sampling and simulated annealing. This discovered map and characterized the synergistic ensembles across cerebral cortex. [see here](https://www.nature.com/articles/s42003-023-04843-w)

> Now the explanation will get trickier. 

## From Uncertainty to O-information

The study used 200 cortical nodes and analyzed the brain BOLD activity. Canonical subsystems like classic large-scale networks (Visual, Somatomotor, Dorsal/Ventral Attention etc) is a strong proof of pairwise functional connectivity. A within node BOLD activity is extremely redundant meaning no groups from a canonical subsystem can ever be synergy dominated. There are irreducible core is the minimal set of nodes truly require to sustain its synergy. If removing a node causes O-information to rise (less negative), that node is the irreducible core. If it becomes more negative, that is just a redundant bystander. 

Before measuring regions, the paper built the basic from basic information theory. 

**Shannon Entropy:**
$$H(X)= - \sum P(x)\log_{2}P(x)$$
$H(X)$ measures how unpredictable the brain region X is. If the region does the thing as expected $H(X)=0$. 
This is the basis of the information and correlation of the regions. 

**Total Correlation**
$$TC(\mathbf{X}) = \sum_{i=1}^N H(X_i) - H(\mathbf{X}) = D_{KL}\!\left(P(X_1, \dots, X_N) \,\Big\Vert{}\, \prod_{i=1}^N P(X_i)\right)$$
Total correlations actually compare how N regions would look if acted independently $\sum H(X_i)$ against the actual uncertainty of the whole group together $H(X)$. The KL Divergence explains the surprise or deviation from the expected outcome. Total correlation is huge if there are high redundancy between nodes. 

**Dual Total Correlation**

$$DTC(\mathbf{X}) = H(\mathbf{X}) - \sum_{i=1}^N H(X_i \mid \mathbf{X}_{-i})$$
The difference between the uncertainty of the whole system $H(X)$ and the residual entropy of each region. This is not like TC rather DTC explains how regions share rich and trivial structure. 

**O-Information (Organizational Information)**

$$\Omega(\mathbf{X}) = TC(\mathbf{X}) - DTC(\mathbf{X})$$
This is the comparison between regions to come out as a redundant or synergistic relation. If TC is greater, the system is redundant. If the opposite, then it is a synergy dominated. 

**TSE-Complexity**
A healthy brain needs specialized local modules that still integrate with other parts. TSE only substracts $i$ regions from integrated and their coordination spread evenly to the actual integration of the subsets. 

**Exogenous Information (S-Information)**

$$\Sigma(\mathbf{X}) = TC(\mathbf{X}) + DTC(\mathbf{X}) = \sum_{i=1}^N I(X_i; \mathbf{X}_{-i})$$
**Intuition (Fast Shortcut for Complexity):** Instead of subtracting $DTC$ from $TC$, adding them together sums up how much each individual region shares with the rest of the group. The authors show $\Sigma(\mathbf{X})$ tracks full $TSE(\mathbf{X})$ complexity with $>0.99$ accuracy without requiring exponential computation.

#### Pairwise FC vs Gaussian Estimator

Why does pairwise functional connectivity miss synergy completely? The distinction becomes unmistakable when we compare a redundant broadcast against a synergistic integration across just three cortical regions $(X_1, X_2, X_3).$

The graphs below tried to observe uncertainty test among three regions. 

![](/assests/oinfo1.png)

Pure synergy can only be able to detect with 100 percent certainty if and only if $X_{1}$ and $X_{2}$ has high and low (opposite values). This acts like an XOR gate. However, for pure redundancy, the regions all must copy one another for high and low threshold values such as (0,0,0) or (1,1,1).

![](/assests/oinfo2.png)

Comparing with the gaussian estimator: The synergistic triad and the redundant synchrony. 
![](/assests/oinfo3.png)
![](/assests/oinfo4.png)

So, what does synergy actually means? It means losing one regions collapses the whole structure. PID or partial information decomposition could attempt to understand the tug-of-war between the redundant and synergistic dominance. But it has some problems. First, it cannot count over 5/6 regions and redundancy was a real issue. *O-Information* bypasses this using two things. First is the TC (total correlation) which rises with more redundant information and DTC (dual total correlation) which captures information shared across multiple variables without copying them globally. 

However, the whole goal was to geometrically illustrate the O-information with TSE complexity which was the mathematical basis of segregation and integration for information nodes and subsets. Researchers tried to observe the change of the system with removing one node from the network. Which followed a TSE integration curve. 

![](/assests/oinfo5.png)

Smaller subsets hold little integration on their own; most structure appears only in the full N-node whole. Removing any single region causes an outsized drop C(X) > TC/N, making Ω negative.

![](/assests/oinfo6.png)
 
Shallow drop at N − 1 reflects redundancy. Because information is copied across many nodes, removing a single element barely reduces the integration of the remaining N − 1 nodes (C(X) < TC/N), yielding positive Ω.


## Subset size grows, synergy drops

Although the full 200-node cortex is dominated by redundancy, randomly sampling smaller subsets of 3 to 16 regions uncovers a vast reservoir of ensembles with negative O-information. As subset size increases, the percentage of synergistic subsets falls sharply—reaching just **0.41%** at 10 nodes. Yet because there are over 2.25 × 10¹⁶ ways to choose 10 regions from 200, that tiny fraction still translates into roughly **9.23 × 10¹³** distinct synergistic subsystems.

Random sampling rarely hits the true minimum of O-information in a space of trillions of combinations. To locate maximally synergistic subsystems, the researchers ran 5,000 iterations of **simulated annealing** for every ensemble size from 3 to 30 nodes.

![](/assests/oinfo7.png)

As 10 nodes was the ultimate threshold, crossing the line would mean increasing number of reducible nodes. That only indicates the redundant information being checked at the system. 

![](/assests/oinfo8.png)
![](/assests/oinfo9.png)

### Finding

As we almost touching the line of conclusion we can say that, no single node alone can actually achieve synergy. The 7 canonical subsystems in the study tried to see the connection between the nodes. Among 20,000 sampled subsets to a single canonical subsystem, neither any of those showed negative O-information. This shows strong redundancy. Regions together only improved the synergy and O-information drastically dropped to negative side of the pole.  

![](/assests/oinfo10.png)

### Conclusion

Pairwise FC was blind towards the higher order synergy. The study removed the bindings of pair and hopped into multivariate system and checked for abundance of synergy in the systems. Previously, to calculate beyond the 5/6 regions PID method exploded drastically, could not handle the information anymore. With gaussian estimator, the research team can analyze upto 30 regions in the human brain and follow redundancy. This study also proved that with TSE complexity, a synergistic system loses its synergy if one of the subset is removed from the network. But, TSE is computationally complicated and grows superexponentially which is untraceable. The closer competitor can be S-Information which has near perfect correlation. This makes the estimation scalable. 

### Sources
[# Multivariate information theory uncovers synergistic subsystems of the human cerebral cortex](https://www.nature.com/articles/s42003-023-04843-w)

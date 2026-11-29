---
title: Article Data Mining
---

# Article

## L4: More data means less info. Explain this sentence.

While we could think more data means more information, this is not forcibly true. Stats must have a meaning to bring a new information. If they dont, we increase the computing power needed to treat them (even id its price is at an all time low). If we take, as an example, stats from a grocery store : in a small stall, where products are unique, those stats could help the stall's owner can now how to handle his stocks. But for a big supermarket, with all the references, prices, quantities, you can't do anything with thoses numbers, even with all of them. 

## What is Data Mining?

Data mining is the analysis step of the **Knowledge Discovery in Databases (KDD)** process. It uses statistics, machine learning, and pattern recognition to discover non-obvious patterns, correlations, anomalies, and predictive models within large, complex datasets.

## What is a Genetic Algorithm

A Genetic Algorithm is a heuristic search and optimization algorithm inspired by Charles Darwin’s theory of natural evolution. Operating within artificial intelligence, it iteratively tests a population of candidate solutions against a fitness function, applying biological operators like selection, crossover (recombination), and mutation to evolve increasingly optimal solutions over successive generations.

## What does OLTP stand for and what is the connection between OLTP and the article ?

OLTP stands for **On-line transaction processing**. It is use to handle a lot of data and store it in databases, using **short** transactions (SQL queries such as `INSERT`, `UPDATES`, `QUERIES`...)
In the article, OLTP is used to generate this kind of databases. 
In the article, OLTP is used to generate this kind of databases. Data is later extracted and structured as binary trees for analysis.

## What are the two mining techniques mentionned at the beginning of the article ? How are they different ?

The two mining techniques are **Prediction** and **Knowledge Discovery**.

- Prediction focus on existing data to forecast future outcomes from modles (like linear regressions) -> *What will happen next?*
- Knowledge Discovery looks for unknown patterns, relationships or structure within existing data -> *What pattern is hidden inside the data? What data could we create?* 

## What are decision trees?

Decision trees are a way to store data using a tree structure. Each data is bound to another thanks to an edge, and make, at the end, a tree structure with one "big" data being the central point of the tree (also called **root**). Those trees are labeled, both on nodes & edges. A decision is then made depending on multiples factors : this decision is the path that will, according the the factors, be possible and lead to a leaf.

---

## What is the relative position of a node in a binary tree?

> Objects are classified by following a path down the tree, taking the edges corresponding to the values of the attributes in an object

## What does fitness means for a binary tree?

> 3.5. Fitness of trees

Fitness is a real number indicating if a classification tree is relevant or not.

## Describe how binary trees are represented in this article.

Each tree contain:
- at least a leaf
- can have internal (also called non-terminal) nodes with **two or more** child nodes.

Nodes contains *splits*, mathematical operations applied to each child's value and shown on the edge label.

## How is a complete tree defined in this article?

We will call a tree of height $n$ where the paths from the top node to every leaf node all have equal length $n$ a complete (binary) $n$-tree.

*En français : le sous arbre gauche et le sous arbre droit ont la même hauteur (récursivement)*

## What does AID stands for? How does it work?

AID stands for **automatic interaction detection**.

> The AID-technique is a mechanical, or automatic, system that mimics the steps taken by an experienced data analyst to determine strong data interaction effects.

We choose a list of *predictor variable* and apply the strongest one to make two classes, and then repeat, to build a binary tree.

## Describe the issues with AID in this article.

The original AID is too agressive: it find relationships with everything, sometime linking thinks that where just correlated by chance. *So it's harder to separate meaningful from meaningless relations.*

Furthermore, some other key issues can be spotted:

1. Require a large data sample
2. The technique does not take correlated variables into consideration. Some links could be wrong.
3. 

## What is a genetic operator? Name 3 of them. 

Generic operators are tools used into code of genetic algorithm. They take the best(s) candidate from a generation and apply algorithms to them to create a new generation, hopefully better.

The three of them are **cross-over**, **switch** and **translocation**.

## Describe how the **cross-over** operator work

The cross-over operator take two (hopefully the best) trees and switch two sub-trees, in a specific scenario :

1. Both subtrees need to be in the same relative position, eg left one. *So it can't be a root neither a leaf node.*
2. Subtrees must be differents
3. *The size of the tree must be preserved*

## Describe how the **switch** operator work

The switch operator take a tree (and a specific node) and reverse the order of the two child subtrees. Negative became positive and vice-versa (or left and right, depending on the vocabulary used).

## Describe how the **translocation** operator work

Same as crossover, but inside the same tree. Same level required.

## Explain a problem encountered on previous genetic algorithm on binary trees 

> ✨ AI Generated

Previous implementations of genetic algorithms on binary trees—as well as the classical decision tree algorithms they aimed to improve—encountered several key problems:

### 1. Destruction of High-Fitness Trees by Unrestricted Operators

Earlier genetic algorithm implementations on binary trees (such as those by Van Hove & Verschoren or standard Genetic Programming) used **unrestricted genetic operators**. Because their crossover and translocation operators randomly exchanged subtrees without imposing structural constraints, they frequently disrupted existing tree structures. As a result, crossing two high-fitness parent trees often produced two low-fitness offspring rather than preserving good building blocks.

### 2. Inefficiency of Absolute Fitness Functions

Early GA attempts tried to optimize the physical shape of the decision tree by using an **absolute fitness function**, which evaluated structural attributes like height, width, or symmetry. Experimental testing showed this approach was very inefficient: the algorithm wasted significant computational power attempting to determine the optimal tree shape rather than focusing on finding the optimal node content. (The authors resolved this in `genAID` by keeping the tree structure fixed as complete binary trees.)

### 3. Shortcomings of Traditional Non-Genetic Decision Trees (AID)

Classical decision tree techniques like **AID (Automatic Interaction Detector)** suffered from major structural flaws that genetic algorithms were introduced to fix:

- **Over-aggression & Spurious Relations**: AID was overly aggressive at finding relationships, often identifying chance or meaningless dependencies while ignoring correlated variables.
- **Instability Across Samples**: Multiple samples taken from the very same population frequently resulted in drastically different explanatory tree structures.
- **Sensitivity to Asymmetric Variables**: Asymmetric dependent variables caused the algorithm to repeatedly split off tiny sub-groups, while asymmetric predictors lost predictive power.

## What is a reproduction operator? Why does the given family represent a probability?

The probability function is $p(A) = \frac{f(A)}{\sum_{B \in T} f(B)}$. As the Probabilities Sum to 1 & values are bounded between 0 and 1, its' indeed a valid probability.

The **reproduction operator** is the selection mechanism that uses this probability function to pick candidate parent trees for the next generation.

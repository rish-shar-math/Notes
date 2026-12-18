01-25-09 23:27
Tags: 
#Motivation 

---
### What is Algebraic Topology all about? 

There must be several ways of introducing Algebraic Topology, but one very standard path for a newcomer that I know of (admittedly the only one known to me), that I followed when I first made acquaintance with this subject is the following question: "How many holes does a sipping straw have?"

Note that even before we go on to discuss the possible answers to this question, one would notice that we don't need to worry about the shape of the straw for this question to make sense in our minds. Indeed, all we care about is that it is a hollow cylinder, which may be twisted in certain unearthly ways or have a non uniform diameter along its length, be it made of paper or plastic, all this doesn't affect the answer to our question (although unbeknownst to us at the moment). 

This also encapsulates the kind of questions we ask in Topology in general. Questions that do not distinguish between an object and its so called "continuous" deformations. So the "topology" of an object really just encapsulates the data of it as a shape that can be stretched, sheared and compressed, etc, but is not allowed to be torn or ripped apart.

Now coming back to the question at hand. I imagine that most people have two kinds of answers to it. Some say there are two holes, one at each end of the straw. Some say there is just one hole extending all the way through the straw. But if we keep the previous discussion in mind, we know that the number of holes doesn't depend on the shape of the straw. In particular, I could shrink the straw along its length until it is basically a ring, in which case I think most people would agree it has only one hole. 
But again this is all very much dependent on perspective and not very precise and we are mathematicians, who have a compulsive need to find a single truth because our brains can't handle subjective truths that well. So let's rigorise the idea of a hole to answer this question better.

### What is a hole in a space?

Strictly speaking, if we are considering this straw as a mathematical object, we can make use of ambient spaces that the object sits inside to define what a hole is. Standard practice is to imagine it sitting inside $\mathbb{R}^{3}$. 
We can proceed with this and come up with a satisfying definition for a hole but it wouldn't necessarily extend to other shapes of interest. We don't know (yet) that any arbitrary shape that I have can sit inside some $\mathbb{R}^{n}$! And even if it did, it would be far neater to not require that at all and have a definition that makes no use whatsoever of an ambient space.

This is what we shall do. Imagine you're a bug living on the straw. You're so tiny that the straw is all the world you've ever known. You have a piece of string that you tie around the circumference of the straw. You can move the string around as long as it is in contact with the straw at all times. No matter how hard you try, you will never be able to contract the string onto a single point. 
Of course this needs mathematical proof but we are only toying with ideas so let's leave that for later.

This sort of a thought experiment actually gives the idea of defined holes intrinsically. Basically if there is a hole in a space, and I draw a continuous loop around that hole, there is no way for me to continuously deform that loop such that it collapses. Doing so would require the loop to pass _through_ the hole, but there is nothing there to pass through! 

Rigourising this idea leads us to:
- [[Homotopy]]
- [[Homotopy Equivalence]]
- [[Fundamental Group]]

Essentially, the "hole" in the straw can be captured by these "homotopy classes" of loops living on the straw (which is just a fancy way of saying two loops are the same if you can deform one to the other). These homotopy classes actually form a group by concatenation.
For instance, you could wind the string around the whole once or you could wind it around twice, adding those up via concatenation would mean a new loop going around the hole three times. You can reverse the direction as well and makes sense of loops going around -1 times!
Eventually you arrive at the result that this group is just isomorphic to $\mathbb{Z}$. And _this_ I claim is what the number of holes is in a straw is. (Actually there are more ways to talk about holes, which result in actual numbers instead of groups, but this is a good starting point. For example look at the [[Genus]] of a space.)

There is a generalisation of the fundamental group called 
- [[Homotopy Group]]

One that is easier to work with is called 
- [[Homology Group]]

### Where to go from here? 
TODO Table of contents

---
# References:

## Ring Transition Plan
It’s useful to think of ring topology updates as transition plans. A plan is formulated that describes what `needs to be done` in order to transition from the original ring state(topology) to the final ring state.

This can involve 1 or many different notes. For each of those nodes, the list of tokens they should own in the final ring is specified. This can be an empty list of tokens if you wish to remove that node from the final ring. It can also be a list of new tokens, if a node is going to join the ring or is perhaps upgraded and can take more work so more it can serve more ring segments, it can be a list that includes all current tokens except a few (because the node has been downgraded). You get the idea.

For example, suppose you want to transition from the current ring, and the transition involves 4 nodes, A, B, C, and D

```
A: from [10, 20, 50] to []
B: from [] to [120, 200]
C: from [55, 80] to [80, 170, 250]
D: from [135, 155] to [135]
```

Node A is going to leave the ring (it will have no tokens after the transition is completed). Conversely, node B is joining the ring — after the transition it will have two nodes in the ring.  
Node C will release token 55 and will acquire two new tokens, 170 and 250. Node D will acquire release one token, 155 and will  have one token in the final ring.


Instead of thinking those as individual, distinct operations, and processing them as such, it is optimal and preferable to think of them as one, so that the plan formulation will take into account the current ring segments ownership, the final ring ownership, and ring segments overlap in order to describe the least possible data transfers required to accomplish the transition. 

Imagine if you had to execute those operations in sequence. You ‘d need one to wait for the other, and you ‘d also need to potentially transfer a lot more data than needed. For example, if, based on the above example, B would become responsible for ring segment (150, 200], you would transfer that data to it, and then when node C would acquire token 170, node B would likely instead become responsible for (170, 200] - so you ‘d have transferred content of (150, 170] for nothing.  This is a simple example, whereas in practice executing those steps in sequence would mean orders of magnitude more time, resources required, and unnecessary data transfers.   
In addition to that, having such a plan allows for other optimisations, like the one described below.

Suppose you are building a KV datastore, and you have a transition plan. The plan is effectively a list of:
`ring segment, destination, list of replicas`,
whereas “ring segment” is the ring segment that describes the data to transfer(e.g all rows where the key token is within that segment), destination the node to receive that content, and list of replicas is 1 or more nodes that can provide that data to the destination.  

To do this, in this hypothetical data store implementation, you would for example build a file on one of the source replicas, that contains all rows that whereas their key is within the ring segment, and then stream that to the target. That would work fine. However, what if there are many different ring segments that one node would be able to serve to one or more replicas?  

Then, instead of generating one file for each of this segments on the replica by scanning all rows for each of those files, you could instead scan all replicas rows once, and for each row, check if it matches a ring segment for one of the destinations, and store the row in the file for that destination. So you would essentially build multiple output files by going through the rows once, as opposed to building them by going through the rows however many ring segments the replica was asked to stream to a destination.
  
This is possible with the plan because, unlike with sequential execution, you have the complete list of all transfers required to accomplish the transition.

## 




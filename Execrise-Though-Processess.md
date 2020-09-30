### Exercise 1
**Input:** GET request to `https://[FQDN]/api/user`\
**Output:** { "name": "<NAME>", "token": "<TOKEN>" }

##### Thoughts
It appears to me that there isn't a need for a DB from the specification (as we are just returning a constant `user` (singular)), however just as a precaution I have created a service for it just in case. I suspect that in a normal environment we would need to communicate to a DB to authenticate users, hence the service\
In theory, one could just hard code it directly in the controller

### Exercise 2
**Input:** GET request to `https://[FQDN]/api/sort?sortOption=[VALUE]`\
**Output:** The response from <https://<FQDN>/resources/products> and <https://<FQDN>/resources/shopperHistory> ordered by the query param supplied
  
##### Thoughts
The idea here was to use the IComparer/Comparer Classes and Interfaces to define the order of which to sort the products by, which is what I have done.
I have use Dictionaries where I can when I need constant-time access

### Exercise 3
**Input:** POST request to `https://[FQDN]/api/trolleyTotal`\
**Output:** Lowest cost for that trolley
  
##### Thoughts
I thought this problem was very interesting :) (On later passes I noticed that this could leverage an interpreter like pattern to evaluate the lowest trolley price)\
Initially, my thoughts were to start with the base case (where I don't have any specials) where the lowest total is just the sum of all the products in the cart. Then I considered one `special`, followed by two then three to which I came to the realisation that this problem is about which `special` to apply when.

For simplicity and as a (moderate/first solution) a `greedy` algorithm was used, where at each step we apply the most cost-saving `Special` on the Trolley. 

The steps essentially look like this:
- Calculate the savings of each `Special`
- Order `Specials` by ones that give us the most savings first
- While I can still apply a `Special`, \
-- Apply the `Special` and remove those items from the trolley and add the `Special`'s price to the trolley total\
-- Repeat until there are no `Specials` that I can apply (this can be true for 0 or more items in the cart)
- Add up all the remain items in the trolley that are not bound by a `Special` and total the trolley's total
- Return the trolleyTotal

On multiple passes analysing the algorithm, there was the possibility that a lesser total could be reached if we were consistently re-evaluating the sum of `specials` but that would very quickly become a difficult problem. Similar to the branching paths on the state tree of the travelling salesman problem, there would be different nodes one could arrive on in the state tree should we choose to apply `special 1` instead of `special 2`, of which each one of those would have another set `specials` to apply, moving us further down a level on the state tree (ie applying `Special 1` then `Special 2` could be different from applying `Special 2` then `Special 1`, and each would be on different branches in the state tree with their own children nodes to traverse). This could very quickly exceed memory limits so one would probably start to look at more efficient ways of exploring and storing state trees information, like `Branch & Bound Depth First Search` and using a byte[] instead of strings (representation of the state tree)
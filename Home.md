Welcome to the TheBigSpatula wiki!

The idea is to create a Binary Tree, since Froggie can either Step or Jump, so each Parent Node would have two child nodes with value of Jump/Step (Left Child Node would be the Jump, Right Child Node would be the Step)...In case there is only one remain step for froggie to walk, we add that value in a single child Node called center node (CNode).

We create an Enum with Froggie walk options which are (a step, jump, none as the default).

We create a Node object, each Node would have 3 child nodes (Left node, Right node, Center node)...a parent node can only have values in two nodes (LNode & RNode) or in case of 1 step remaining, the CNode would be occupied).

below is a diagram demonstrating the Algorithm:

-Say we have a distance of 3 inches:

                                               3
                                              / \
                                     (R:1)Jump    Step (R:2)
                                        |         /   \  
                                CNode(R:0)Step (R:0)J  S(R:1)
                                                         |
                                                      (R:0)Step  

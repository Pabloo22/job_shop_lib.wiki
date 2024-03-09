[This page is still a draft]

Recently, many approaches have employed Reinforcement Learning (RL) and Graph Neural Networks (GNNs) to solve the Job Shop Scheduling Problem (JSSP). However, no publicly available RL environment has been created for this purpose. One of this library's main contributions is to create an open-source RL environment for the JSSP specifically designed to leverage graph-state representations.

This is not the first RL Environment for the JSSP, though. [Pierre Tassel et al. (2021)](https://arxiv.org/abs/2104.03760) introduced an open-source environment available [here](https://github.com/prosysscience/JSSEnv). However, this environment uses a tabular representation with some hard-coded features as the state representation, and due to its monolithic design, it is not trivial to modify it. Our environment, on the other hand, is based on graph representations and follows a modular design to facilitate its customization.

## Graph State Representation
There are two types of graph representations used by the literature. First, the **disjunctive graph** representation, where each node represents an operation, and two kinds of edges connect them. Disjunctive edges connect operations that share the same machine, and conjunctive ones are directed and describe precedent constraints within operations of the same job. Partial or complete solutions can be represented by choosing a direction for each disjunctive edge or removing them, symbolizing the ordering of operations in the same machine.

![example_disjunctive_graph](https://github.com/Pabloo22/job_shop_lib/blob/main/images/example_disjunctive_graph.png)

The second representation is the **agent-task graph**, introduced by [Junyoung Park et al. (2021)](https://arxiv.org/abs/2106.03051). In this case, instead of connecting operations that share the same resources directly by disjunctive edges, operation nodes are connected with machine ones. All machine nodes are connected between them, and all operation nodes from the same job are connected by non-directed edges too. In this library, we also support a generalization of this approach by the addition of job nodes and a global node.

What all of these representations have in common is that they have nodes that symbolize operations. Therefore, choosing an operation to be dispatched can be translated to a node classification task. 







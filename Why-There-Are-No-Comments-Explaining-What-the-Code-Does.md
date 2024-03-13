Despite the common assumption that explaining what our code does cannot do any harm, some prestigious authors, such as Rober C. Martin, the author of _Clean Code_ and co-author of the [Agile Manifesto](https://agilemanifesto.org/), have argued against this practice for several reasons.

Their first argument is that comments are usually a way to amend some underlying issue with our code. Solving that problem should eliminate the necessity of explaining it. A common issue is when we have a function doing too many things, and we decide to add comments to separate each section. Consider the first version of the function `plot_disjunctive_graph` for an illustration with our library. Understanding each detail is not necessary here, but I have kept them because they help me to illustrate the point:

```python
def plot_disjunctive_graph(
    job_shop_graph: JobShopGraph,
    figsize: tuple[float, float] = (6, 4),
    node_size: int = 1600,
    title: Optional[str] = None,
    layout: Optional[Layout] = None,
    edge_width: int = 2,
    font_size: int = 10,
    arrow_size: int = 35,
    alpha=0.95,
    node_font_color: str = "white",
    color_map: str = "Dark2_r",
    draw_disjunctive_edges: bool = True,
) -> plt.Figure:
    """Returns a plot of the disjunctive graph of the instance."""
    # Set up the plot
    # ----------------
    plt.figure(figsize=figsize)
    if title is None:
        title = (
            f"Disjunctive Graph Visualization: {job_shop_graph.instance.name}"
        )
    plt.title(title)

    # Set up the layout
    # -----------------
    if layout is None:
        try:
            from networkx.drawing.nx_agraph import (
                graphviz_layout,
            )

            layout = functools.partial(
                graphviz_layout, prog="dot", args="-Grankdir=LR"
            )
        except ImportError:
            warnings.warn(
                "Could not import graphviz_layout. "
                + "Using spring_layout instead."
            )
            layout = nx.spring_layout

    temp_graph = copy.deepcopy(job_shop_graph.graph)
    # Remove disjunctive edges to get a better layout
    temp_graph.remove_edges_from(
        [
            (u, v)
            for u, v, d in job_shop_graph.graph.edges(data=True)
            if d["type"] == EdgeType.DISJUNCTIVE
        ]
    )
    pos = layout(temp_graph)  # type: ignore

    # Draw nodes
    # ----------
    node_colors = [_get_node_color(node) for node in job_shop_graph.nodes]

    nx.draw_networkx_nodes(
        job_shop_graph.graph,
        pos,
        node_size=node_size,
        node_color=node_colors,
        alpha=alpha,
        cmap=matplotlib.colormaps.get_cmap(color_map),
    )

    # Draw edges
    # ----------
    conjunctive_edges = [
        (u, v)
        for u, v, d in job_shop_graph.graph.edges(data=True)
        if d["type"] == EdgeType.CONJUNCTIVE
    ]
    disjunctive_edges = [
        (u, v)
        for u, v, d in job_shop_graph.graph.edges(data=True)
        if d["type"] == EdgeType.DISJUNCTIVE
    ]

    nx.draw_networkx_edges(
        job_shop_graph.graph,
        pos,
        edgelist=conjunctive_edges,
        width=edge_width,
        edge_color="black",
        arrowsize=arrow_size,
    )

    if draw_disjunctive_edges:
        nx.draw_networkx_edges(
            job_shop_graph.graph,
            pos,
            edgelist=disjunctive_edges,
            width=edge_width,
            edge_color="red",
            arrowsize=arrow_size,
        )

    # Draw node labels
    # ----------------
    operation_nodes = job_shop_graph.nodes_by_type[NodeType.OPERATION]

    labels = {}
    source_node = job_shop_graph.nodes_by_type[NodeType.SOURCE][0]
    labels[source_node] = "S"

    sink_node = job_shop_graph.nodes_by_type[NodeType.SINK][0]
    labels[sink_node] = "T"
    for operation_node in operation_nodes:
        labels[operation_node] = (
            f"m={operation_node.operation.machine_id}\n"
            f"d={operation_node.operation.duration}"
        )

    nx.draw_networkx_labels(
        job_shop_graph.graph,
        pos,
        labels=labels,
        font_color=node_font_color,
        font_size=font_size,
        font_family="sans-serif",
    )

    # Final touches
    # -------------
    plt.axis("off")
    plt.tight_layout()
    # Create a legend to indicate the meaning of the edge colors
    conjunctive_patch = matplotlib.patches.Patch(
        color="black", label="conjunctive edges"
    )
    disjunctive_patch = matplotlib.patches.Patch(
        color="red", label="disjunctive edges"
    )

    # Add to the legend the meaning of m and d
    text = "m = machine_id\nd = duration"
    extra = matplotlib.patches.Rectangle(
        (0, 0),
        1,
        1,
        fc="w",
        fill=False,
        edgecolor="none",
        linewidth=0,
        label=text,
    )
    plt.legend(
        handles=[conjunctive_patch, disjunctive_patch, extra],
        loc="upper left",
        bbox_to_anchor=(1.05, 1),
        borderaxespad=0.0,
    )
    return plt.gcf()
```

As you can see, the function is doing too many things simultaneously. It isn't easy to have a high-level overview of its functionality, and reusing parts of its code is impossible. Now, see another function from the `visualization` package:

```python
def plot_gantt_chart(
    schedule: Schedule,
    title: Optional[str] = None,
    cmap_name: str = "viridis",
    xlim: Optional[int] = None,
) -> tuple[Figure, plt.Axes]:
    """Plots a Gantt chart for the schedule."""
    fig, ax = _initialize_plot(schedule, title)
    legend_handles = _plot_machine_schedules(schedule, ax, cmap_name)
    _configure_legend(ax, legend_handles)
    _configure_axes(schedule, ax, xlim)
    return fig, ax
```

In this case, you don't need comments separating each section because each helper function name already serves this purpose. Furthermore, it is easier to navigate the code. If we need more details about any particular function, we can inspect the part of the code where it is defined (ideally just after the main function). Another advantage of dividing the function into smaller ones is that each part of the code can be used elsewhere now. 

Additionally, comments are a source of bugs. Explaining what our code does, requires an extra effort to keep those comments updated. If we change the code, we must also change its explanation. If we forget to update the documentation, we will introduce one of the hardest kinds of bugs to detect: documentation bugs; potentially causing headaches to future readers. An additional way of eliminating this need is using variables with descriptive names. This section of the code from the helper function `task_agent_layout`

```python
    x_positions = {
        "machine": leftmost_position,
        "operation": leftmost_position
        + (rightmost_position - leftmost_position) / 2,  # center position
        "job": rightmost_position,
    }
```

was refactored to:

```python
    center_position = (
        leftmost_position + (rightmost_position - leftmost_position) / 2
    )
    x_positions = {
        "machine": leftmost_position,
        "operation": center_position,
        "job": rightmost_position,
    }
```

However, this does not mean that comments are not helpful. The reasoning behind a decision cannot be expressed with code alone, and incorporating it into our code can be invaluable. For example, these comments were added on top of the `plot_disjunctive_graph` function to justify its shape:

```python
# This function needs a function extraction refactoring (see `plot_gantt_chart`
# function as a reference in how to do it). That would solve the
# "too many locals" warning. However, this refactoring is not a priority at
# the moment. To compensate, sections are separated by comments.
# For the "too many arguments" warning no satisfactory solution was
# found. I believe is still better than using `**kwargs` and losing the
# function signature or adding a dataclass for configuration (it would add
# unnecessary complexity).
```

In this case, the comments explain **why** a particular lint issue was disabled.


In conclusion, adding comments to our code should be the exception, not the rule. They should only be used to explain **why** you made that decision, but not **what** the program is doing. If the code is not self-explanatory, it likely needs to be refactored.

## References

- *Clean Code: A Handbook of Agile Software Craftsmanship* by [Robert C. Martin](https://dl.acm.org/profile/99659396543) (2018).
- [Don't Write Comments - CodeAesthetic | YouTube](https://youtu.be/Bf7vDBBOBUA?si=Va4adIuriZlAruJo)
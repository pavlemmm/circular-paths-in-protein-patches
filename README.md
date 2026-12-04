# Circular Paths in Protein Patches

A Data Science master's project at UP FAMNIT that turns a protein structure into a graph, counts cycles in local groups of residues, and displays examples in interactive 3D.

![3D view of the largest patch in 1VFB with grey residue points and five colored cycles of lengths 7 through 11](assets/largest-patch-3d.png)

## How it works

1. **Build the graph.** Read the 3D coordinates of the alpha carbon (Cα) of each residue in the selected protein chain. Each Cα is a graph node. Join two nodes when they are at most 6 Å apart.
2. **Find patches.** A patch contains a center node, its neighbors, and all graph edges between those nodes. Try every node as a center and merge patches with identical sets of nodes.
3. **Count cycles.** A simple cycle follows graph edges, visiting distinct nodes before returning to its start. The notebook counts each cycle once per patch and groups the counts by cycle length.
4. **Explore the largest patch.** Grey dots show its residues. Colored lines show one example for each of the five longest available cycle lengths above 5. Rotate or zoom the Plotly figure and click its legend to toggle individual cycles.

## Example result

The current notebook analyzes lysozyme in chain `C` of PDB entry `1VFB`. The raw coordinates are included in [`data/1vfb.pdb`](data/1vfb.pdb). [RCSB PDB entry 1VFB](https://www.rcsb.org/structure/1VFB)

SAbDab2, a catalog of experimentally determined antibody structures, is the starting point for selecting structures for the broader project. [SAbDab2](https://sabdab.opig.stats.ox.ac.uk/about)

| Metric | Result |
| --- | ---: |
| Residues represented by a Cα node | 129 |
| Unique patches | 127 |
| Residues and edges in the largest patch | 11 residues, 27 edges |
| Simple cycles in the largest patch | 1,579 |
| Cycle lengths shown in the 3D figure | 7, 8, 9, 10, 11 |

The notebook ranks patches by number of residues, then by number of edges. The 6 Å cutoff is the project's current working choice.

## Run locally

From the project directory, install the dependencies in the Python environment you want to use as your notebook kernel.

```bash
python -m pip install -r requirements.txt
```

Open [`main.ipynb`](main.ipynb) in VS Code with the Jupyter extension, select that environment as the kernel, and run all cells. The notebook displays a table of patches followed by the interactive 3D figure.

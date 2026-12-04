# Circular Paths in Patches (SAbDab2)

## Project and preferences

- This is a Data Science master's project at UP FAMNIT. Prioritize data science and then computer science. Explain the minimum biology needed to understand each step.
- Reply to the student in Serbian. Write notebook text, code, comments, and repository documentation in English. Keep the implementation short and beginner-friendly.
- Focus on one protein for now. The earlier goal of about 10 structures is a later extension. Keep `data/` for original PDB coordinate files. Compute tables and plots directly from those files in the notebook.

## Run the project

`main.ipynb` is the project entry point. From the project root, install the dependencies in the Python environment used by the notebook with `python -m pip install -r requirements.txt`. Open the notebook in VS Code, select that environment as the kernel, and run all cells from the project root. The current input is `data/1vfb.pdb`.

## How the current analysis works

1. SAbDab2 is the structural antibody database used to identify relevant entries. The actual input here is a raw PDB coordinate file from RCSB PDB. It contains atom records. The notebook reads the `CA` records in chain `C` of `1VFB` (lysozyme), giving one Cα point per represented amino acid. The professor's guidance, as relayed by the student, was to use the amino acids in the chosen protein and represent them by Cα coordinates. The student understood `H` to mean hydrogen atoms, which are already excluded by selecting Cα. This workflow uses the whole selected chain, with no antibody-distance filter.
2. An undirected edge joins two Cα points when their Euclidean distance is at most 6 Å. Under the notebook's working definition, a patch consists of a center, all points within 6 Å of that center, and all edges between those members. Every point is tried as a center, and identical member sets are merged. A cycle in a patch can omit its center.
3. Count simple cycles of every length from 3 upward in each patch. A simple cycle visits distinct points before returning to its start. The smallest residue number gives one starting point and the order of its neighbors removes the reversed duplicate. A cycle present in multiple patches is counted once in each of those patches.
4. The table shows centers, point and edge counts, cycle counts by length, and the residue list. The largest patch is selected by number of points, then by number of edges. One interactive Plotly 3D figure shows that patch with grey Cα dots and one colored cycle for each of the five largest available lengths greater than 5. Drag to rotate, scroll to zoom, and use the legend to toggle individual cycles. Plotly replaced Matplotlib after the `%matplotlib widget` backend failed in VS Code. The current renderer is `vscode`.

## Verified baseline for 1VFB

- Chain C has 129 Cα points and 127 unique patches.
- The largest patch has center 32, 11 points, 27 edges, and 1,579 cycles. Members are 29, 30, 31, 32, 33, 34, 35, 36, 38, 55, and 56.
- Counts for lengths 3 through 11 are 26, 60, 128, 231, 329, 359, 281, 138, and 27, respectively. The plot displays lengths 7 through 11.
- Summing the per-patch cycle counts gives 15,299, including cycles shared by multiple patches.

## Where to resume

The single-protein workflow and the requested five-length plot are implemented. Keep the current patch rule and 6 Å threshold as working choices until the professor supplies a formal definition. When the student resumes the multi-protein phase, extend the notebook to process raw PDB files added to `data/`. The current parser is specific to `1VFB` chain `C`, so adding a file alone does not analyze it yet. Exact cycle counts may get expensive in larger or denser patches.

Keep this file with the project when moving to another computer. Update the baseline and resume notes when the workflow or results change.

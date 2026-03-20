# Statistics-Analysis-of-Network-Data---Class-Final-Project

## Statistical Analysis of Synthetic Electric Power Grid Networks

### A Comparative Graph Modeling Study of Texas and South Carolina Synthetic Grids

### Project Overview

This project applies **statistical network analysis and random graph modeling** to study the structural properties of large-scale synthetic electric power grids. Using benchmark data from the **TAMU Electric Grid Test Case Repository**, two networks of substantially different sizes—the **Texas 2000-bus** grid and the **South Carolina 500-bus** grid—were constructed, analyzed, modeled, and compared.

The objective was to understand how network topology, connectivity, and structural organization vary across grids of different scales, and how well classical random graph models capture these properties.

### Data Source

*   **Repository:** Texas A\&M University Electric Grid Test Case Repository
*   **Networks Analyzed:**
    *   Texas synthetic grid (2000 buses)
    *   South Carolina synthetic grid (500 buses)
*   **URL:** <https://electricgrids.engr.tamu.edu/>

Each dataset provides realistic, synthetic representations of transmission-level power networks suitable for statistical and graph-theoretic analysis.

### Network Construction

*   Nodes represent buses in the electric grid
*   Edges represent transmission lines connecting buses
*   Networks were constructed and analyzed using **R**, leveraging graph and network analysis libraries introduced in class

Both networks were treated as undirected graphs for structural analysis.

### Descriptive Network Analysis

Each network was characterized using a combination of **summary statistics** and **graphical representations**, including but not limited to:

*   Network size and edge density
*   Degree distributions
*   Clustering coefficients
*   Average path length and network diameter
*   Connected components
*   Visualizations highlighting structural differences between regional grids

These summaries provided baseline insights into sparsity, connectivity, and heterogeneity across the two grids.

### Graph Models and Inference

To assess how well classical random graph models approximate real-world power grid structures, the following models were fitted **separately to each network**:

*   **Erdős–Rényi (ER) Random Graph Model**  
    Used as a baseline model assuming independent edge formation.

*   **Geometric Random Graph (GRG) Model**  
    Captures spatial constraints consistent with physical infrastructure networks such as power grids.

*   **Configuration Model**  
    Preserves the observed degree sequence to evaluate the extent to which degree heterogeneity drives network structure.

Model-based analyses focused on comparing observed network properties with those generated under each model, highlighting strengths and limitations of each modeling assumption.

### Comparative Analysis

Despite their different sizes, the Texas and South Carolina grids were systematically compared using **scale-aware network metrics**. Emphasis was placed on:

*   Structural similarity versus size-driven differences
*   Robustness of network features under rescaling
*   Model performance across small and large networks

This comparative framework ensured that conclusions reflected genuine topological differences rather than artifacts of network size alone.

### Key Takeaways

*   Realistic electric grid networks exhibit structural properties not fully captured by simple random graph models
*   Spatially informed models (e.g., GRGs) provide improved realism for infrastructure networks
*   Degree-preserving models highlight the central role of connectivity heterogeneity
*   Network size significantly influences observable graph statistics, necessitating careful comparative methodology

### Significance

This project demonstrates the practical application of **statistical network modeling** to infrastructure systems, bridging theory and data-driven analysis. It highlights how graph models can be used not only descriptively but also inferentially to evaluate competing structural hypotheses about real-world networks.


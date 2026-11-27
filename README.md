# LNP-Cryo-EM-analysis
Analyze LNP-bleb spatial relationships from a SAM2/CVAT COCO export


For each image:
  - finds outer LNP particles (category: "LNP whole")
  - finds internal structures (categories: "Bleb with mRNA", "Aqueous pocket", etc.)
  - determines which internal structures fall inside which outer LNP
  - computes area-weighted average centroid-to-centroid distance per LNP
  - computes LNP diameter TWO ways (matching standard cryo-EM sizing practice):
      1. Equivalent diameter from polygon area (circle assumption)
      2. Longest-line diameter: max distance between any two boundary points
  - outputs a CSV and a multi-panel figure

Usage:
    python analyze_lnp_12.py annotations.json --nm_per_pixel 0.2006
    python analyze_lnp_12.py annotations.json --nm_per_pixel 0.2006 --out results.csv

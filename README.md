# FRC tunnel segments data

Data supporting the paper

**Analytical Solutions for the Flexural Response of Fiber Reinforced Concrete Precast Tunnel Lining Segments**
Chidchanok Pleesudjai, Devansh Patel, Barzin Mobasher
School of Sustainable Engineering and the Built Environment, Arizona State University

Contact, Chidchanok Pleesudjai, cpleesud@asu.edu

## Status

The data are available in this repository. The units and columns of every file are given in DATA_DICTIONARY.md.

## Data provided

| Folder | Content |
|---|---|
| beams_ASTM_C1609 | Item 1 |
| full_scale_segments | Item 2 |
| inverse_analysis | Item 3 |
| figure_data | Item 4 |
| validation_cases_parameters.csv, sections | Item 5 |
| DATA_DICTIONARY.md | Item 6 |

The data cover the experimental program of the authors on precast tunnel segments with steel and macro-synthetic polypropylene fibers, reported by Patel et al. (2023), https://doi.org/10.1016/j.cemconcomp.2023.105303.
Three mixtures are included, ST50 with steel fibers at 29.6 kg/m³, PP12 with polypropylene fibers at 7.1 kg/m³ and PP14 with polypropylene fibers at 8.3 kg/m³.

### 1. ASTM C1609 beam tests, four replicate prisms per mixture
- Load-deflection records of each prism and the average response of each mixture
- Digital image correlation (DIC) Lagrangian strain fields εxx at the marked loading states
- Crack width computed from the DIC strain field

### 2. Full-scale segment tests, three-point bending over a 990 mm span, three segments per mixture
- Segment geometry, 1220 x 1270 x 190 mm
- Load-deflection records from the LVDTs at midspan
- Crack opening records from the string sensors
- DIC strain fields and crack opening profiles at the marked loading states
- Load against crack width from DIC over a 95 mm gauge length

### 3. Inverse analysis
- Material parameters of each mixture from the ASTM C1609 inverse analysis, the elastic modulus E, the first cracking strain εcr, and the normalized breakpoints of the quadrilinear tension law and the bilinear compression law
- Simulated load-deflection and load against crack width responses of the beams and the full-scale segments

### 4. Plot data of every figure in the paper (JSON)
- One JSON file per figure panel, holding the experimental and the simulated curves exactly as plotted, with units
- The material parameters and the section used for each simulated curve
- Experimental curves of other programs are digitized from the published figures of the cited sources and are marked with their source. The original data belong to those authors

### 5. Material parameters and sections of all validation cases
- One table (CSV) of the tension and compression parameters of every validation case in the paper, E, εcr, μ, β and η
- Section geometry and reinforcement layout of every case (JSON), number, diameter and position of the bars

### 6. Data dictionary
- Units, column meanings, sign convention and gauge lengths of every file

## Model access (website, MCP server and API)

The multilinear moment-curvature model used in this work is the public package hrc-moment-curvature-py of Research Diffusion, the hosted model service of the Mobasher group. The package returns the closed-form moment-curvature relationship of a hybrid reinforced concrete section with multilinear tension and compression laws and any number of reinforcement bar layers.

- Website, https://www.research-diffusion.com (Model 04)
- MCP server, https://www.research-diffusion.com/mcp
- API, https://www.research-diffusion.com/api/

![Model 04 of Research Diffusion, the moment-curvature relationship of a hybrid reinforced concrete section, verified and public](images/research_diffusion_moment_curvature.png)

Access to the MCP server and the API requires an API key. Keys are issued on request by email to Chidchanok Pleesudjai, cpleesud@asu.edu.

## DOI

A permanent DOI for this dataset will be issued through Zenodo.

## License

The data are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0), see LICENSE. Data digitized from other publications remain subject to the terms of their sources.

## Citation

Please cite the paper above and Patel et al. (2023) when using these data. A citation entry is given in CITATION.cff.

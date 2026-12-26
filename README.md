# MATTER LAB — Materials & Crystal Explorer

MATTER LAB is an interactive lab for studying materials and crystal structures. You can build glossy 3D crystal lattices, load real molecules from PubChem, browse a live periodic table, compare engineering materials, and run educational materials-physics calculations. It all happens in one responsive screen.

## Features

### Crystals
- Ten structures in 3D: simple cubic, BCC, FCC, HCP, diamond, rock salt, caesium chloride, zinc blende, perovskite and graphite
- Supercells from 1×1×1 up to 3×3×3, with an optional unit-cell outline, bonds, labels and adjustable atom size
- For each structure: coordination number, atoms per cell, packing efficiency, lattice constants, real examples and a plain-English explanation

### Molecules (live)
- Search any compound by name. Real 3D coordinates are loaded from PubChem.
- Ball-and-stick view with CPK colours
- Formula, molecular weight, XLogP, TPSA, hydrogen-bond donors and acceptors, complexity and the PubChem description

### Elements (live)
- A full periodic table from PubChem, coloured by family
- Element details: density, melting and boiling points, electronegativity, radius, ionization energy, configuration and discovery year
- The viewer shows the element's room-temperature crystal structure, or a simplified Bohr model when it has none
- A different **Element of the day** every day

### Compare
- Typical properties of 17 engineering materials: metals, ceramics, polymers, composites and natural materials
- Ranked bars for density, Young's modulus, tensile strength, melting point, thermal conductivity and specific stiffness, switching to a log scale automatically
- A stiffness-versus-density material map (Ashby-style chart) and a data table

### Calculators
- Crystal density, ρ = n·M / (N_A·a³), with atomic radius and packing factor, plus presets for Fe, Cu, Al, Si, W and Au
- Bragg diffraction: d-spacing and 2θ for any (h k l) and wavelength
- Molar mass and percentage composition from any formula, including brackets, e.g. `Ca(OH)2`

## Live data

| Source | Endpoint | Used for |
|---|---|---|
| PubChem | `/rest/pug/periodictable/JSON` | Periodic table and atomic weights |
| PubChem | `/rest/pug/compound/name/{name}/property/.../JSON` | Molecular properties |
| PubChem | `/rest/pug/compound/cid/{cid}/SDF?record_type=3d` | 3D atomic coordinates |
| PubChem | `/rest/pug/compound/cid/{cid}/description/JSON` | Description |

PubChem needs no key and allows browser requests (CORS).

## Auto-update and offline mode

- Live data is fetched fresh every time the app opens. The Element of the day changes automatically each day.
- Every response is cached in `localStorage`. If the network is down, saved data is used and an "Offline" notice appears.
- Crystals, Compare and Calculators are built in and always work.
- Nothing needs manual maintenance.

## Run it

No build step and no dependencies.

```bash
# open index.html directly, or serve the folder:
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

It is a static site, so it works on **GitHub Pages**, **Netlify**, **Vercel**, **Cloudflare Pages**, or any static host.

## Project structure

```
MATTER-LAB/
├── index.html   # the whole app (HTML, CSS, JS)
└── README.md
```

## Notes

Material property values are typical room-temperature figures, rounded for teaching. Real values depend on alloy, grade, purity and processing.

## Credits

Chemical and element data: [PubChem](https://pubchem.ncbi.nlm.nih.gov), National Center for Biotechnology Information.

## License

MIT

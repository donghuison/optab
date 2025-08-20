# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

OPTAB is a Fortran90 scientific computing package for generating ideal-gas opacity tables used in radiation hydrodynamics simulations. It calculates both mean and monochromatic opacities based on user-provided chemical equilibrium abundances.

## Build Commands

### Prerequisites
- GNU Fortran (gfortran) with `-fallow-argument-mismatch` flag support
- Open MPI (`mpif90`)
- HDF5 library with Fortran support
- Python 3 (for database downloads and visualization)

### Building Core Components

1. **Main OPTAB executable**:
```bash
cd src/
make clean && make
# Creates: a.out (or variant with suffix based on options)
```

2. **EOS converter tools**:
```bash
cd eos/src/
make clean && make all
# Creates: convert_Phoenix, convert_TEA, convert_FastChem
```

3. **Database converter tools**:
```bash
cd database/src/
make clean && make all
# Creates: convert_lines_h5, convert_nist_h5, convert_cia_h5, preproc_hitran, convert_topbase_h5, convert_gfgam_h5
```

### Makefile Configuration
Edit paths in each Makefile before building:
```makefile
OPENMPI = /opt/local  # Path to Open MPI installation
HDF5 = /opt/local     # Path to HDF5 installation
```

### Debug Build
Enable bounds checking by uncommenting `-fbounds-check` in Makefiles:
```makefile
FFLAGS = -Wall -fbounds-check  # Remove # before -fbounds-check
```

## High-Level Architecture

### Module Organization
The codebase follows a modular Fortran design with clear separation of concerns:

- **Core Physics Modules** (`src/`):
  - `const_module.F90`: Physical constants and fundamental parameters
  - `continuum_module.F90`: Continuum opacity calculations (bremsstrahlung, photoionization)
  - `line_module.F90`: Line opacity calculations (molecular and atomic lines)
  - `mean_module.F90`: Mean opacity calculations (Rosseland, Planck)
  - `voigt_module.F90`: Voigt profile calculations for line broadening

- **Infrastructure Modules**:
  - `mpi_module.F90`: MPI parallelization with domain decomposition
  - `h5lx_module.F90`: HDF5 I/O operations wrapper
  - `input_module.F90`: Input file parsing and configuration
  - `output_module.F90`: Output file generation and formatting
  - `code_module.F90`: Species codes and identifiers

- **Data Flow**:
  1. Chemical abundances (HDF5) → Input module
  2. Database files (HDF5) → Line/Continuum modules
  3. Parallel computation across wavenumber/layer grid
  4. Results aggregation → Output module → HDF5 files

### Parallelization Strategy
The code uses 4-dimensional MPI decomposition:
- `kprc`: Processes for wavenumber grid
- `lprc`: Processes for line loop
- `mprc`: Processes for reading line blocks
- `jprc`: Processes for atmospheric layers (most commonly used)

Total MPI processes = `kprc * lprc * mprc * jprc`

## Running Simulations

### Workflow
1. **Prepare chemical abundance table**:
   - Use FastChem/TEA/Phoenix output
   - Convert to HDF5: `eos/src/convert_FastChem <input.dat>`

2. **Download and convert opacity databases**:
   - HITRAN/HITEMP: `cd database/HITRAN && python3 get_hitran_meta.py`
   - Kurucz: `cd database/Kurucz && bash get_kurucz_lines.sh`
   - NIST: `cd database/NIST && python3 get_nist_parallel.py`

3. **Run opacity calculation**:
   ```bash
   cd sample/
   # Edit table.sh to set paths:
   # - EOS: Path to chemical abundance HDF5
   # - OPTAB: Path to OPTAB root
   # - DATABASE: Path to database directory
   bash table.sh
   ```

4. **Visualize results**:
   ```bash
   python3 python/opac.py table ross 150   # Rosseland mean
   python3 python/opac.py table pla 150    # Planck mean
   python3 python/mono.py table 30         # Monochromatic opacity
   ```

### Configuration (fort.5)
Key parameters in NAMELIST input:
- `&switches`: Toggle opacity sources (molecular lines, Kurucz, scattering, etc.)
- `&cutoffs`: Line evaluation thresholds
- `&grid_log_const`: Wavenumber grid specification
- `&mpi_decomp`: MPI process distribution

## Development Tips

### Testing
No unit tests exist; validation through example runs:
- `sample/table.sh`: Full opacity table calculation (~68 min, 12 MPI processes)
- `sample/cross.sh`: Cross-section calculation
- Monitor memory usage (can exceed 1.5GB depending on parallelization)

### Performance Optimization
- Adjust `jprc` in fort.5 for layer parallelization
- Use `STRENGTH_CUTOFF` compilation flag for line strength filtering
- Enable `MPIO` flag for parallel HDF5 I/O (experimental)

### Common Development Tasks
- **Add new opacity source**: Modify `continuum_module.F90` or `line_module.F90`
- **Change grid**: Edit `&grid_log_const` in fort.5
- **Debug specific layer**: Set `jprc=1` and add print statements
- **Profile performance**: Use `gprof` by adding `-pg` to FFLAGS

## Important Files and Paths

- `input/species_id.dat`: Maps molecular isotopologues to line databases
- `input/fort.5`: Main configuration file (NAMELIST format)
- `database/h5/`: Converted database files in HDF5 format
- `output/mono_*.h5`: Monochromatic opacity output files
- `molecular_id.tsv`: Molecular species identifier mapping

## External Dependencies

### Required Databases
- **Kurucz**: Atomic line lists from http://kurucz.harvard.edu/
- **HITRAN/HITEMP**: Molecular line lists from https://hitran.org/
- **NIST**: Atomic levels and weights
- **TOPbase**: Photoionization cross sections
- **Exomol**: Extended molecular line lists (optional, very large)

### Integration with FastChem
For chemical equilibrium calculations:
1. Use `lnk_interpolate_dev` branch of FastChem
2. Build with modified `check.cpp` (comment line 37)
3. Generate lnK files: `work/FastChem-lnk_interpolate_dev/input/prep_FastChem`

## Key Scientific Components

### Opacity Sources Implemented
- **Line absorption**: Atomic (Kurucz) and molecular (HITRAN/HITEMP/Exomol)
- **Continuum**: Bremsstrahlung, photoionization
- **Scattering**: Thomson, Rayleigh (H, He, H₂)
- **Collision-induced absorption** (experimental)

### Physical Models
- Voigt profile for line broadening
- van Hoof (2014) for free-free Gaunt factors
- Verner & Yakovlev (1995) for photoionization
- Temperature-pressure grid in log space
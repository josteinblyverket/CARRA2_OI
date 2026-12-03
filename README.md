# CARRA2 T2M processing

## First guess for GridPP

`firstguess4gridpp.sh` converts 2-metre temperature GRIB files to
NetCDF first-guess files using `FirstGuess4gridpp`.

### Requirements

- Slurm
- `FirstGuess4gridpp` and dependencies configured by `env.sh`
- Input GRIB files and the static NetCDF file specified in the script
- An existing output directory for each processed year

The paths in the script are specific to the current HPC environment;
update them for another installation.

### Usage

Submit one cycle:

    export TZ=UTC
    sbatch firstguess4gridpp.sh 2026022712

Submit a range of cycles, inclusive, at six-hour intervals:

    export TZ=UTC
    sbatch firstguess4gridpp.sh 2026022712 2026022818 6

Arguments:

1. `START_DTG`: first cycle, formatted as `YYYYMMDDHH`.
2. `END_DTG`: last cycle; defaults to `START_DTG`.
3. `STEP_HOURS`: cycle interval; defaults to `6`.

If omitted, `START_DTG` defaults to `2026022712`. Set `TZ=UTC`
because the script parses input dates in the environment's timezone.

### Files

For each cycle, the script reads a GRIB file ending in `_3.grib` and
writes `Firstguess4gridpp_<DTG>.nc`, where the output DTG is three
hours after the input cycle.

See the script for the configured input and output paths. Create the
relevant output directories before submitting the job.


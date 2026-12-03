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
    sbatch firstguess4gridpp.sh 2026022712 2026022818 3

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

## BUFR to JSON

`bufr2json.sh` converts merged SYNOP BUFR files to JSON for the requested
valid times. It loads the `bufr2json` environment via `env.sh` and is intended
to run as a Slurm job.

```bash
sbatch bufr2json.sh START_DTG [END_DTG] [STEP_HOURS]
```

- `START_DTG`: start time in `YYYYMMDDHH` format.
- `END_DTG`: optional end time, inclusive. Defaults to `START_DTG`.
- `STEP_HOURS`: optional interval in hours. Defaults to `6`.

For example, to process every six hours from 12 UTC on February 27 through
18 UTC on February 28, 2026:

```bash
sbatch bufr2json.sh 2026022712 2026022818 3
```

The script reads inputs from
`observations/YYYY/synop_merged_YYYYMMDDHH` and writes outputs to
`json/t2m_obs/YYYY/obYYYYMMDDHH.json` under the configured scratch directory.

## Quality control

`QualityControl.sh` runs TITAN quality control for the requested cycles. It
loads the QC environment via `env.sh` and is intended to run as a Slurm job.

```bash
sbatch QualityControl.sh [START_DTG] [END_DTG] [STEP_HOURS]
```

- `START_DTG`: start time in `YYYYMMDDHH` format; defaults to `2026022712`.
- `END_DTG`: optional end time, inclusive; defaults to `START_DTG`.
- `STEP_HOURS`: optional interval in hours; defaults to `6`.

For example, to process every six hours from 12 UTC on February 27 through
18 UTC on February 28, 2026:

```bash
sbatch QualityControl.sh 2026022712 2026022818 3
```

For each cycle, the script reads the observation JSON and first-guess NetCDF
from the configured scratch directories, then writes QC JSON files under
`json/t2m_qc/YYYY_fix/`. Ensure the input files and output directories exist
before submitting the job.

## Optimal interpolation

`OptimalInterpolation.sh` runs GridPP optimal interpolation for the requested
cycles. It loads the OI environment via `env.sh` and is intended to run as a
Slurm job.

```bash
sbatch OptimalInterpolation.sh [START_DTG] [END_DTG] [STEP_HOURS]
```

- `START_DTG`: start time in `YYYYMMDDHH` format; defaults to `2026022712`.
- `END_DTG`: optional end time, inclusive; defaults to `START_DTG`.
- `STEP_HOURS`: optional interval in hours; defaults to `6`.

For example, to process every six hours from 12 UTC on February 27 through
18 UTC on February 28, 2026:

```bash
sbatch OptimalInterpolation.sh 2026022712 2026022818 3
```

For each cycle, the script reads the first-guess NetCDF from
`Firstguess4gridpp_nc/t2m/YYYY_fix/` and QC observations from
`json/t2m_qc/YYYY_fix/`. It writes analyses to
`OI/t2m_missing_dates/YYYY/an_t2m_YYYYMMDDHH.nc`. Ensure the input files and
output directories exist before submitting the job.


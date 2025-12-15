# SR_template_excel

A template for running MCMC (Markov Chain Monte Carlo) analysis using Excel-based configuration files.

## Setup Instructions

### 1. Upload Datasets
Upload your datasets to the appropriate folder in the project directory.

### 2. Update Configuration File
Edit `configurations.xlsx` with your desired configuration parameters. Each column represents a different configuration, and rows contain the parameter values.

### 3. Update Shell Script Path
Edit `run_mcmc_excel.csh` and update the last line to point to your `run_file_mcmc_excel.py` file (or to another run file if you change the name):

```bash
python3 ~/Baysian03/run_file_mcmc_excel.py "$config_path" "$h5_path" "$LSB_JOBINDEX" "$config_name" "$test_idx" "$datasets_folder" > "$output_path/"${LSB_JOBID}"_"${LSB_JOBINDEX}".out"
```

Replace `~/Baysian03/run_file_mcmc_excel.py` with the correct path to your run file.

### 4. Update Configuration Names to Run
Edit `configs_to_run.txt` and add the names of configurations you want to run from the Excel file. You can specify multiple configurations either:
- One per line, or
- Comma-separated on a single line

Example:
```
yeast
```

or

```
yeast,config2,config3
```

## Running the Analysis

While connected to Weizmann's WEXAC cluster through command line, run:

```bash
python3 run_manager.py configurations.xlsx configs_to_run.txt
```

This will:
- Read the specified configurations from `configurations.xlsx`
- Submit cluster jobs for each configuration
- Create necessary output folders and structure
- Execute MCMC analysis using the parameters specified in the Excel file

## Configuration Fields

The following table describes all available configuration fields in `configurations.xlsx`:

| Field Name | Description |
|------------|-------------|
| **eta** | The initial guess for eta parameter |
| **beta** | The initial guess for beta parameter |
| **epsilon** | The initial guess for epsilon parameter |
| **xc** | The initial guess for xc parameter |
| **ExtH** | The initial guess for external hazard parameter |
| **h5_file_name** | Base name for HDF5 output files |
| **folder** | Folder name for output files |
| **nsteps** | Number of simulation steps |
| **time_step_multiplier** | Number of extra time steps |
| **npeople** | Number of individuals |
| **t_end** | Maximal age of individuals |
| **n_jobs** | Number of cluster jobs |
| **nwalkers** | Number of MCMC walkers |
| **n_mcmc_steps** | Number of MCMC steps |
| **job_name** | Cluster job name |
| **initial_memory** | Memory per cluster job |
| **max_memory** | Not used |
| **name** | Name (used in output paths) |
| **run_file_mcmc** | Run file to call for MCMC execution |
| **metric** | Likelihood metric |
| **data_file** | Base name of data file |
| **variations** | The initial walker variations |
| **prior** | The maximal range for priors |
| **transform** | Whether to transform parameters |
| **time_range** | Limit the likelihood time range |
| **external_hazard** | Set external hazard |
| **queue** | Cluster queue name |
| **results_csv_file_name** | Not used |
| **index** | Serial index of configuration |
| **nbins** | Number of bins for posterior analysis |
| **hetro** | Whether to use heterogeneous model |
| **data_dt** | Time resolution of data |
| **ndims** | Number of dimensions |
| **test** | True to run as test mode |
| **TIME_UNIT** | Used for comparison |
| **POST_CREATED** | If already created |

## Custom Models

For custom models, use `templateSRclass.py` as a starting point and update it according to your needs. The template includes:

- `My_SR` class: A template class that extends `SR_Hetro` for custom SR model implementations
- `getMySr()` function: Factory function to create instances of your custom model
- `My_metric()` function: Template for implementing custom likelihood metrics
- `model()` function: The main model function that will be called by the MCMC sampler

### Steps to Use Custom Models:

1. **Modify `templateSRclass.py`**:
   - Implement your custom `My_SR` class with your model logic
   - Implement your `getMySr()` function to instantiate your custom class
   - Implement your `My_metric()` function for custom likelihood calculations
   - Implement your `model()` function that ties everything together

2. **Update `run_file_mcmc_excel.py`**:
   - Import your custom model functions from `templateSRclass.py` (or your renamed file)
   - Update the model selection logic (around lines 82-88) to use your custom model instead of the default `srh.model` or `srmc.model`
   - Make sure to pass any additional parameters your custom model requires

3. **Update Analysis Files**:
   - The analysis notebook (`analyisis/mcmc_analyisis_template_baysian.ipynb`) may also need modifications based on changes you made to the model
   - Ensure that parameter names, dimensions, and output formats match between your custom model and the analysis code

**Note**: Make sure to test your custom model thoroughly before running large-scale MCMC analyses.

## Additional Notes

- The script `run_manager.py` supports both test mode and normal mode
- In test mode, synthetic datasets are generated automatically
- Output files are organized in dated submission folders
- Cluster jobs are submitted using LSF (Load Sharing Facility)
- Make sure you have the required Python packages installed (SRtools, etc.)

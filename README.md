# Seattle Weather Data Visualization Project

Line chart, bar chart, heatmap and scatter plot built with Matplotlib and Seaborn on daily Seattle weather for 2012–2015.

## Data source

- File: `seattle-weather.csv` (1,461 daily rows, columns: `date`, `precipitation`, `temp_max`, `temp_min`, `wind`, `weather`)
- Downloaded from the vega-datasets repository: https://raw.githubusercontent.com/vega/vega-datasets/main/data/seattle-weather.csv
- Repository page: https://github.com/vega/vega-datasets

To download it again, run this from the project folder:

```bash
curl -L -o seattle-weather.csv https://raw.githubusercontent.com/vega/vega-datasets/main/data/seattle-weather.csv
```

## Files

| File | Purpose |
|---|---|
| `data_visualization_project.ipynb` | The executed notebook with the dataset profile, four charts and written analysis |
| `seattle-weather.csv` | Raw dataset |
| `pyproject.toml` | Project manifest and dependencies |
| `uv.lock` | Locked dependency versions |

## How to run

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/). It also installs the required Python version (`>=3.14`) if needed.
2. From this folder, install the dependencies from `uv.lock`:

   ```bash
   uv sync
   ```

3. Open the notebook in one of these ways:
   - **VS Code:** open this folder, open `data_visualization_project.ipynb`, click **Select Kernel**, choose **Python Environments...**, and pick the `.venv` environment. Then click **Run All**.
   - **Browser:** run `uv run jupyter notebook`, open the notebook, and choose **Run > Run All Cells**.
   - **Command line (re-execute in place):**

     ```bash
     uv run jupyter nbconvert --to notebook --execute --inplace data_visualization_project.ipynb
     ```

The notebook reads `seattle-weather.csv` by relative path, so keep both files in the same folder.

## Dependencies

pandas, matplotlib, seaborn, notebook, ipykernel, nbconvert (declared in `pyproject.toml`).

# mphy0058-group-coursework
MPHY0058 Programming Group Coursework

## Project files

- `heart_rate.ipynb` contains shared setup, the Part A signal plot and sections for the remaining coursework tasks.
- `report.docx` is the report starting template.
- `Group_Coursework.pdf` contains the formal assignment instructions.
- `data/` contains the supplied CSV and MOV inputs.
- `requirements.txt` records the package versions used for the tested local environment.

## Python environment

In VS Code, open the notebook and select your own compatible Python 3 environment with **Select Kernel**. The notebook imports NumPy, pandas, Matplotlib and OpenCV. A Jupyter Python kernel needs `ipykernel`; SciPy is available in the tested setup for signal processing if your chosen method uses it.

The supplied requirements record a setup tested with Python 3.14.3. The coursework brief leaves the Python version and environment manager to the group. To reproduce the tested setup on Windows, an optional local virtual environment can be created from the project folder.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Choose that environment or another compatible environment as the notebook kernel. **Run All** loads the CSV, plots the optical sensor signal and checks video decoding and metadata. The group should implement the heart rate methods and the grayscale video signal in the task cells.

## Group workflow

Use `main` and take turns editing, as required by the coursework brief. Pull before starting, then save, stage, write a meaningful commit message, commit and push after each completed change. All members should contribute to the code or report.

## Video storage

`data/video_of_finger.MOV` is tracked with Git LFS. Each member needs Git LFS installed. After cloning, use `git lfs install --local` and `git lfs pull` to retrieve the video if required.

# Run-Kaggle-Project-in-Vs-Code-or-Antigravity
# How to Run a Kaggle Project using VS Code 

This guide explains how to set up and run a Kaggle project from your local PC using VS Code, from scratch.

## Prerequisites

1.  **VS Code**: [Download here](https://code.visualstudio.com/). Or
2.  **Antigravity**: [Download here](https://antigravity.google/).
3.  **Python**: [Download here](https://www.python.org/downloads/).
    - _Important_: During installation, check the box **"Add Python to PATH"**.
4.  **Kaggle Account**: Sign up at [kaggle.com](https://www.kaggle.com/).

## Step 1: Install VS Code Extensions

Open VS Code, go to the **Extensions** view (`Ctrl+Shift+X`), and install:

1.  **Python** (by Microsoft)
2.  **Jupyter** (by Microsoft)
3.  **Kaggle Studio** (by DataQuanta, optional)

## Step 2: Get Your Kaggle API Token

1.  Go to your [Kaggle Account Settings](https://www.kaggle.com/settings).
2.  Scroll down to the **API** section.
3.  Click **"Create New Token"**.
4.  This will download a `kaggle.json` file.
5.  **Keep this file open** or copy the `username` and `key` from it. You will need it in Step 4.

## Step 3: Create Project Folder

1.  Create a folder on your PC (e.g., `D:\Kaggle\MyProject`).
2.  Open **VS Code**.
3.  Go to **File > Open Folder...** and select your new folder.

## Step 4: Setup Environment Script

Create a new file named `setup_kaggle_env.ps1` in your folder and paste this code.
**Important**: Replace `YOUR_API_KEY_HERE` with the "key" from Step 2.

```powershell
# setup_kaggle_env.ps1

# 1. Install Kaggle CLI if not installed
pip install kaggle

# 2. Add Kaggle CLI path to User PATH if not present
# (Adjust this path if your python installs scripts elsewhere)
$KagglePath = "$env:APPDATA\Python\Python313\Scripts"
# $KagglePath ="C:\Users\RS RIAD\AppData\Roaming\Python\Python313\Scripts" (Example)
$CurrentPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($CurrentPath -notlike "*$KagglePath*") {
    [Environment]::SetEnvironmentVariable("Path", "$CurrentPath;$KagglePath", "User")
    Write-Host "Added Kaggle CLI to PATH."
}

# 3. Set KAGGLE_API_TOKEN permanently
# REPLACE THIS WITH YOUR ACTUAL KEY
$Token = "YOUR_API_KEY_HERE"

[Environment]::SetEnvironmentVariable("KAGGLE_API_TOKEN", $Token, "User")
[Environment]::SetEnvironmentVariable("KAGGLE_USERNAME", "YOUR_USERNAME_HERE", "User")

Write-Host "Kaggle Environment Configured. Please RESTART your terminal."
```

**Run this script once:**

1.  Open Terminal (`Ctrl+` `).
2.  Run: `.\setup_kaggle_env.ps1`
3.  **Close and Re-open VS Code** (or kill the terminal) to apply changes.

## Step 5: Initialize Kaggle Project

Run this command in the terminal to create the metadata file:

```powershell
kaggle kernels init
```

This creates `kernel-metadata.json`. Open it and edit:

- `id`: Change to `your-username/your-project-slug` (e.g., `rsriad/my-first-project`).
- `title`: "My First Project".
- `code_file`: Change to `"notebook.ipynb"`.

## Step 6: Create Your Notebook

Create a file named `notebook.ipynb` in the same folder.
This is where you write your code (imports, model training, etc.).

## Step 7: Create Run Script

Create a file named `run_kaggle.ps1` to automate pushing and getting results:

```powershell
# run_kaggle.ps1

# Read kernel ID automatically
$metadata = Get-Content -Raw "kernel-metadata.json" | ConvertFrom-Json
$kernelId = $metadata.id

Write-Host "Pushing kernel $kernelId to Kaggle..."
kaggle kernels push

if ($LASTEXITCODE -ne 0) { exit 1 }

Write-Host "Monitoring status..."
while ($true) {
    $status = (kaggle kernels status $kernelId).Split("`n")[0]
    Write-Host "Status: $status"

    if ($status -match "complete") { break }
    if ($status -match "error") { break }
    Start-Sleep -Seconds 5
}

Write-Host "Downloading output..."
kaggle kernels output $kernelId -p ./output --force
Write-Host "Done! Output saved to ./output folder."
```

## Step 8: Run Your Project

Whenever you want to run your code on Kaggle's servers:

1.  Open Terminal.
2.  Run:
    ```powershell
    .\run_kaggle.ps1
    ```
3.  Wait for it to finish. Your results/files will appear in the `output/` folder!


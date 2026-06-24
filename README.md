# PDMP Anomaly Detection — Beta Installation Guide

> **Beta note:** There is no installer at this time. Follow these steps to set up the application manually.

## What You'll Download

From the website, you will need to download and **extract** these zip files based on your operating system:

> **Beta note:** You will be provided a link to download the file once you sign a Beta Use Agreement.

| File | Contents |
| --- | --- |
| `Windows (x64).zip` | Executalbes for if you are running tihs on Windows |
| `Linux (x64).zip` | Executables for if you are running this on Linux |
| `MacOS (arm64).zip` | Executable for if you are running on a MacOS on Arm64/Apple Silicon |
| `MacOS (x64).zip` | Executable for if you are running on a MacOS on x64/Intel |
| `zip-geocode.zip` | File used for a fall back if geocoding for an address fails |
| `sample-files.zip` | Zip of files used for testing the system. These are used to test the system. |

### Sample Files

This is a list of the files inside the `sample-files.zip` file

| File | Contents |
| --- | --- |
| `training-data-sample.csv` | Sample file used for training (Optional only if you don't have your own data for training) |
| `monitor-data-sample.csv` | Sample file used for analyzing/monitoring (Optional only if you don't have your own data for training) |
| `pba0020-file1-seed.csv` | Sample file used for triggering the rule PBA0020. This is the first file you will send to the monitor |
| `pba0020-file2-monitor.csv` | Sample file used for triggering the rule PBA0020. This is the second file you will send to the monitor to trigger the rule |

---

## Step 1 — Create Your Application Folder

Create a folder where the application will run. For example:

- **Windows:** `C:\PDMP`
- **macOS/Linux:** `~/pdmp`

This folder is also where your databases, training files, and monitoring files will live.

---

## Step 2 — Extract Zip File

Extract the zip file for your operating system to the folder you created. This will have two executables and other support files. Your application folder should look like this when done:

**Windows example (`C:\PDMP\`):**

```text
C:\PDMP\
├── PDMP.Console.exe
├── PDMP.Web.Console.exe
├── PDMP.Web.Console.staticwebassets.endpoints.json
├── web.config
└── wwwroot\
```

**macOS/Linux example (`~/pdmp/`):**

```text
~/pdmp/
├── PDMP.Console
├── PDMP.Web.Console
├── PDMP.Web.Console.staticwebassets.endpoints.json
├── web.config
└── wwwroot\
```

---

## Step 3 — Prepare Files from the Files Folder

You will next have up to three zip files for processing. Here is what to do with each:

**`zip-geocode.zip`** — Required zip code reference data.
Extract it and place the file somewhere accessible (your application folder is a good spot). The Getting Started guide will walk you through importing it into the application.

**`training-data-sample.csv`** and **`monitor-data-sample.csv`** — Sample data files, only needed if you don't have your own ASAP CSV files.
Extract these and hold onto them for now. After you run the application for the first time (Step 5), it will automatically create `Training-Data` and `Monitor` folders inside your application folder. The Getting Started guide will tell you when and where to drop these files.

---

## Step 4 — Run the Application

Start both applications from the folder you set up in Step 2:

**Web Interface** (start this first):

| OS | How to run |
| --- | --- |
| Windows | Double-click `PDMP.Web.Console.exe` |
| macOS / Linux | `./PDMP.Web.Console` |

**Console Service:**

| OS | How to run |
| --- | --- |
| Windows | Double-click `PDMP.Console.exe` |
| macOS / Linux | `./PDMP.Console` |

Once the web application is running, you will need to give it the path of your working folder which you setup in step 1. After that, open your browser and navigate to `http://localhost:5000`.

> **Windows paths** use  backslashes (`\`). macOS/Linux paths use forward slashes (e.g., `/home/username/pdmp`).
> **macOS note:** You may need to allow the executables to run. Right-click → Open, or run `chmod +x PDMP.Web.Console && chmod +x PDMP.Console` first.

---

## Next Steps

A **Getting Started** guide is built into the application. Once the web interface is running, navigate to the Help section for step-by-step walkthrough instructions.

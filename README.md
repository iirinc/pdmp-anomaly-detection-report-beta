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

## Step 3 — Run the Application

Start the Web Interface applications from the folder you set up in Step 2:

**Web Interface** (start this first):

| OS | How to run |
| --- | --- |
| Windows | Double-click `PDMP.Web.Console.exe` |
| macOS / Linux | `./PDMP.Web.Console` |

Once the web application is running, you will need to give it the path of your working folder which you setup in step 1. After that, open your browser and navigate to `http://localhost:5000`.

> **Windows paths** use  backslashes (`\`). macOS/Linux paths use forward slashes (e.g., `/home/username/pdmp`).
> **macOS note:** You may need to allow the executables to run. Right-click → Open, or run `chmod +x PDMP.Web.Console && chmod +x PDMP.Console` first.

Follow all the instructions given on the Getting Started page on the site. This will provide you with step by step instructions on getting the system running.

---

## Step 4 — Optional - Sample Test Training Data

You will have the option to use pre-built test files that you can use for testing the system before using your live data. You These files are inside the `sample-files.zip` file that you can download.

| File | Contents |
| --- | --- |
| `training-data-sample.csv` | Sample file used for training (Optional only if you don't have your own data for training) |
| `monitor-data-sample.csv` | Sample file used for analyzing/monitoring (Optional only if you don't have your own data for training) |
| `pba0020-file1-seed.csv` | Sample file used for triggering the rule PBA0020. This is the first file you will send to the monitor |
| `pba0020-file2-monitor.csv` | Sample file used for triggering the rule PBA0020. This is the second file you will send to the monitor to trigger the rule |

These would be used in the **Getting Started page** where you would import your training data.

---

## Next Steps

A **Getting Started** guide is built into the application. Once the web interface is running, navigate to the Help section for step-by-step walkthrough instructions if it dosn't already take you there.

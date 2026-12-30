# RQ3 Directory

This directory contains PCART test projects, along with their configuration files, repair reports, and associated environment archives.

## :open_file_folder: Directory Structure
Each subdirectory in `RQ3/` corresponds to a **PCART test project** and contains:
- **`*.json`** → Configuration files required for running PCART.
- **`*.txt`** → Repair reports generated after executing PCART.

### **Example Directory Layout**
```bash
RQ3/
├── AIBO/
│   ├── AIBO.json      # PCART configuration file
│   └── AIBO.txt       # PCART repair report
├── allnews/
│   ├── allnews.json   # PCART configuration file
│   └── allnews.txt    # PCART repair report
```

## :package: Associated Environment Archives

Download the project source code and virtual environments from the `Real-world Python Projects` folder on [Google Drive](https://drive.google.com/drive/folders/1E_8yLmzMew19R8Vs3OjetNDZvtyPMl0x) or [WPS Docs](https://plus.wps.cn/fab/ent/fl/cqWy4wqs2hqP) (faster in China).

For WPS Docs, sign in with a WPS account, select the file, and choose **普通下载** (Standard Download). If the filename ends in `.tar.gz.zip`, unzip it once to get the original `.tar.gz` archive.

### :open_file_folder: Cloud Storage Structure
- **Project source code** comes in a regular ZIP file (e.g., `AIBO.zip`). Unzip it once.
- **Conda environments** for the current and upgraded versions are packaged with `conda pack` as `.tar.gz` files. On WPS Docs, each file has an extra ZIP wrapper (e.g., `AIBO1.10.0.tar.gz.zip`).

### **Example Directory Layout**
The example below shows the environment archives after removing the outer ZIP files.
```bash
./
├── AIBO
│   ├── AIBO1.10.0.tar.gz   # Conda environment (upgraded version)
│   ├── AIBO1.7.3.tar.gz    # Conda environment (current version)
│   └── AIBO.zip            # Project source code
├── allnews
│   ├── allnews3.8.3.tar.gz # Conda environment (upgraded version)
│   ├── allnews4.0.0.tar.gz # Conda environment (current version)
│   └── allnews.zip         # Project source code
```

### :hammer_and_wrench: **Extracting and Using Conda Environments**
Place the `.tar.gz` archive in your Conda `envs` directory, then extract it with `tar` as shown below. Replace `envName` with the archive name without the `.tar.gz` suffix.

```bash
cd /home/usr/anaconda3/envs
mkdir envName
tar -xzvf envName.tar.gz -C envName
```

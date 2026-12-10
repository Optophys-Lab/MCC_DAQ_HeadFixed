# MCC_DAQ_HeadFixed
GUI for acquiring data from an MCC DAQ board (Windows: `mcculw`, Linux: `uldaq`).

This project is based on Artur's MCC_DAQ repo (https://github.com/Optophys-Lab/MCC_DAQ) and adapted to headfixed setups.





## Windows setup

### 1. Install MCC drivers + InstaCal (once per PC)
- Download and install **MCC DAQ Software** from mccdaq.com (includes the UL drivers and InstaCal).
- Plug in the DAQ board.
- Start **InstaCal**, accept the detected board (must be **Board 0**), then **close InstaCal**.
  Closing it writes `C:\ProgramData\Measurement Computing\DAQ\CB.CFG`.
  Without this file, the GUI crashes with `ULError: Error 126: Cannot find CB.CFG file`.

### 2. Create the Python environment
```cmd
cd C:\Users\<user>\Documents\GitHub\MCC_DAQ_HeadFixed
conda create -n mcc_daq python=3.11 -y
conda activate mcc_daq
pip install -r requirements.txt
```

### 3. Run
```cmd
cd C:\Users\<user>\Documents\GitHub\MCC_DAQ_HeadFixed
conda activate mcc_daq
python GUI_my.py
```

## Linux setup
1. Install the MCC **libuldaq** C library (see github.com/mccdaq/uldaq), then:
```bash
conda create -n mcc_daq python=3.11 -y
conda activate mcc_daq
pip install -r requirements.txt
python GUI_my.py
```

## Troubleshooting
- `Error 126: Cannot find CB.CFG` → run InstaCal once and close it (step 1).
- `QEventDispatcherWin32 ... precise timer` warnings → harmless, ignore.
- Settings are loaded from `MCC_settings_default.json`.

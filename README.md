# scikit-rf Applications

## Run Data Grabber on Windows

From the root of this checkout, run the following in PowerShell with Python
3.12. The package versions below were tested together on Windows 11.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install scikit-rf==2.3.0 QtPy==2.4.3 PyQt5==5.15.11 pyqtgraph==0.14.0
$env:QT_API = 'pyqt5'
.\.venv\Scripts\python.exe -m skrf_qtapps.data_grabber
```

Click **Load** and open
[`ring slot array simulation.s2p`](skrf_qtapps/skrf_qtwidgets/example_data/ring%20slot%20array%20simulation.s2p).
Data Grabber plots the four S-parameters in decibels from 75 to 110 GHz.
Select **S21** from the trace list to display just that trace.

This example uses a bundled simulation file and requires no VNA connection.

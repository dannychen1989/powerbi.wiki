**Open Power BI Desktop**
1. Go to File > Options and settings > Options
2. Select Python scripting under the Global settings tab.
3. Note down the path displayed under Detected Python home directories. This is the Python environment Power BI is using.
4. Open a Command Prompt or PowerShell with administrator privileges.
cd C:\Path\To\Python\Environment
5. Run the following command to install the 'matplotlib' library in the Power BI Python environment:
.\Scripts\pip install matplotlib
6. Then restart your BI Desktop

Voila
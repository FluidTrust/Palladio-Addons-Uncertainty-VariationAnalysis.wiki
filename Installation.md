1. Download [this](https://www.eclipse.org/downloads/packages/release/2021-12/r/eclipse-modeling-tools) Version of Eclipse. **Important**: Do not press the orange button but the nondescript link.
![grafik](https://user-images.githubusercontent.com/22868197/192204186-afdb29ba-e1cd-47ff-ae11-0c21e3e9f2ac.png)


2. Clone [this](https://github.com/FluidTrust/Palladio-Addons-Uncertainty-VariationCreation) repository and checkout the branch "fix_components".
3. Clone [this](https://github.com/FluidTrust/Palladio-Addons-DataFlowConfidentiality-Java) repository and checkout the branch "online-shop".
4. Clone the repository we are located right now and checkout the branch "prototype".


5. Start Eclipse and select File > Import > Install > Install Software Items from File
![grafik](https://user-images.githubusercontent.com/22868197/192204451-4de2e062-3df0-46d9-841d-d8230cd5095d.png)

6. Click on "Browse...", navigate to the Palladio-Addons-Uncertainty-VariationAnalysis repository and select required.p2f.
Uncheck "Install latest version of selected software".
![grafik](https://user-images.githubusercontent.com/22868197/192205523-12231db1-2827-48f8-ac84-536a319d3ed6.png)


7. Click "Next" and wait for the solution to calculate.
![grafik](https://user-images.githubusercontent.com/22868197/192205646-0cfa55b6-f843-4256-9fbe-8a6ad655a2cf.png)


8. Click "Next" two times and accept the terms of the license agreements.
9. Click "Finish" and wait for Eclipse to install the packages (bottom right corner).
**IN THE CASE OF ERROR**: Start over from Step 4. It will continue somewhere after the error happened. It should work anyways.
10. Click "Install anyway" on the security warning dialog.
11. Restart Eclipse once promted to apply the software update.
12. Import the three repositories in the following order via File > Import > General > Existing Projects > Browse. First import "Palladio-Addons-DataFlowConfidentiality-Java" then "Palladio-Addons-Uncertainty-VariationCreation" and last "Palladio-Addons-Uncertainty-VariationAnalysis". Always select the root folder and then click on Finish. Click Cancel if any Marketplace solutions pop up.
13. In the Project Explorer navigate to edu.kit.kastel.dsis.fluidtrust.uncertainty.variation.analysis > src > edu.kit.kastel.dsis.fluidtrust.uncertainty.variation.analysis. Right click UncertaintyAnalysisWorkflow > Run as > Java Application.

![grafik](https://user-images.githubusercontent.com/22868197/192209927-9f3d71e8-da08-46e1-b1ed-e67b34486f9e.png)


14. Hopefully the analysis will run through without an error!

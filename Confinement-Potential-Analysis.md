## Summary

[I. Introduction](./Confinement-Potential-Analysis-Example/##I Introduction)

[II. Chamber Geometry](./Confinement-Potential-Analysis-Example/##II-Chamber-Geometry)

[III. Particle tracking](./Confinement-Potential-Analysis-Example/##III-Particle-tracking) 

[IV. Analyzing results](./Confinement-Potential-Analysis-Example/##IV-Analyzing-results) 

##I Introduction

Confinement potential analysis includes the following steps;
* Chamber geometry calculation (in Matlab)
* Particle identification and tracking (in ImageJ)
* Post tracking processing (in Matlab)
* Data analysis (in Matlab)

In this wiki, each of these steps is explained in detail.

<!---
#### Data
The experimental data include  Scans of;
* Interferometry fringes
* Dye fluorescence
* Movies of freely diffusing DNA
The data is collected using an instrument control software called Micro-Manager(MM). The MM saves data by creating a folder, whose name is current date (e.g 2015_03_30). This folder also contains subfolders
#### Analysis codes
-->

Since most of the analysis is done in Matlab, a lot of coding has been generated for this purpose. Most of these codes are object oriented, and can be found in the [`LabAnalysisCodes`](https://github.com/leslielab/LabAnalysisCodes) repository in Github. The main objects in the Matlab codes are [`Scan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/Scan.m) and [`Dataset`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/DataSet.m) objects. The `Scan` is inherited by three other objects; the [`dnaScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/dnaScan.m), the [`dyeScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/dyeScan.m) and the [`fringeScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/fringeScan.m). It is these 3 objects that are used to load and prepare data for analysis. The `Dataset` object is made by combining the 3 scan objects, as described below.


##II Chamber Geometry

Experiments are performed in CLiC confined flow-cells, hence the analysis relies on the expected geometry of these flow-cells. When the CLiC lens pushes on the flow-cell, the spacing between the cover-slips is expected to have a two dimensional polynomial shape. 

Input Data;

* Dye fluorescence: Gives us information about dye intensity as a function of position in the chamber.
* Interference fringes: Gives us a contour map, with dark rings at all points whose heights are a multiple of the incident wavelength. 

### 1. Create [`fringeScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/fringeScan.m) and [`dnaScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/dnaScan.m)
The fringeScan and the dnaScan are created exactly the same way. Note that the Scan constructor expects a csv file with the name 'fringeName_data.csv'. This file contains information about the dimensions of the scan, used for uploading data.

Example run;

1. Set parameters
```matlab 
dnaType = 'Scans';
fringeName = 'fringe1'; fringeName is the prefix in the scan names
dataName = '2014_12_5';% Main folder
scanDir = ['C:\Users\Leslie Lab\Desktop\Active\Albert\Data\' dataName slash];
% directory path for the folder with the scan data to be loaded
```
2. Create a fringeScan object, import raw data and compose it. 
```matlab
fringe=fringeScan(scanDir,fringeName);
fringe.importData(1);
% Where the input '1' specifies which frame to use. 
fringe.composeScan;% Stitch scan FoVs.   
```
The imported data is stored in the 'rawData' property of the fringeScan.

Composing data involves stitching together the different field of views (FoVs), to form a single image of the scanned area. By default the composeScan function composes the 'rawData'. However, if a different scan is specified in the varargin inputs, it will be used. The resulting image is stored in the 'composedScan' property of the Scan  object.
### 2. Create [`dyeScan`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/dyeScan.m)
The dyeScan object is also created as described above. However, the scan data is normalized before composing it. In the experiments, dye fluorescence is activated by a non-uniform (Gaussian) laser beam. Hence even though the fluorescence is a function of the chamber height, it also depends on the laser beam profile. The normalization is performed to eliminate the effect of the beam.

Example run;

1. set parameters
```matlab 
dyeName = 'dye1';
percentContrast = 0.3; % For image display
maskSigma = 0.15; % Percent of probe max allowed by probeMask
radialWeightExponent = -1/2;
dyeFilterSize = 5;
scanDir=[dataDir 'Dye/Scans/' dyeName '/'];
```
2. create the `dyeScan` object, import raw data and normalize it with the probe fit
```matlab
dye=dyeScan(scanDir,dyeName);
dye.importData(1);
dye.dyeRemoveProbe(ProbeIm,maskSigma,percentContrast,'RadialWeightExponent',radialWeightExponent);`
dye.composeScan('probeNormData');
dye.medFiltScan(dyeFilterSize);
```
The `dye.dyeRemoveProbe` function fits the probe image to a 2D gaussian fit (probeFit). The probeFit is formed using the [`NormalizeProbe`](https://github.com/leslielab/LabAnalysisCodes/blob/master/Laser%20Profile%20Normalization/NormalizeProbe.m) function. The probeFit is the used to normalize rawData of imported into the `dye` object, in part 3.

   ![Probe normalization](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/ProbeNorm.jpg)

5. compose the normalized data of dyeScan
```matlab
dye.composeScan('probeNormData');
dye.medFiltScan(dyeFilterSize);
```

The images below are for a sample image, before and after normalizing it with the probeFit. The resulting image is much more even at the center, however, the edges are still skewed. Hence, only the center part of the scans are used in the analysis. As a result a probeMask is created.

   ![Probe Normalization](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/ProbeNormalization.jpg)

   The images above show;
   * A raw image(before normalizing)
   * A medFilt image(the raw image filted with a median filter, to remove noise)
   * A probeFit image (this is a Gaussian fit of the probe image)
   * A normalized image. The normalization is performed as follows;


   ![RawImageCrossSection](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/RawImageCrossSections.jpg)
   ![CorrectedImageCrossSection](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/CorrectedImageCrossSections.jpg)

The image below shows the probeMask. It is designed to select the part(specified by the `maskSigma` in the inputs) of the probe image closer to the point of highest intensity. 

   ![ProbeMask](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/ProbeCenterMask.jpg)


### 3. Create `scanMask`

This is designed to select only the desired areas in the scan, and also to avoid the computational expense of using several thousand points in the polynomial fit. The masks are created by the [`createMasks`](https://github.com/leslielab/LabAnalysisCodes/blob/master/createMasks.m) function. The function can create different types of masks, and can also combine them as required


Example run;

1. Create a mask 2D object. This is required an input for the other masks.

 ```matlab
 scanMasks = createMasks(dye.composedScan,'2D',[]);
 ```
2. Create a CircularMaskCenter mask object. This masks out the center of the chamber map.

 ```matlab
 scanMasks = createMasks(dye.composedScan,'DonutHoleMask',scanMasks,...
linePeriod,'Radius',donutHoleRadius,'CircularMaskCenter',circularMaskCenter);
 ```
3. Create an OuterCircularMask object.  This masks out the peripheral area of the chamber map.

 ```matlab
 scanMasks = createMasks(dye.composedScan,'OuterCircularMask',scanMasks,...
linePeriod,'CircularMaskCenter',circularMaskCenter);`
 ```
4. Create an ProbeMask object. This mask is made up by reproducing the probeMask for each FoV.

 ```matlab
 scanMasks = createMasks(dye.composedScan,'ProbeMask',scanMasks,linePeriod,...
'DyeProbeFit',dye.probeFit,'ProbeIntensityMax',probeIntensityMax,...
'PropIntensityMin',propIntensityMin,'FoVdim',FoVdim);`
 ```
5. Combine the three masks

 ```matlab
 scanMasks = createMasks(dye.composedScan,'CombinedMask',scanMasks,...
linePeriod,'MasksToCombine','probeMask'; 'outerCircularMask'; 'donutHoleMask');`
 ```

![CombinedMask](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/CombinedMaskForPolyFit.jpg)

### 4.  Calculate chamber geometry


Chamber geometry is calculated by the `dyeScan.dyePolyfitn` function of the `dyeScan` object. `dyeSCan.dyePolyfitn` calls the [`polyfitn`](https://github.com/leslielab/LabAnalysisCodes/blob/master/Dye%20Fitting%20Routines/PolyfitnTools/polyfitn.m) function to calculate a 2D polynomial fitting model. `polyfitn` calculates the fitting coefficients by using a linear least squares function with arbitrary constraints ([`lsqlin_arbconstraints`](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/General%20Utilities/lsqlin_arbconstraints.m)). This function uses matlab's  [`lsqlin`](http://www.mathworks.com/help/optim/ug/lsqlin.html) function to guess the initial values. It then uses [`fmincon`](http://www.mathworks.com/help/optim/ug/fmincon.html) to optimize the fitting function, by using nonlinear inequalities and equalities.

Inputs to `polyfitn` include;

* A set of independent variables, dependent variables.

 The x and y positions in the `dyeScan.composedScan` are used as the independent values, while their intensity values are used as the dependent values

* Fitting model terms.

 The model terms are set using the [`ascendingPolyModel`]() function, as an (m x n) numeric array, where each term is the power in the fitting model. For example, a list of terms {constant, x, x^2, y, x*y, y^2} would be defined as [0 0;1 0;2 0;0 1;1 1;0 2].

* it can also take several optional inputs.

 In this analysis the optional inputs are used to provide a non-linear constraint function for the fitting. The non-linear function is created using constraint points, that are selected on fringe map. It is this function that is used to provide the non-linear inequalities/ equalities mentioned above.

<!---
-->

##### 1. Choose fitting constraints


This is done by selecting several points, on the fringe map, with known height ratios. The positions of these points, and their expected height ratios are then used as the constraint points for the fitting function. These points are selected using the [`fringeScan.setConstraintPoints`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/fringeScan.m) function. 

Example run;

`fringe.setConstraintPoints('ImageRange',[]);` When this function is called, it plots the fringe.composedScan image and prompts the user to choose pairs of points on the fringe map. Once a pair of points is chosen, the following questions appear on the input terminal;

* *Are you happy with all the points? y/n [y]:y* When you answer Yes the next question appears. If you answer No the process is restarted.

* *Enter ratio of first to second point to enforce: 2* This is the ratio of the expected height values of the selected points (1st selected point divided the 2nd selected point). For this example the selected points were on the second fringe, and the first fringe.

* *Enter proportional margin around ratio to allow (default = 0.01): 0.02*

* *Add more points? [y]/n: y* If you answer No the function terminates and returns results. If you answer Yes the process is repeated, and you choose additional pairs of points. There's no limit on the number of constraint points, however, 4 pairs seem to work well. Currently the pairs of points are chosen on the first and second dark fringes, and they seem to work well. It's easier to choose points along the horizontal, vertical or diagonal axes.

When points are chosen and the fitting comes out bad this process is repeated.

Outputs;

```matlab
ratioPoints = fringe.constraintPointStruct.ratioPoints;
ratios = fringe.constraintPointStruct.ratios;
signs = fringe.constraintPointStruct.signs;
zeroCorrection = fringe.constraintPointStruct.zeroCorrection;
```

##### 2. Fitting dye fluorescence to a polynomial

The user specifies the order of the polynomial fit to be used. Currently the 4th order polynomial is used.
 
Example run;

1. Specify parameters

 ```matlab
 order=4;
 specifyScan='medFilt';
 fMinConOptions.MaxFunEvals = 1e4;
 fMinConOptions.MaxIter = 4e3;
 ```

2. Fit chamber fluorescence intensity

In the code below, the nonlinear constraint function is created (`nlcfh`), and then the ` dye.dyePolyfitn` function is used to fit the chamber;

  ```matlab
  nlcfh = @(x,scalefact,M,invE)(ratioNonlconFuncMaker(x,order,nvar,ratioPoints,ratios,signs,...
  zeroCorrection,scalefact,M,invE));
  dye.dyePolyfitn(order,scanMasks,specifyScan, scanMasks.grid & scanMasks.combinedMask,...
  'Constraints',[],'NonLCon',nlcfh,'PostFitOffset',[0 -00],'UseQR',1,'FMinConOptions',fMinConOptions);
  ```

3. Check the fitting

A cross-section fitting routine is used to check the accuracy of the fitting;

  `dye.fitCrossSection(scanMasks,order,dye.probeMask)`

  ![DyeFit crosssections](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/DyeFitCrossSections.jpg)

##### 3. Create [`DataSet`](https://github.com/leslielab/LabAnalysisCodes/blob/master/DataSet%20and%20Scan%20Objects/DataSet.m)

The `DataSet` object is created, by combining the `Scan` objects, and the `scanMasks`. This is done using the [`DataSet`](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/DataSet%20and%20Scan%20Objects/DataSet.m) function. This object also contains most of the functions used for the rest of the analysis.

Example run;

`Data=DataSet(dye,fringe,dna,scanMasks,dataName);`

Check the fitting;

![](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/ChamberFitting.jpg)

##### 4. Assign Minima Locations

The minima locations are used for calculating chamber heights from the intensity data. 

`numFringeMinimaToClick = 3;`
`fringe.clickMinima(numFringeMinimaToClick,'DisplayContrast',0.0005);`

##### 5. Calculate the Chamber gap heights

Example run;

```matlab
refractiveIndex = 1.33;
wavelength = 488; % Wavelength of the laser used, in nm
cosTheta = 1/1.41; %Angle of the laser beam, as it goes through the flow-cell
clickMinimum = 2;
dyeFitOrder = 4; %must match order in chamber-height fitting.
numContours = 6; %does not have to match numFringeMinimaToClick
Data.defineMinimaHeights(wavelength/cosTheta,refractiveIndex);
contourHandle = figure;
imshow(fringe.composedScan,[70 80])
hold on
Data.layContours(clickMinimum,dyeFitOrder,numContours,'FigHandle',contourHandle,'UseDiskMask',0); % Sets `Data`'s chamber height
```

### 5. Save/Load Basic Analysis Variables

Example run;

```matlab
specifyVars = dataPropertiesList('BasicDataSet');
saveDir = 'C:\Users\Leslie Lab\Desktop\Active\Albert\Lab Analysis\Confinement Spectroscopy Project\Analysis';
Data.saveVariables(specifyVars,saveDir,dnaName);`
```

##III Particle tracking

Particle tracking is performed in ImageJ. This part can also be performed in Matlab, however the ImageJ tracker is much faster. Before tracking, areas with good statistics for counting are identified and tracking is only performed in these areas.

### 1. Choose Areas to track

Currently this part is done manually, by going through individual FoVs, along a diagonal, and determining which ones are good enough for tracking. The outer FoVs tend to be very dense for tracking, while the ones closest to the center tend to have no freely diffusing particles. Hence a 'doughnut' shaped mask is created as shown below;

Example run;

1. Automatically Make analyze Frames Mask

```matlab
analysisHeights = [205 1080]; %FoVs with any part within these heights are included
boundingHeights = [204 1081];` %Regions between these heights are included
specifyScan='dnaScan';
specifyHeight = 'resizedGapHeight';
Data.mapCornerPixels(specifyScan);
Data.automatedAnalyzeFramesMask(specifyScan,analysisHeights, specifyHeight,'MakeSquareMask');% MakeSquareMask
Data.createAnalyzeMask('BoundingHeights',boundingHeights,'WhichHeight',specifyHeight);`
```

2. Export the masks to Ascii files

```matlab
mkdir([dataDir 'DNA' slash dnaType slash dnaFolder slash 'Masks' slash]);
saveMaskDir = [dataDir 'DNA' slash dnaType slash dnaFolder slash 'Masks' slash];
```

![Tracking regions](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/tracking%20regions.jpg)

### 2. Track Particles

This step is performed using an ImageJ plugin for particle detecting and tracking. It uses "the feature point detection and tracking algorithm" as described by: I. F. Sbalzarini and P. Koumoutsakos. Feature point tracking and trajectory analysis for video imaging in cell biology. J. Struct. Biol., 151(2): 182-195, 2005.

### 3. Post Tracking processing

This step involves, inspecting all the recorded particle trajectories, calculating diffusion coefficients for each trajectory and storing the information about each detected particle in a single table.

Example run; 

```matlab
trajsExpr = 'row(\d*)_col(\d*)_Trajectories';
outRelativeDir = [slash 'cleaned'];
Data.cleanTrajectories(Data.currentParticleParamSet,[saveDir slash Data.name trajRelativeDir],...       outRelativeDir,'OverlayTrajs',1,'StackFilePrefix', dnaName, 'TrajsExpr', trajsExpr, 'TrajFormat',...    trajFormat,'AddRejectMaskBorder', 'False', 'SaveUncut', 'True','TraceHalflengthForMovie',1);
```


##IV Analyzing results

The analysis involves performing calculations on a set of `DataSet` objects. This allows for comparing results from several experiments. The calculations include particle density as a function of confinement height. The particle densities are then used to calculate confinement potential.

### 1. Set paths and parameters
1. Set Matlab paths

```matlab
cd 'C:\Users\Leslie Lab\Documents\GitHub\'
addpath(genpath('LabAnalysisCodes'));
```

2. Set parameters

```matlab
dataName = {'2014_03_6';'2014_03_19';'2014_11_12';'2014_12_5';'2015_02_9';'2015_03_5';'2015_03_6'};
anaDir = '\\arien.physics.mcgill.ca\Leslie\Analysis\Confinement Spectroscopy';
optTagG = {'dna1';'dna1';'dna1';'dna1';'dna1';'dna1';'dna1';'dna1'};
specifyHeight='resizedGapHeight';
cCGvarToLoad = [{'Dlist'};{specifyHeight};{'dnaScan'};{'roiMasks'};{'particleParams'}];
Gsets = cell(length(dataName),1); Cell of DataSet
```

### 2. Calculations for concentration and confinement Potential

The calculations are performed by `DataSet.countingCalculateG` function.

1. Set parameters

```matlab
heightBinSize = [10 10 10 10 10 10 10 10 10 10];
minHeight = [500 200 240 130 80 40 130 200 110];
maxHeight = [1000 800 380 280 220 180 210 450 240];
Na = 6.02e23;
nm3PerL = 1e24;
concBulk = [0.037e-9 0.08e-9 0.09e-9 2.5e-9 5e-9 15e-9 2.5e-9 0.5e-9 4e-9];
Na = 6.02e23;
nm3PerL = 1e24;
```

2. The calculations are performed by;
 * Using a for loop to create several `DataSet `objects
 * Using the `countingCalculateG` function to calculate concentration and confinement potential for each data set
 * Then storing them in the `Gsets` object.

 Example run;

```matlab
for iDS = 1:length(dataName)
  Data = DataSet([],[],[],[],dataName{iDS});
  Data.loadVariables(cCGvarToLoad,anaDir,optTagG{iDS});
  Data.countingCalculateG(specifyHeight,heightBinSize(iDS),...
   minHeight(iDS),maxHeight(iDS),nm3PerL,concBulk(iDS),'UseRejectMasks','true','NumSectors',12);
  Gsets{iDS} = Data;
end
```

3. The figures below illustrate how particle concentration (or Notional particles) are counted.
  * They weighed with Area to get concentration: The chamber is divided into several rings representing the different binning  heights. The areas of the rings are then used to calculate particle concentratoins at the corresponding heights.
  * They are weighed with time because of broken trajectories: Simultaneously, each particle is weighed by the length of time it is seen in the movie. This is done to minimize double counting, of particles during tracking. 

 The calculations are shown below;

  ![NotionalParticlesIm](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/NotionalParticlesIm.jpg)

  ![NotionalParticles](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/NotionalParticles.jpg)

4. Confinement Potential calculations are done using the equations shown below;

  ![changeInFreeEnergy](https://github.com/leslielab/LabAnalysisCodes/blob/ConfinementPotential/Sample%20images/change%20in%20free%20energy.jpg)
### 
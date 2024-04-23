# vmdAssist "Build" menu:

You can convert any sheet structure to a nanotube, nanotorus, spiral nanotube, or spiral sheet using vmdAssist. Here is a simple step-by-step instruction on how to make these structures with vmdAssist.

## Convert sheet structure to **Nanotube**:

### I) First method:

In this example, we will use the orthogonal unit cell of MoS2, which you can find in the link below:  
https://drive.google.com/file/d/19iqs7ERTZ0JWAqdtopxsydK2B5ZZREbk/view?usp=sharing

1.  Load MoS2\_unitcell.pdb in VMD:  
    a) Go to “ File -> New Molecule “ in the VMD Main window.  
    b) Click the “Browse” button.  
    c) Select MoS2\_unicell.pdb from your computer and click on the “Open” button.  
    d) Change the file type to PDB from the list and click the “Load” button.  
    (You can also drag and drop the file into VMD to load it automatically.)

![Load structure](https://i.postimg.cc/7YHcNSZn/I-1.png)

2.  Open vmdAssist from the menu bar, “Externtions -> vmdAssist”

![Open vmdAssist](https://i.postimg.cc/x8YZhzyY/I-2.png)

3.  Click and select the loaded MoS2\_UnitCell.pdb file from the “Molecule list” in the vmdAssist window.

![Selecting molecule](https://i.postimg.cc/q7hW30vf/I-3.png)

4.  From the “Super Cell Builder” tab of the vmdAssist window, enter the desired length of the sheet for x and y directions (e.g., Lx: 50 and Ly: 100). Then click on “Generate” to extend the unit cell and make a sheet. It will add a new molecule.

![Repeate structure](https://i.postimg.cc/MHDLSpdB/I-4.png)

5.  Now select the newly created sheet from the “Molecule list”.

![Select new structure](https://i.postimg.cc/YCjs5kg4/I-5.png)

6.  To build a nanotube from a sheet:  
    a) Go to the “Build” tab of vmdAssist  
    b) Select the “Sheet plane” (e.g., xy, because the generated MoS2 sheet in this example is in the xy plane).  
    c) Select your desired “Rolling direction” (because in this example, MoS2 is in the xy plane, so we have two options: x or y).  
    d) If you need some portion of a nanotube, change the “Arc” value. In this example, leave the “Arc” value at 360 to have a full nanotube.  
    e) Click on the “Nanotube” button to make a nanotube from the sheet.

![Click on Nanotube button](https://i.postimg.cc/3JtqfWy5/I-6.png)


### II) Second method:

If you have a prebuilt sheet structure, take the following steps. In this example, we use Graphene\_50x100nm.pdb file, which you can download from the link below:  
https://drive.google.com/file/d/1tCCcnFeXCDPevi0EzV2gBPCiHooHfCN_/view?usp=sharing

1.  Load “Graphene\_5x20nm.pdb” in VMD:  
    a) Go to “ File -> New Molecule “ in the VMD Main window.  
    b) Click the “Browse” button  
    c) Select “Graphene\_5x20nm.pdb” from your computer and click on the “Open” button.  
    d) Change the file type to PDB from the list and click the “Load” button.  
    (You can also drag and drop the file into VMD to load it automatically.)

![Load strucutre](https://i.postimg.cc/TwvN5Dsm/II-1.png)

2.  Open vmdAssist from the menu bar, “Externtions -> vmdAssist”

![Open vmdAssist](https://i.postimg.cc/x8YZhzyY/I-2.png)

3.  Click and select the loaded “Graphene\_5x20nm.pdb” file from the “Molecule list” in the vmdAssist window.

![Selecting molecule](https://i.postimg.cc/d0yS0B5w/II-3.png)

4.  To build a nanotube from a sheet:  
    a) Go to the “Build” tab of vmdAssist  
    b) Select the “Sheet plane” (e.g., xy, because the graphene sheet for this example is in the xy plane).  
    c) Select your desired “Rolling direction” (because in this example, graphene is in the xy plane, we have two options: x or y).  
    d) If you need some portion of a nanotube, change the “Arc” value. In this example, leave the “Arc” value at 360 to have a full nanotube.  
    e) Click on the “Nanotube” button to make a nanotube from the sheet.

![Click on Nanotube button](https://i.postimg.cc/t4fMyftB/II-4.png)


## Convert sheet structure to **Nanotorus**:

To build a nanotorus from a sheet, follow the above instructions for a nanotube, and just in the last step (I.6.e / II.4.e), click on the “Torus” button.

![Click on Torus button](https://i.postimg.cc/g20CG392/B.png)


## Convert sheet structure to **Spiral Nanotube**:  
Creating a spiral nanotube has the same instructions as creating a nanotube, with some extra settings. For the last step (I.6 / II.4), do the following:  
a) Go to the “Build” tab of vmdAssist and find the “Spiral Nanotube” section.  
b) Enter the number of rings you need (e.g., 3).  
c) Enter the distance between rings in angstrom units (e.g., 10).  
d) Click on the “Build” button to convert the sheet to a spiral nanotube.

![Click on Build button](https://i.postimg.cc/8znqcsDB/C-a.png)
![Spiral strucutre](https://i.postimg.cc/zDS6Wx8f/C-b.png)


## Convert sheet structure to **Spiral Sheet**:

Creating a spiral sheet has the same instructions as creating a nanotube, with some extra settings. For the last step (I.6 / II.4), do the following:  
a) Go to the “Build” tab of vmdAssist and find the “Spiral Sheet” section.  
b) Enter the number of rings you need (e.g., 3).  
c) Enter the distance between rings in angstrom units (e.g., 10).  
d) Click on the “Build” button to convert the sheet to a spiral sheet.

![Click on Build button](https://i.postimg.cc/jjpm69DD/D-a.png)
![Spiral sheet structure](https://i.postimg.cc/LXj7xTPN/D-b.png)
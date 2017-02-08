Welcome to the iago project.

We are a group of researchers working on tools for analysis of molecular dynamics simulations. This kind of simulation is used by chemists and physicists to understand chemical reactions or behaviour at a very detailed level. The researchers who developed the methodology even won the Nobel Price in 1998 and 2013! 

The simulations are done by large and complex simulation packages, but we do not work on them. We rather help researchers understand the results of these calculations and support them in dealing with the huge data sets (up to several TB) that come out of the calculations. The main goal of our tools is to perform the typical analysis tasks interactively (we use jupyter notebooks) but remotely (the analysis is done where the data is, not where the researcher is). You can help us make this happen!

## Idea 1: Create a virtual file system to access remote storage
**Why is this important?** 
When performing the simulations, the data sets are originally created in HPC data centers which even can be on a different continent. Transferring the full data is expensive and slow. But much of the data is kept just for documentation purposes. For analysis, we only need a subset. But without abstraction layer, dealing with this in every analysis module is tricky. Therefore, we need this very fundamental building block set up properly. We have a proof-of-concept, but this has to be done properly.

**What needs to be done?** 
Usually, access to the compute clusters is possible via SSH (or more precisely SFTP). There is a python library paramiko for SSH access, but it needs to be properly interfaced. In other cases, FTP, HTTP and even cloud storage is commonly used. For this, we think about including rclone/acd_cli, but we are open to smarter ideas.

**How difficult is this idea?**
SFTP, FTP, and HTTP are medium level challenges, but cover most use cases. Interfacing more complex protocols without dedicated libraries is much harder, but we think that with rclone/acd_cli, this should be a medium level challenge as well.

**Where can I find more information?**
- SSH/SFTP in python: http://www.paramiko.org/
- FTP and HTTP in python: http://docs.python-requests.org/en/master/
- rclone: http://rclone.org/
- acd_cli: https://github.com/yadayada/acd_cli
- Issue tracker for this: [#9](/ferchault/iago/issues/9)

**Who would be my mentor?**
Guido would be mentoring this project: http://guido.vonrudorff.de/ 

## Idea 2: Add support for more simulation codes
**Why is this important?** 
Scientists often use different codes for the calculation. This can be the case because one particular code has a feature they need or because one code scales better to a large compute cluster. However, for analysis, you need the same information from all the tools. And this is where iago comes in: all plain-text and binary output of the calculations are stored in the same NoSQL database. This unifies the access from the researchers and enables reusing existing codes for analytical problems. Otherwise, researchers spend countless hours converting file formats and grepping for data just to get stuck over some subtle change like change of units...

**What needs to be done?** 
We will provide example files and point out which quantity needs to be extracted and how the units have to be in the final database. For unit conversion, we will use the pint library. The sample log files from the different calculations are also the unit tests to be integrated with our CI.

**How difficult is this idea?**
This is a entry to medium level project. There are related projects like the NOMAD initiative which may be helpful for the detailed specs. Guidance in particular on the science part will be available at all times.

**Where can I find more information?**
- pint: https://pint.readthedocs.io/en/0.7.2/
- NOMAD: http://nomad-repository.eu/cms/
- Issue tracker for this: [#10](/ferchault/iago/issues/10)

**Who would be my mentor?**
Antoine would be mentoring this project.

## Idea 3: Link gromacs toolchain
**Why is this important?** 
The name iago is a pun on the figure Iago from Shakespeare's play Othello. In it, the "honest Iago" is being all but honest, because people blindly trust him and never check his statements. In research this has to be avoided at all cost: people (and research money) is relying on information to be correct. To avoid bugs, we want to leverage well-tested and fast tools that are already available, but cumbersome to use with distributed storage and various different codes. Gromacs is one of the tools that have been around for decades. However, they have their very own file format nobody else uses... We want to convert data from the database into their format and then use the fast analysis tools.

**What needs to be done?** 
For converting the spatial data to the gromacs format, there is a python library (MDAnalysis). For the Gromacs tools, there are python wrappers (see below). For the gromacs metadata (which sadly is required by the tools), there is a script in TCL that would be needed to be adapted to python.

**How difficult is this idea?**
This is an medium level project and requires careful work. 60% of the project is stitching the libraries together to talk to each other. The other 40% are about converting their output to the iago database format, which mostly means parsing plain-text files. The logic is trivial, but the edge cases are plenty.

**Where can I find more information?**
- Python Gromacs wrapper: https://github.com/Becksteinlab/GromacsWrapper
- MDAnalysis: http://www.mdanalysis.org/
- Gromacs metadata: topotools writegmxtop, https://sites.google.com/site/akohlmey/software/topotools
- Issue tracker for this: [#11](/ferchault/iago/issues/11)

**Who would be my mentor?**
Antoine would be mentoring this project.

## Idea 4: Visualise structures in jupyter notebooks
**Why is this important?** 
Being told "imagine three points in space with mutually identically distances" or seeing a triangle are two vastly different ways of perceving information. Same applies to researchers. Sometimes, you want to check whether a certain molecule is still looking sane in the simulation. Sometimes, you want to get a quick refresher on the geometry of a molecule you worked with years ago. Sometimes, you just enjoy looking at pretty visualisations for a second... In all these cases, it is important to visualise how the atoms in the simulation move through space as the chemical reaction evolves. 

**What needs to be done?** 
Visualise 3D point clouds in a jupyter notebook widget, likely using OpenGL. Use any library you always wanted to use (d3, plotly.js, ...). You can read the 3D data from an iago API, but should be able to render this in the browser standalone. You can let python to the heavy lifing using numpy or the browser (of course, python preferred, since this scales better). 

**How difficult is this idea?**
This one is hard. There are several libraries for visualising points and 3D objects in a browser. But some of them are hardly fast and we need them to scale to 100.000 points in space in the best case and would be fine with a solution that can draw 1.000 atoms reasonably quick. Many current implementations rely on 3D renderers like mayavi, but these renders are complex to set up and not widely available.

**Where can I find more information?**
- Mayavi: http://docs.enthought.com/mayavi/mayavi/
- d3: https://d3js.org/
- plotly.js: https://plot.ly/javascript/
- Issue tracker for this: [#12](/ferchault/iago/issues/12)

**Who would be my mentor?**
Guido would be mentoring this project: http://guido.vonrudorff.de/ 
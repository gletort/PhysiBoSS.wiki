<h1><a class="anchor" id="sec1"></a>
Presentation</h1>
<p><code>PhysiBoSS</code> (PhysiCell-MaBoSS) is adapted version of <code>PhysiCell</code> (see <a href="http://physicell.mathcancer.org">physicell.mathcancer.org </a>) to integrate in it boolean network computation inside each cell. <code>PhysiCell</code> is developped in Paul Macklin's lab (<a href="mathcancer.org">mathcancer.org</a>). <code>MaBoSS</code> and <code>PhysiBoSS</code> are developped in the Computational Systems Biology of Cancer group (<a href="http://sysbio.curie.fr">sysbio.curie.fr</a>) <br/>
 Code is written in <code>C++</code> and open-source. In <code>PhysiCell</code>, there are two main part: <code><a class="el" href="namespace_bio_f_v_m.html">BioFVM</a></code> part which handle the diffusion/production of molecules (e.g. oxygen) and the <code>PhysiCell</code> part that handle the cells themselves. A cell can have a "classic" implementation of the cell cycle (adapted from <code>PhysiCell1.0</code> initial implementation), or a cell cycling mode determined by a boolean network assigned to each individual cell (using <code>MaBoSS</code>). Could be easily adapted to other network or implementation.</p>
<p><br/>
 </p>
[[https://github.com/gletort/PhysiBoSS/blob/master/doc/imgs/hello.png|alt=PhysiCell-MaBoSS example]]
<p> <br/>

3 executables are proposed in the PhysiBoSS release: <code>PhysiBoSS</code> which handles the actual simulation, <code>PhysiBoSS_CreateInitTxtFile</code> which offers the possibility to automatically generate an initial state of the simulation file and <code>PhysiBoSS_Plot</code> which allows the user to create an svg file showing a snapshot of the simulation at a specific time point.</p>
<h1><a class="anchor" id="sec2"></a>
How to use</h1>
<h2><a class="anchor" id="sub"></a>
Compiling PhysiBoSS</h2>
<p> PhysiBoSS should be compatible with most Linux and MacOS systems. For Windows operating system or others non compatible systems, a Docker version will be proposed soon. C++ compiler with OpenMP support is required. </p>
<p>First, install and compile <code>MaBoSS</code>, by going into the <code>MaBoSS</code> directory and type 'make'. Or directly type 'make maboss' in the main <code>PhysiBoSS</code> directory. Then type 'make' in the main directory to compile everything. The executables will be created in the 'bin' directory if all goes well. It requires a recent version of c++, at least c++11. Can be compiled in Debug, Release or Proliling modes, to set in the <code>Makefile</code> file, default is Release mode which is the fastest mode.</p>
<p> Summary of the steps to download and install PhysiBoSS on Linux system:
<code>
git clone https://github.com/gletort/PhysiBoSS.git
cd PhysiBoSS
cd MaBoSS
make
cd ..
make
</code>
</p>

<p>To generate/update code specific documentation, type 'make doc' in the main directory. The documentation is generated with <code>doxygen</code>, it can be configured in the <code>Doxyfile</code> file present in this directory.
It will generate the documentation files in the 'doc/html' folder (initially empty in the repository). You can visualize it in any browser by opening 'doc/html/index.html' file. 
</p>

<h2><a class="anchor" id="ub0"></a>
Running one simulation</h2>
<p>An 'output' and 'microutput' directories should be present in the main directory of the simulation from which the executable will be called. Ideal structure would be to have a simulation directory containing the parameter file (e.g. <code>parameter.xml</code>), the initial configuration file (optional, e.g. <code>init.txt</code>) and the outputs folder. Informations files will be created in this directory (<code>report.txt</code>). Information on how the simulation is running (initialisation completed or not, current time, wall time) are printed to the screen, we redirected them to the file <code>msg.txt</code> when running them through automated script. <code>report.txt</code> gives a quick summary of the simulation, with the number of cells that divided or die in between output times. In the folder 'output', txt files named 'cells_' followed by the time value are written during the simulation, containing the current cells states (position/size/cycle state).</p>
[[https://github.com/gletort/PhysiBoSS/blob/master/doc/imgs/simulation.png|alt=Simulation organization]]

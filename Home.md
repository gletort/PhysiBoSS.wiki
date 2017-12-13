<h1><a class="anchor" id="sec1"></a>
Presentation</h1>
<p><code>PhysiBoSS</code> (PhysiCell-MaBoSS) is adapted version of <code>PhysiCell</code> (see <a href="http://physicell.mathcancer.org">physicell.mathcancer.org </a>) to integrate in it boolean network computation inside each cell. <code>PhysiCell</code> is developped in Paul Macklin's lab (<a href="mathcancer.org">mathcancer.org</a>). <code>MaBoSS</code> and <code>PhysiBoSS</code> are developped in the Computational Systems Biology of Cancer group (<a href="http://sysbio.curie.fr">sysbio.curie.fr</a>) <br/>
 Code is written in <code>C++</code> and open-source. In <code>PhysiCell</code>, there are two main part: <code><a class="el" href="namespace_bio_f_v_m.html">BioFVM</a></code> part which handle the diffusion/production of molecules (e.g. oxygen) and the <code>PhysiCell</code> part that handle the cells themselves. A cell can have a "classic" implementation of the cell cycle (adapted from <code>PhysiCell1.0</code> initial implementation), or a cell cycling mode determined by a boolean network assigned to each individual cell (using <code>MaBoSS</code>). Could be easily adapted to other network or implementation.</p>
<p><br/>
 </p>
[[https://github.com/gletort/PhysiBoSS/doc/imgs/hello.png|alt=PhysiCell-MaBoSS example]]
<p> <br/>

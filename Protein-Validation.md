
## Definition:
Macromolecular structure validation is the process of evaluating
reliability for 3-dimensional atomic models of large biological molecules
such as proteins and nucleic acids.

## SAVES

SAVES (https://saves.mbi.ucla.edu/) is a set of different validating tools like VERIFY
3D, ERRAT2, PROVE, and PROCHECK. In Verify 3D, the models are
assigned “PASS” if more than 80% of the amino acids have scored &gt; = 0.2 in
the 3D/1D profile. In ERRAT2, models with score more than 95% are
considered to have good resolution. In PROVE, based on the percentage of
buried atoms, the models are assigned: error (&gt; 5%), warning (1%–5%), or
pass (&lt; 1%). In PROCHECK, models with over 85% of the residues in the
core regions of the Ramachandran plot are considered to be good models.

## ProTSAV

ProTSAV (http://www.scfbio-iitd.res.in/software/proteomics/protsav.jsp) is a meta-
server, which has a collection of model quality assessment programs that
evaluate the quality of a protein and correctness of the structural model. It
predicts a global quality score for submitted input structure. This global quality
score is derived from the quality assessment of different validation tools
(modules) selected by user. Thus, ProtSAV furnishes better insights of input
protein structure to the user with its global quality assessment score. 
In case of single pdb file user will get a color plot representing quality of input protein structure. Green color indicates the input structure to be in 0-
2 Å rmsd, yellow color indicates 2-5 Å, orange color indicates 5-8 Å and red color
indicates input structure to be beyond 8 Å.
Visualization of fMRI brain activity associated with music - Julia Giesen, 20/12/2026

Music can activate lots of different brain regions. In this assignment I visualized which regions were found to be associated with listening to music in different fMRI studies.

The data I used was downloaded from Neurosynth, "a platform for large-scale, automated synthesis of functional magnetic resonance imaging (fMRI) data". Neurosynth data: https://neurosynth.org/analyses/terms/music/

Additionally, I made a histogram to visualize the distribution of positive z-scores in the music-related brain regions.



Table of contents:
- README.md --> the file you are reading right now.
- anatomical.nii --> anatomical data on which a statistical map is plotted, retrieved from Neurosynth.
- fMRI_visualized_by_Julia.ipynb --> the Jupyter Notebook containing the code I wrote.
- music_uniformity-test_z_FDR_0.01.nii --> fMRI data related to music, retrieved from Neurosynth.
- screenshot.png --> evidence of the pull request I performed, containing feedback on another Jupyter Notebook.



Python packages used:
- glob module
- plotting module from nilearn package
- nibabel
- matplotlib.pyplot

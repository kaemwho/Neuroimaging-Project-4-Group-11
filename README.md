# Neuroimaging-Project-4-Group-11
Spatial mapping of BOLD changes associated with EEG band power fluctuations: simultaneous EEG-fMRI

Group 11 : João Barreiro - ist1116485, Ivan Carvalho - ist1112263, Josephine Johnsen - ist1119282, Meline Karaoglanyan - ist1119270, Danai Proot - ist1116502

# Abstract 

Simultaneous EEG-fMRI acquisition integerates high-temporal electrophysiological dynamics with high-spatial hemodynamic mapping. This framework is particularly interesting because it allows us to map the metabolic signatures of specific neural oscillations and better understand the complex neurovascular coupling underlying cognitive states. This project uses an EEG-informed fMRI framework to investigate the coupling between spectral power fluctuations and BOLD signal changes during a motor imagery neurofeedback task, using data from a healthy 25-year-old male (OpenNeuro ds002336). 

The workflow involved fMRI processing including motion correction, slice-timing correction and spatial smoothing as well as ICA denoising of EEG signals followed by spectral decomposition into delta, theta, alpha and beta bands. These power time courses were convolved with the hemodynamic response function and integrated into first-level General Linear Models (GLM) to identify regions of significant EEG-BOLD correlation. By comparing models using absolute and relative band power, we assessed how normalization strategies influence the spatial characterization of this coupling.

# Bibliography
Abreu, R., Leal, A., & Figueiredo, P. (2018). Eeg-informed fmri : A review of data analysis methods. Frontiers in Human Neuroscience, 12. https://doi.org/10.3389/fnhum.2018.00029

Gonçalves, S. I., de Munck, J. C., Pouwels, P. J. W., Schoonhoven, R., Kuijer, J. P. A., Maurits, N. M., Hoogduin, J. M., Van Someren, E. J. W., Heethaar, R. M., & Lopes da Silva, F. H. (2006). Correlating the alpha rhythm to BOLD using simultaneous EEG/fMRI : Inter-subject variability. NeuroImage, 30(1), 203‑213. https://doi.org/10.1016/j.neuroimage.2005.09.062

Lioi, G., Cury, C., Perronnet, L., Mano, M., Bannier, E., Lécuyer, A., & Barillot, C. (2020). Simultaneous EEG-fMRI during a neurofeedback task, a brain imaging dataset for multimodal data integration. Scientific Data, 7(1), 173. https://doi.org/10.1038/s41597-020-0498-3 


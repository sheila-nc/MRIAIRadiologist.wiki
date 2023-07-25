2023-07-17
=========

1) Investigate the dataset by using the 3D slicer
2) Using PyDICOm and SimpleITK to go through some patient samples.
3) Using PyDICOM and SampleITK to read DICOM Header and DICOM Series.
3) Visualize the DICOM slice by using Matplotlib.
4) Look at the clinical data and identify the possible target (ER, PR and HER2, recurrence, Patient (Pathology) Complete Response (pCR).
5) Identify the number of samples and number of patients

2023-07-17
=========

1) Visualize MRI DICOM pixel values cross patients
    1.1) Largest value
    1.2) Smallest value
2) Get intercept and slope values which are stored inside the DICOM header of DICOM images
3) What are ER, PR, and HER2?
**Estrogen receptors (ER)** are groups of proteins which are found inside cells and are activated by the estrogen hormone.
Similar are the **progesterone receptors (PR)** but activated by the progesterone hormone.
Breast cancers may have one, both or none of the receptors. When they have the estrogen receptors or the progesterone receptors they are called **ER-positive or PR-positive** respectively. If the cancers are **hormone receptor positive** (have ER, PR or both) can be treated with hormone therapy drugs that lower estrogen levels or block estrogen receptors and tend to grow more slowly. In the case of **hormone receptor negative** (no ER nor PR) treatment with hormone therapy drugs is not helpful for these cancers and tend to grow faster.
**HER2 ** is a protein that helps breast cancer cells grow quickly. Breast cancer cells with higher than normal levels of HER2 are called **HER2-positive**. These cancers tend to grow and spread faster than breast cancers that are **HER2-negative**, but are much more likely to respond to treatment with drugs that target the HER2 protein.

4) Normalization

    4.1) Convert DICOM to NIFTI files

    4.2) Apply normalization z-scores

5) Identify the number of positive and negative samples:
    * ER:    686 positive | 236 negative
    * PR:    598 positive | 324 negative
    * HER2:  163 positive | 759 negative


6) Identify the interval of slices that contains the breast organ
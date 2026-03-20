# Decoupling Product Selectivity in Electrocatalytic CO2 Reduction by Steering the Interfacial Water Structure

*Yu Yang, Jun Wang, Yaohui Shi, Xue Han, Yuhang Wang, Biswaranjan Mohanty, Yongxiang Liang, Mianqi Xue, 
Jie Zeng, Tongliang Liu\*, Aoni Xu\*, Fengwang Li\**

Achieving precise control over reaction pathways in the electrochemical CO2 reduction reaction (CO2RR) 
is a central challenge. Silver, for instance, is widely recognized for its high selectivity toward carbon 
monoxide (CO). Here, we demonstrate a strategy to steer the selectivity of Ag away from CO and toward 
formic acid (HCOOH) by engineering the nanoscale structure of water at the electrode–electrolyte interface. 
Using a polymeric cation, poly(diallyldimethylammonium chloride) (PDDA), in an alkali-metal-cation-free, 
strongly acidic electrolyte, we create a hydrophobic interfacial environment that promotes weakly 
hydrogen-bonded, “free-like” water (f-H2O). Using operando spectroscopy and isotope labeling, we establish 
a direct, quantitative correlation between the abundance of f-H2O and HCOOH selectivity. Electrochemical 
analyses and theoretical simulations using density functional theory and ab initio molecular dynamics 
suggest that the f-H2O-rich environment opens a distinct mechanistic channel for HCOOH formation via a direct, 
energetically favorable \*H + CO2 hydrogenation reaction, a pathway disfavored in conventional 
alkali-metal-cation-based electrolytes where strongly hydrogen-bonded water (h-H2O) facilitates the 
\*COOH pathway to CO. These findings highlight that the tuning of interfacial water structure is powerful 
in overriding the intrinsic selectivity of a catalyst and rationally directing CO2RR pathways.

## Dataset

The file *dataset_ag_h2o.xyz* contains the training set used for the machine learning model in this work, 
comprising 1440 samples. All configurations correspond to water molecules on a silver surface, including 
systems with potassium ions or PDDA ions. The reference labels were obtained using the Vienna Ab Initio 
Simulation Package (VASP). We employed the Perdew–Burke–Ernzerhof (PBE) functional, and the inner electrons 
were described using the projector-augmented wave (PAW) method. Van der Waals interactions in water were 
not considered in this dataset. Therefore, after training, the machine learning model should be used in 
conjunction with an appropriate empirical dispersion correction (e.g., DFT-D2 or DFT-D3) for simulations.

## Refs

YANG, Yu, et al. Decoupling Product Selectivity in Electrocatalytic CO2 Reduction by Steering the Interfacial 
Water Structure. Journal of the American Chemical Society, 2026, 148, 10, 11284–11295.

## Contact

The corresponding authors of this work are
- Tongliang Liu (tongliang.liu@sydney.edu.au)
- Aoni Xu (aoni.xu@sydney.edu.au)
- Fengwang Li (fengwang.li@sydney.edu.au)


# Welcome back to the GCBS 5086 Wikipage

## Business for today *April 1st, 2021*<br />
1) Artificial Intelligence (AI)! -ppt <br />
2) Introduction to profile Hidden Markov Models -ppt <br />
3) pHMMs: MagicLamp <br />
4) Some useful tricks for the projects <br />
5) Open project discussion time <br />


All questions regarding this work can be directed to:  

**Gustavo A. Ramírez**<br />
email: ramirezg@westernu.edu<br />
Twitter: @zombiephylotype<br />
https://orcid.org/0000-0001-8122-4898 <br />

As before, we will get everyone on board with the proper software and data for today via binder! <br />

# Binder

[![Binder](https://mybinder.org/badge_logo.svg)](https://gesis.mybinder.org/binder/v2/gh/biovcnet/bvcn-binder-magiclamp/master?urlpath=lab) <-- click here to begin <br />

(Initially forked from [here](https://github.com/binder-examples/conda). Thank you to the awesome [binder](https://mybinder.org/) team!)

Just click the launch/binder icon and enter a fully-functional UNIX working environment! When ready, click on the $_Terminal icon to start a terminal window. This is your work environment, as before 💻  


## 1. Magic Lamp


<details>
<summary> Consolidaded package of HMM for metabolisms interest </summary>
<br>
Once in MagicLamp, let' start by having a look around the home directory: 
<br><br>

```{!, cache=TRUE}
ls
```

Here we see two other directories labeled MagicCave and test_dataset <br />

Take a minute to explore those two directories and let's talk about what we find there... <br />
Play around with the cd, cd .., ls, and ls -lht commands! For example: <br />

```{!}
cd /home/jovyan/MagicCave
cd
cd /home/jovyan/test_dataset
```
We see that the MagicCave folders stores all the genies and hmm in directories accordingly labeled!<br />
The test_dataset directory contains the following six genomes: <br />
-rw-r--r-- 1 jovyan jovyan 2.8M May 12  2020 Mariprofundus_ferrooxydans_PV-1.fna<br />
-rw-r--r-- 1 jovyan jovyan 6.6M May 12  2020 Pseudomonas_aeruginosa_PA01.fna<br />
-rw-r--r-- 1 jovyan jovyan 5.6M May 12  2020 Rhodopseudomonas_palustris_TIE-1.fna<br />
-rw-r--r-- 1 jovyan jovyan 5.0M May 12  2020 Shewanella_oneidensis_MR-1.fna<br />
-rw-r--r-- 1 jovyan jovyan 2.3M May 12  2020 Desulforudis_audaxviator_MP104C.fna<br />
-rw-r--r-- 1 jovyan jovyan 4.8M May 12  2020 Magnetospirillum_magneticum_AMB-1.fna<br />









# Important points here!: <br />

1) Every "metagenome file" here is actually predicted proteins from the metagenome rather than genes. <br />

The sole exception is the MAG file: Alpha_MAG_56.fasta. (why you ask?: I didn't know how much data I could pre-load to binder, that is, adding the nucleotide fasta (largest files) and  amino acid fasta eats up storage space quickly!). Just know that for every AA file there is also a nucleic acid file from which the proteins were predicted!<br />

2) Predicted protein files (.faa) are the input for KEGG annotation using a KOALA (examples coming up!). <br />

**Now, for the MAG nucleotide file (Alpha_MAG_56.fasta), we will generate the AA file (.faa) and get annotations using KEGG Ghost Koala from scratch!** <br />

# BIG PICTURE HERE: The annotation files for each metagenome (.txt files) are what we need to run KEGGdecoder!!!! <br />


# Takehome points: <br />
To annotate a genome/MG/MT and eventually predict metabolic pathways with KEGG decoder you will need to: <br />
i) Take the DNA file (.fasta) and predict proteins using prodigal/prokka <br />
ii) Take the predicted AA file (.faa) and submit it to KEGG Koala <br />
iii) Get the Koala annotations (.txt) and use as input for KEGG decoder <br />
iv) Get a cool KEGG decoder pathway completion heat map and enjoy! 🤓 

</pre>
</details>







# Welcome back to the GCBS 5086 Wikipage

## Business for today *April 1st, 2021*<br />
1) Artificial Intelligence (AI)! -ppt <br />
2) Introduction to profile Hidden Markov Models -ppt <br />
3) pHMMs: MagicLamp <br />
4) Open project discussion time <br />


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

Here we see two other directories labeled **MagicCave** and **test_dataset** <br />

Take a minute to explore those two directories and let's talk about what we find there... <br />
Play around with the cd, cd .., ls, and ls -lht commands! For example: <br />

```{!}
cd /home/jovyan/MagicCave
cd
cd /home/jovyan/test_dataset
```
We see that the MagicCave folders stores all the genies and hmm in directories accordingly labeled!<br />
The test_dataset directory contains the following six genomes: <br />

```{!}
ls -lht /home/jovyan/test_dataset
```

Before moving on, let's upload more data!:<br />
I've made the following marine metagenomes public 🌊  🧬 :<br />

Arctic Sediment MG: https://figshare.com/s/0a2d466242c0661395df<br />
Adriatic Sediment MG: https://figshare.com/s/fffb629d461fe2c65efe<br />
Juan de Fuca Crustal Fluids MG: https://figshare.com/s/9bc655d956cc1e7f2e17<br />
Eastern Pacific Waters MG: https://figshare.com/s/693834794ec769076f32<br />
Indian Coastal Sediment MG: https://figshare.com/s/fe52bfcd15d0d02cb9b0<br />

Next, we will upload the first two MGs to our binder and place them all in a single directory called MarineMGs as follows:<br />
1) Rather than clicking on the hyperlink direclty, copy and paste the http for each one of the first three MGs (Arctic and Adriatic) to separate tabs in your current browser window. <br />
2) Download each file to your computer. <br />
3) Upload these two files from your computer to your binder by using the "up arrow" icon the top left of the binder terminal..<br />
4) Once all three files make it to you binder do as follows: <br />

```{!}
mkdir MarineMGs
mv *.fasta MarineMGs
```
Check to make sure that your MGs are indeed safe and sound in the new directory:

```{!}
cd MarineMGs/
ls
```
Looks good! <br />

Now that the files we plan on analyzing are in folders, let's get back to the home directory:  <br />

```{!}
cd
```

**Moving on to some specialized analyses**: <br />

```{!}
MagicLamp.py
```

Typing in **MagicLamp.py** lets us see the many "Genies" available to investigate our data!<br />

Today, we will investigate Fe (FeGenie) and Light (Lucifer) cycling/activity potential in our MGs and Genomes as follows: <br />

**I. Fe-cycling in MGs**<br />

The following command will run FeGenie on our newly uploaded marine MGs: <br />

```{!}
MagicLamp.py FeGenie -bin_dir MarineMGs/ -bin_ext fasta --meta -out MGs_FeGenie_out
```
Let's break down the command line structure:<br />

MagicLamp.py is the "wrapper" for various "Genies". <br />

Here we use MagicLamp to run FeGenie specifically. <br />

We tell MagicLamp to tell FeGenie that what we need analyzed (MGs) is stored in a directory called MarineMGs as files that end with ".fasta".
These are not genomes, they are metagenomes, we thus specify with "--meta". Finally, we would like our results written to a new directory called MGs_FeGenie_out.

What you'll see (~6min wait time):
1) "Finding ORFs": A program called prodigal is predicting proteins from open reading frames in the MGs.
2) HMMs are being used to identified key Fe-cycling homologues in the MGs.
-Done!<br />


**II. Fe-cycling in Genomes**<br />

Similarly: <br />
Note: wait time 4 mins.<br />

```{!}
MagicLamp.py FeGenie -bin_dir test_dataset/ -bin_ext fna -out Genomes_FeGenie_out
```
Note that a few things have change in the structure of this command: <br />
- We have changed the directory where we are telling MagicLamp to direct FeGenie <br />
- The extension or suffix on the file is now fna (even though both file types were still fasta) <br />
- The name of the directory where we will find results reflect that these will be results from our FeGenie genome run <br />
- The "--meta" flag has been omitted (the flags works to tell prodigal that it is dealing with MGs rather than Genomes, thus not needed here!)<br />


**III. Light functions in Metagenomes**<br />

Similarly: <br />
Note: wait time 4 mins.<br />

```{!}
MagicLamp.py Lucifer -bin_dir MarineMGs/ -bin_ext fasta --meta -out MGs_Lucifer_out
```

**IV. Light functions in Genomes**<br />

Similarly: <br />
Note: wait time 2 mins.<br />

```{!}
MagicLamp.py Lucifer -bin_dir test_dataset/ -bin_ext fna -out Genomes_Lucifer_out
```
<br />

**Congrats!!!:** 🎊 🍾 <br />
**You have used AI/MachineLearning to analyze an extensive collection of biological data!** 💻 🧬 🤓 <br />

Our results are stored in the following directories:<br />

Genomes_FeGenie_out<br />
Genomes_Lucifer_out<br />
MGs_FeGenie_out<br />
MGs_Lucifer_out<br />

Let's peek into Genomes_FeGenie_out: <br />

```{!}
cd Genomes_FeGenie_out
ls
```
The hardcore stats behind every HMM result here are found in the HMM_results directory.<br />
Have a look! <br />
However, those results are a bit beyond the scope of this class... We will focus on the following summary.csv files: <br />

FeGenie-geneSummary.csv<br />
FeGenie-heatmap-data.csv<br />

FeGenie-geneSummary.csv: Contains information on each protein in our genomes identified as homologous to Fe-cycling genes, specifying the i) gene categories, ii) genomes where it is found, iii) location within that genome, and iv) AA sequence. <br />

FeGenie-heatmap-data.csv: More importantly for us, this file contains a .csv summary of the results which may be downloaded and visualized in excel as a heatmap!. 



**Let's explore the results**: <br />
1) Download the FeGenie-heatmap-data.csv found in the Genomes_FeGenie_out directory. 
2) Note: Name your download Genome_FeGenie-heatmap-data.csv or something that will let you differentiate that file from the MGs FeGenie-heatmap-data.csv file when downloaded to your computer. 
3) Open it in excel, go to **conditional formatting** (see icon below) and set up a color scheme of your choice.


<img align="center" width="900" src="https://github.com/bassiousmaximus/images/blob/main/Screen%20Shot%202021-03-30%20at%208.52.08%20PM.png">   <br />

Here, we see that *Pseudomona*s sp. and *Rhodopseudomonas* sp. have the genetic potential for siderophore synthesis and transport! This genotype, when when manifested in the phenotype, makes *Pseudomonas* sp. and relatives **notorious Fe thieves!**

Similarly download Lucifer results on the MGs and make a heatmap on excel:<br />

<img align="center" width="900" src="https://github.com/bassiousmaximus/images/blob/main/ScreenMGLucifer.png"> <br />


Interesting... do these results make sense for **sediment** metagenomes? - Let's think about it a bit...<br />




# Takehomes!: <br />

1) Machine Learning algorithms can help assign protein family membership to proteins sources from large biologically collections. <br />

2) This is about as close as we can get to assessing function from a genetic perspective <br />

3)  The "geneis" facilitate massively-parallel analyses that are more nuanced than "pathway-level detection" using KEGG, while being faster and self-contained (in MagicLamp). <br />




## 1. Magic Lamp


<details>
<summary> Consolidaded package of HMM for metabolisms interest </summary>
<br>
Once in MagicLamp, let' start by having a look around the home directory: 
<br><br>

```{!, cache=TRUE}
ls
```

Here we see two other directories labeled **MagicCave** and **test_dataset** <br />

Take a minute to explore those two directories and let's talk about what we find there... <br />
Play around with the cd, cd .., ls, and ls -lht commands! For example: <br />

```{!}
cd /home/jovyan/MagicCave
cd
cd /home/jovyan/test_dataset
```
We see that the MagicCave folders stores all the genies and hmm in directories accordingly labeled!<br />
The test_dataset directory contains the following six genomes: <br />

```{!}
ls -lht /home/jovyan/test_dataset
```

Before moving on, let's upload more data!:<br />
I've made the following marine metagenomes public 🌊  🧬 :<br />

Arctic Sediment MG: https://figshare.com/s/0a2d466242c0661395df<br />
Adriatic Sediment MG: https://figshare.com/s/fffb629d461fe2c65efe<br />
Juan de Fuca Crustal Fluids MG: https://figshare.com/s/9bc655d956cc1e7f2e17<br />
Eastern Pacific Waters MG: https://figshare.com/s/693834794ec769076f32<br />
Indian Coastal Sediment MG: https://figshare.com/s/fe52bfcd15d0d02cb9b0<br />

Next, we will upload the first two MGs to our binder and place them all in a single directory called MarineMGs as follows:<br />
1) Rather than clicking on the hyperlink direclty, copy and paste the http for each one of the first three MGs (Arctic and Adriatic) to separate tabs in your current browser window. <br />
2) Download each file to your computer. <br />
3) Upload these two files from your computer to your binder by using the "up arrow" icon the top left of the binder terminal..<br />
4) Once all three files make it to you binder do as follows: <br />

```{!}
mkdir MarineMGs
mv *.fasta MarineMGs
```
Check to make sure that your MGs are indeed safe and sound in the new directory:

```{!}
cd MarineMGs/
ls
```
Looks good! <br />

Now that the files we plan on analyzing are in folders, let's get back to the home directory:  <br />

```{!}
cd
```

**Moving on to some specialized analyses**: <br />

```{!}
MagicLamp.py
```

Typing in **MagicLamp.py** lets us see the many "Genies" available to investigate our data!<br />

Today, we will investigate Fe (FeGenie) and Light (Lucifer) cycling/activity potential in our MGs and Genomes as follows: <br />

**I. Fe-cycling in MGs**<br />

The following command will run FeGenie on our newly uploaded marine MGs: <br />

```{!}
MagicLamp.py FeGenie -bin_dir MarineMGs/ -bin_ext fasta --meta -out MGs_FeGenie_out
```
Let's break down the command line structure:<br />

MagicLamp.py is the "wrapper" for various "Genies". <br />

Here we use MagicLamp to run FeGenie specifically. <br />

We tell MagicLamp to tell FeGenie that what we need analyzed (MGs) is stored in a directory called MarineMGs as files that end with ".fasta".
These are not genomes, they are metagenomes, we thus specify with "--meta". Finally, we would like our results written to a new directory called MGs_FeGenie_out.

What you'll see (~6min wait time):
1) "Finding ORFs": A program called prodigal is predicting proteins from open reading frames in the MGs.
2) HMMs are being used to identified key Fe-cycling homologues in the MGs.
-Done!<br />


**II. Fe-cycling in Genomes**<br />

Similarly: <br />
Note: wait time 4 mins.<br />

```{!}
MagicLamp.py FeGenie -bin_dir test_dataset/ -bin_ext fna -out Genomes_FeGenie_out
```
Note that a few things have change in the structure of this command: <br />
- We have changed the directory where we are telling MagicLamp to direct FeGenie <br />
- The extension or suffix on the file is now fna (even though both file types were still fasta) <br />
- The name of the directory where we will find results reflect that these will be results from our FeGenie genome run <br />
- The "--meta" flag has been omitted (the flags works to tell prodigal that it is dealing with MGs rather than Genomes, thus not needed here!)<br />


**III. Light functions in Metagenomes**<br />

Similarly: <br />
Note: wait time 4 mins.<br />

```{!}
MagicLamp.py Lucifer -bin_dir MarineMGs/ -bin_ext fasta --meta -out MGs_Lucifer_out
```

**IV. Light functions in Genomes**<br />

Similarly: <br />
Note: wait time 2 mins.<br />

```{!}
MagicLamp.py Lucifer -bin_dir test_dataset/ -bin_ext fna -out Genomes_Lucifer_out
```
<br />

**Congrats!!!:** 🎊 🍾 <br />
**You have used AI/MachineLearning to analyze an extensive collection of biological data!** 💻 🧬 🤓 <br />

Our results are stored in the following directories:<br />

Genomes_FeGenie_out<br />
Genomes_Lucifer_out<br />
MGs_FeGenie_out<br />
MGs_Lucifer_out<br />

Let's peek into Genomes_FeGenie_out: <br />

```{!}
cd Genomes_FeGenie_out
ls
```
The hardcore stats behind every HMM result here are found in the HMM_results directory.<br />
Have a look! <br />
However, those results are a bit beyond the scope of this class... We will focus on the following summary.csv files: <br />

FeGenie-geneSummary.csv<br />
FeGenie-heatmap-data.csv<br />

FeGenie-geneSummary.csv: Contains information on each protein in our genomes identified as homologous to Fe-cycling genes, specifying the i) gene categories, ii) genomes where it is found, iii) location within that genome, and iv) AA sequence. <br />

FeGenie-heatmap-data.csv: More importantly for us, this file contains a .csv summary of the results which may be downloaded and visualized in excel as a heatmap!. 



**Let's explore the results**: <br />
1) Download the FeGenie-heatmap-data.csv found in the Genomes_FeGenie_out directory. 
2) Note: Name your download Genome_FeGenie-heatmap-data.csv or something that will let you differentiate that file from the MGs FeGenie-heatmap-data.csv file when downloaded to your computer. 
3) Open it in excel, go to **conditional formatting** (see icon below) and set up a color scheme of your choice.


<img align="center" width="900" src="https://github.com/bassiousmaximus/images/blob/main/Screen%20Shot%202021-03-30%20at%208.52.08%20PM.png">   <br />

Here, we see that *Pseudomona*s sp. and *Rhodopseudomonas* sp. have the genetic potential for siderophore synthesis and transport! This genotype, when when manifested in the phenotype, makes *Pseudomonas* sp. and relatives **notorious Fe thieves!**

Similarly download Lucifer results on the MGs and make a heatmap on excel:<br />

<img align="center" width="900" src="https://github.com/bassiousmaximus/images/blob/main/ScreenMGLucifer.png"> <br />


Interesting... do these results make sense for **sediment** metagenomes? - Let's think about it a bit...<br />




# Takehomes!: <br />

1) Machine Learning algorithms can help assign protein family membership to proteins sources from large biologically collections. <br />

2) This is about as close as we can get to assessing function from a genetic perspective <br />

3)  The "geneis" facilitate massively-parallel analyses that are more nuanced than "pathway-level detection" using KEGG, while being faster and self-contained (in MagicLamp). <br />





















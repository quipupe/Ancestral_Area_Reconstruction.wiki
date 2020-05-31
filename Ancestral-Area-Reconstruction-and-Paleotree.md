Welcome to the Ancestral_Area_Reconstruction wiki!

## Paleotree

Install packages in R
```
install.packages('paleotree')
install.packages('strap')
```

Load packages
```
library(paleotree)
library(strap)
```
Read information of species and time ranges
FAD: first appearance datum
LAD: last appearance datum

```
ranges <- read.table("ranges_modfin.txt", header = TRUE, row.names = "Species")
head(ranges)
rownames(ranges) #taxa names
dim(ranges) #75 taxa and 2 columns corresponding to FAD and LAD
```
Compare taxa richness against time `taxicDivCont(ranges)`
<img src="https://user-images.githubusercontent.com/65085733/83353917-72947d80-a31b-11ea-90cc-f09484f4c0fa.png" width="1000">

Create discrete categories. Interval: 2 mya
```
rangesDisc <- binTimeData(ranges,int.length = 2)
head(rangesDisc$taxon.times)
dim(rangesDisc$taxon.times) #75 bins or categories
```
`OPTIONAL` To be more specific with time ranges create discrete categories. Interval: 1 mya
```
rangesDisc <- binTimeData(ranges,int.length = 1)
head(rangesDisc$taxon.times)
dim(rangesDisc$taxon.times) #148 bins or categories
```

Rename rownames
```
rownames(rangesDisc$taxon.times)<-c("Acresuchus_pachytemporalis","Acynodon_iberoccitanus","Aktiogavialis_caribesi","Aktiogavialis_puertoricensis","Alligator_mississippiensis","Alligator_prenasalis","Alligator_sinensis","Argochampsa_krebsi","Asiatosuchus_germanicus","Bernissartia_fagesii","Borealosuchus_sternbergii","Boverisuchus_vorax","Brachychampsa_montana","Caiman_crocodilus","Caiman_latirostris","Caiman_wannlangstoni","Caiman_yacare","Centenariosuchus_gilmorei","Crocodylus_acer","Crocodylus_acutus","Crocodylus_affinis","Crocodylus_falconensis","Crocodylus_intermedius","Crocodylus_moreletii","Crocodylus_niloticus","Crocodylus_porosus","Crocodylus_rhombifer","Culebrasuchus_mesoamericanus","Dadagavialis_gunai","Diplocynodon_ratelii","Dollosuchoides_densmorei","Eocaiman_cavernensis","Eogavialis_africanus","Eosuchus_lerichei","Eosuchus_minor","Eothoracosaurus_mississippiensis","Gavialis_bengawanicus","Gavialis_gangeticus","Gavialosuchus_eggenburgensis","Globidentosuchus_brachyrostris","Gnatusuchus_pebasensis","Gryposuchus_colombianus","Gryposuchus_croizati","Gryposuchus_neogaeus","Gryposuchus_pachakamue","Hylaeochampsa_vectiana","Iharkutosuchus_makadii","Ikanogavialis_gameroi","Kentisuchus_spenceri","Kuttanacaiman_iquitosensis","Leidyosuchus_canadensis","Maomingosuchus_petrolica","Maroccosuchus_zennaroi","Crocodylus_cataphractus","Melanosuchus_niger","Mourasuchus_atopus","Navajosuchus_mooki","Osteolaemus_tetraspis","Paleosuchus_palpebrosus","Paleosuchus_trigonatus","Paratomistoma_courti","Piscogavialis_jugaliperforatus","Planocrania_hengdongensis","Purussaurus_neivensis","Sacacosuchus_cordovai","Siquisiquesuchus_venezuelensis","Siwalik_gavialis","Thecachampsa_americana","Thecachampsa_carolinensis","Thoracosaurus_neocesariensis","Tomistoma_coppensi","Tomistoma_dowsoni","Tomistoma_lusitanica","Tomistoma_schlegelii","Voay_robustus")
```

## Reconstruct the tree using range information
The Minimum Branch Length time-scaling algorithm uses the **basic** method and then adjusts divergence dates backwards in time, forcing all branches to be at least as long as some preset constant (for this example, 1 million years)
```
timetree4 <- bin_timePaleoPhy(tree = arbol, timeList = rangesDisc, type = "mbl", vartime = 1, randres = FALSE, add.term = FALSE, ntrees = 1, plot = TRUE)
rangesUsed<-timetree4$ranges.used
write.tree(timetree4, "arbol_tiempo_final.nwk", digits=4) #write a Newick tree
```
Ladderize the tree and show it in a vertical position (16.04.20)
```
geoscalePhylo(ladderize(timetree4),ages=rangesUsed, units = c("Period", "Epoch"), vers="ICS2013",
              cex.tip=0.7,cex.ts=0.7,cex.age=0.6,x.lim=c(-40,148), direction="upwards", width=1, quat.rm = TRUE)
```

<img src="https://user-images.githubusercontent.com/65085733/83355366-bdff5980-a324-11ea-987d-fddba0f8c987.png" width="800">
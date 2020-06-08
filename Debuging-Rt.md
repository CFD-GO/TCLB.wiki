__This is only a snippet__

Most often error occurs in Dynamics.c.Rt, and are usually bit ambigious: 
```
[130] michal@szajtopik>make XXXXXXXXXX                                                                             ~/projekty/TCLB
  RT         CLB/XXXXXXXXXX/Dynamics.c (model)
Error in paste("rho_n(", -U[, 1], ",", -U[, 2], ")") : 
  object 'U' not found
Calls: <Anonymous> -> eval -> eval -> PV -> paste

```

After that, you could run it directly with R, and get way more meaningful output:
```R
michal@szajtopik> R -f CLB/XXXXXXXXXXXX/Dynamics.c.parse-failed.R                

R version 4.0.0 (2020-04-24) -- "Arbor Day"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: x86_64-pc-linux-gnu (64-bit)

R is free software and comes with ABSOLUTELY NO WARRANTY.
You are welcome to redistribute it under certain conditions.
Type 'license()' or 'licence()' for distribution details.

R is a collaborative project with many contributors.
Type 'contributors()' for more information and
'citation()' on how to cite R or R packages in publications.

Type 'demo()' for some demos, 'help()' for on-line help, or
'help.start()' for an HTML browser interface to help.
Type 'q()' to quit R.

> # RTemplate genereted code.
> ############# RT standard functions ########
> 
> printf = function(...) {
+   cat(sprintf(...))
+ }
> quiet.source = function(..., comment="# ") {
+   f=textConnection("quiet.source.text","w");
+   sink(f); ret=source(...); sink();
+   close(f);
+   cat(paste(comment,quiet.source.text,"
+ ",sep=""),sep="")
+   ret
+ }
> if (!exists("include.dir")) include.dir=NULL;
> source = function(file,...) {
+   pot = c(file, paste(include.dir,file,sep="/"))
+   sel = sapply(pot,file.exists)
+   sel = which(sel)
+   if (length(sel) < 1)
+     stop("file not found:",file," in include directories:",paste(include.dir,collapse=","))
+   newfile=pot[sel[1]]
+   base::source(file=newfile,...)
+ }
> add.include.dir = function(dir) {
+   if (substr(dir,1,1) != "/") dir = paste(getwd(),dir,sep="/");
+   include.dir <<- c(include.dir,dir)
+ }
> linemark=function(...) {invisible(NULL)}
> 
> ############# Parameters and settings ######
> 
> MODEL="d2q9_scmp_VirtualRhoWBC_WMRT_FMT_HiOrd"
> Options=list(VirtualRhoWBC=TRUE,PrescribedRhoWBC=FALSE,ViscositySmooth=FALSE,ViscositySwich=FALSE,TRT=FALSE,BGK=FALSE,WMRT=TRUE,FMT=TRUE,HiOrd=TRUE)
> add.include.dir("tools")
> add.include.dir("src")
> add.include.dir("models/multiphase/d2q9_scmp")
> setwd("CLB/d2q9_scmp_VirtualRhoWBC_WMRT_FMT_HiOrd/")
> 
> ############# Code from Rt file ############
> 
> 
> 	source("conf.R") ;
> 	c_header();
/*-------------------------------------------------------------*/
/*  CLB - Cudne LB - Stencil Version                           */
/*     CUDA based Adjoint Lattice Boltzmann Solver             */
/*     Author: Lukasz Laniewski-Wollk                          */
/*     Developed at: Warsaw University of Technology - 2012    */
/*-------------------------------------------------------------*/
>     library(polyAlgebra);
> 	source("lib/feq.R")
> 	source("lib/boundary.R")
> 	source("lib/FMT.R")
> 
>     #ph = PV(paste("phi(",-U[,1],",",-U[,2],")"))
>     ph = PV(paste("phi_neib[",1:9-1,"]"))
>     phnb = PV(paste("phi_neib_mask[",1:9-1,"]"))
>     rhos_n =  PV(paste("rho_n(",-U[,1],",",-U[,2],")"))
Error in paste("rho_n(", -U[, 1], ",", -U[, 2], ")") : 
  object 'U' not found
Calls: PV -> paste
Execution halted


```
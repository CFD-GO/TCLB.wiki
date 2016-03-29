First of all, you could check "by hand" how helper functions are working, with

```R
printf = function(...) {
  cat(sprintf(...))
}
quiet.source = function(..., comment="# ") {
  f=textConnection("quiet.source.text","w");
  sink(f); ret=source(...); sink();
  close(f);
  cat(paste(comment,quiet.source.text,"\n",sep=""),sep="")
  ret
}
if (!exists("include.dir")) include.dir=NULL;
source = function(file,...) {
  pot = c(file, paste(include.dir,file,sep="/"))
  sel = sapply(pot,file.exists)
  sel = which(sel)
  if (length(sel) < 1)
    stop("file not found:",file," in include directories:",paste(include.dir,collapse=","))
  newfile=pot[sel[1]]
  base::source(file=newfile,...)
}
add.include.dir = function(dir) {
  if (substr(dir,1,1) != "/") dir = paste(getwd(),dir,sep="/");
  include.dir <<- c(include.dir,dir)
}
linemark=function(...) {invisible(NULL)}

MODEL='d2q9_inc'

add.include.dir('./tools')
add.include.dir('./src')
add.include.dir('./src/d2q9_inc')
#add.include.dir('./CLB/d2q9_inc')
source('conf.R')
source('Dynamics.R')
# NOW YOU HAVE +/- SAME STATE AS AT THE BEGINNING OF Dynamics.c.Rt
```
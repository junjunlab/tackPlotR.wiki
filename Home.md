Eamples for tackPlotR usage

![屏幕截图 2022-06-29 115635](https://user-images.githubusercontent.com/64965509/176348322-c9d1f37b-314b-43ab-9db5-042beafd528d.jpg)

## loadBWfile

This function read your bigwig files and return a data.frame format:

```R
library(tackPlotR)
library(ggsci)
library(rtracklayer)

# 1.load gtf
gtf <- import.gff('Mus_musculus.GRCm38.102.gtf',format = 'gtf') %>% 
  data.frame()

# help
?loadBWfile

file <- c(
  "control.input.bw", "control.ip.bw",
  "t1.input.bw", "t1.ip.bw",
  "t2.input.bw", "t2.ip.bw"
)
samp <- c(
  "control.input", "control.ip",
  "t1.input", "t1.ip",
  "t2.input", "t2.ip"
)
group1 <- c(rep(c("Input", "IP"), 3))
group2 <- c(rep("Control", 2), rep("T1", 2), rep("T2", 2))

# 2.load bw files
allBw <- loadBWfile(file = file, sample = samp, group1 = group1, group2 = group2)

# check
head(allBw,3)

#   seqnames   start     end   score        sample group1  group2
# 1        1       1 3001485  0.0000 control.input  Input Control
# 2        1 3001486 3001490 12.5599 control.input  Input Control
# 3        1 3001491 3001510 25.1199 control.input  Input Control
```

## plotTrack

This function read your bigwig files to plot track with gene structure:
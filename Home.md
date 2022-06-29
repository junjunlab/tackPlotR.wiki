# Eamples for tackPlotR usage

![屏幕截图 2022-06-29 115635](https://user-images.githubusercontent.com/64965509/176348322-c9d1f37b-314b-43ab-9db5-042beafd528d.jpg)

## Test data

> 链接：https://pan.baidu.com/s/1BgJdkjPXUL8MAVmTNM-5tg 
> 提取码：axxw 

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

defult plot:

```R

# examples
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "group1",
  facetVars = "sample"
)
```
![image](https://user-images.githubusercontent.com/64965509/176348805-a248ebe4-64bb-4b69-8998-12459b724fdf.png)

change aes variable:

```R
# change aes variable
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "sample",
  facetVars = "sample"
)
```

![image](https://user-images.githubusercontent.com/64965509/176348924-9a7e0ef1-ff5d-4454-8ec3-84e025529427.png)

change track colors:

```R
# change track colors
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "sample",
  facetVars = "sample",
  trackCol = pal_lancet()(6)
)
```

![image](https://user-images.githubusercontent.com/64965509/176349037-528853a5-f57c-44ec-90fe-2f74da81dc8a.png)

draw multiple genes:

```R
# draw multiple genes
plotTrack(
  gtfFile = gtf,
  gene = "Tnf",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "group1",
  facetVars = "sample",
  multiple = TRUE,
  myTransId = c("ENSMUST00000025263", "ENSMUST00000167924")
)
```

![image](https://user-images.githubusercontent.com/64965509/176349140-29fa50fc-c34b-4f60-b73e-c1f9d3452898.png)

change facet fill colors:

```R
# change facet fill colors
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "group1",
  addfacetCol = TRUE,
  facetVars = "sample",
  facetFill = pal_d3()(6),
  borderCol = rep("white", 6)
)
```

![image](https://user-images.githubusercontent.com/64965509/176349299-4bd3a898-ed8a-4041-8265-d1115fd44ee9.png)

add one facet:

```R
# add one facet
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "group1",
  facetVars = c("group2", "group1"),
  addfacetCol = TRUE,
  facetFill = c(pal_d3()(3), pal_npg()(6)),
  borderCol = rep("white", 9)
)
```

![image](https://user-images.githubusercontent.com/64965509/176349503-62e6fcc7-524a-443c-8962-697e3d2e82cf.png)

add more one facet:

```R
# add more one facet
plotTrack(
  gtfFile = gtf,
  gene = "Actb",
  arrowCol = "black",
  bigwigFile = allBw,
  sampleAes = "group1",
  facetVars = c("group2", "group1", "sample"),
  addfacetCol = TRUE,
  facetFill = c(pal_d3()(3), pal_npg()(6), pal_locuszoom()(6)),
  borderCol = rep("white", 15)
)
```

![image](https://user-images.githubusercontent.com/64965509/176349570-76699684-c212-4f92-a2d9-958b674af312.png)

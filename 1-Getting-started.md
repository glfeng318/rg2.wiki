# Installation
rg2 is not published to CRAN:
```
pak::pkg_install("glfeng318/rg2")
```

# opt

All rg2 options are same as [G2Plot options](https://g2plot.antv.antgroup.com/en/).

you can build opt like:

```
opt = g2_scatter(mpg, 'displ', 'hwy')

opt = g2_scatter(mpg, 'displ', 'hwy') |> 
  g2_opt(
    legend=list(position='right'),
    color='class',
    shape='circle'
  )
```
✨✨✨ 
- `g2_xxx()` build the basic mapping options
- `g2_opt()` build options in free style

# usage

```
library(rg2)

g2_scatter(mpg, 'displ', 'hwy') |> 
  g2_opt(
    legend=list(position='right'),
    color='class',
    shape='circle'
  ) |> 
  g2()
```
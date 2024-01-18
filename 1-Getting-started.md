# Installation
rg2 is not published to CRAN:
```
pak::pkg_install("glfeng318/rg2")
```

# opt

All rg2 options are same as [G2Plot options](https://g2plot.antv.antgroup.com/en/).

you can build opt in 3 ways:

1. build opt with `list()` function
```
opt = list(
  xField='displ',
  yField='hwy',
  colorField='class',
  shape='circle',
  legend=list(position='right')
)
```
2. build opt from json with `jsonlite::fromJSON()` function
```
opt = g2_opt_from_json('{"xField":"displ","yField":"hwy","colorField": "class", "shape":"circle","legend":{"position":"right"}}')
```
3. build opt with `g2_opt()` function
```
opt = g2_scatter(mpg, 'displ', 'hwy') |> 
  g2_opt(
    legend=list(position='right'),
    color='class'
    shape='circle'
  )
```

# usage

```
library(rg2)
```
you can render a plot in two ways:

**plot with g2plot() function**
```
data(mpg, package = 'ggplot2')
opt = list(
  xField='displ',
  yField='hwy',
  colorField='class',
  shape='circle',
  legend=list(position='right')
)
g2plot(mpg,'scatter', opt)
```

**plot with g2() function and functions with `g2_` prefix**
```
opt = g2_opt_from_json('{"xField":"displ","yField":"hwy","colorField": "class", "shape":"circle","legend":{"position":"right"}}')
g2plot(mpg,'scatter', opt)

# g2 with options that made by plot function with prefix 'g2_' and g2_opt()
g2_scatter(mpg, 'displ', 'hwy') |> 
  g2_opt(
    legend=list(position='right'),
    color='class'
    shape='circle'
  ) |> 
  g2()
```
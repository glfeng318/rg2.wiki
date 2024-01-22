# g2_histogram

g2_histogram(data, binField, StackField=NULL)

Common configuration options include: 
- `binNumber` Set the box width of the histogram. BinWidth affects how many boxes the histogram is divided into. Cannot be used with BinNumber.
- `binWidth` Set the number of histogram boxes. BinNumber affects the width of each column after histogram boxes.

```
data = data.frame(v=rnorm(1000))
g2_histogram(data, binField = 'v') |> g2()
g2_histogram(data, binField = 'v') |> g2_opt(binWidth=0.1) |> g2()
g2_histogram(data, binField = 'v') |> g2_opt(binNumber=100) |> g2()
```

# g2_liquid

[G2Plot options](https://g2plot.antv.antgroup.com/en/api/plots/liquid)

**basic usage**
```
g2_liquid(0.618) |> g2()
```

**shape**

There are five built-in shapes for liquid plot: `circle` `diamond` `triangle` `pin` `rect`. It aslo supports custom shape if shape is a js callback function to build path.
```
g2_liquid(0.618) |> g2_opt(shape='diamond') |>  g2()

g2_liquid(0.618) |> g2_opt(shape='triangle') |>  g2()

g2_liquid(0.618) |> g2_opt(shape='pin') |>  g2()

g2_liquid(0.618) |> g2_opt(shape='rect') |>  g2()

# callback shape
g2_liquid(0.618) |> 
  g2_opt(shape=htmlwidgets::JS(
    "(x,y,width,height) => {
       const w=width/2;
       const h=height/2;
       return [['M', x - x / 3, y - h],
               ['L', x + w, y - y / 3],
               ['L', x + x / 3, y + h],
               ['L', x - w, y + y / 3],
               ['Z']]}
    ")) |>
  g2()
```

**:sparkles: pattern**

Set the pattern style of the geometries.
`dot`, `line`, `square`

```
g2_liquid(0.618) |> g2_opt(pattern=list(type='line')) |> g2()

g2_liquid(0.618) |> g2_opt(pattern=list(type='dot')) |> g2()

g2_liquid(0.618) |> g2_opt(pattern=list(type='square')) |> g2()
```

# g2_tiny_xxx
g2_tiny_column, g2_tiny_area and g2_tiny_line have similar opt
```
g2_tiny_column(abs(rnorm(100))) |> g2(height = 50)

# pattern
g2_tiny_column(abs(rnorm(10))) |> g2_opt(pattern=list(type='dot')) |> g2(height = 50)

g2_tiny_column(abs(rnorm(10))) |> g2_opt(pattern=list(type='line')) |> g2(height = 50)

g2_tiny_column(abs(rnorm(10))) |> g2_opt(pattern=list(type='square')) |> g2(height = 50)

# annotations
g2_tiny_column(abs(rnorm(50))) |>
  g2_opt(annotations=list(list(type='line',start=c('min','mean'),end=c('max','mean')))) |>
  g2(height = 50)
```

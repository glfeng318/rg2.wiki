
### why legend option not work as expect?
```
g2_scatter(iris, 'Sepal.Length', 'Sepal.Width') |>
    g2_opt(
        legend=list(position='right'),
        color='Species',
        shape='circle'
    ) |>
    g2()
```
in about code, `legend` has position value `right`, but it was work as expect, the legend still on the bottom.
the reason is, G2Plot / G2 render legend with rules:
- When colorField existed and legend is not false, color legend will be rendered.
- When shapeField existed and legend is not false, shape legend will be rendered. You can set `shapeLegend: false` to hide shape legend.

so changing the `color` in g2_opt to `colorField` in g2_scatter will make it work:
```
g2_scatter(iris, 'Sepal.Length', 'Sepal.Width',colorField='Species') |>
    g2_opt(
        legend=list(position='right'),
        shape='circle'
    ) |>
    g2()
```
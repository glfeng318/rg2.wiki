G2Plot options are JavaScsript objects.

In R, some complex structures, such as nested lists and vectors, do not comply with the format of G2Plot options when converted to JavaScript objects.

Here are some special configurations you can

The following special configurations can be used for reference when using rg2 to plot.

**`c()` or `list()`**

how to build the following opt?
```
// js objects
{
...
annotations: [
    // avg line
    {
        type: 'line',
        start: ['min', 'mean'],
        end: ['max', 'mean']
    }
],
...
}
```

```
# NOT WORK
opt = g2_opt(annotations=c(list(type='line',start=c('min','mean'),end=c('max','mean'))))
# work as expected
opt = g2_opt(annotations=list(list(type='line',start=c('min','mean'),end=c('max','mean'))))
```

rg2 use jsonlite::toJSON to covert opt(R object) into G2Plot options(js object)
```
> jsonlite::toJSON(c(list(x=1,y=2)), auto_unbox = T)
{"x":1,"y":2} 
> jsonlite::toJSON(list(list(x=1,y=2)), auto_unbox = T)
[{"x":1,"y":2}] 
```
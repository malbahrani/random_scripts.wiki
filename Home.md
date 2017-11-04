# Unix scripts:

Append a header using `sed`:  

`sed -i $'1 i\id\tfilename\tmd5\tsize\tstate' segment_a[b-z]`
  
- `$`: permits adding `\t`, `\n` to the expression.  
- `segment_a[b-z]`: this will append to the `segment_a` files that its name ends with `[b-z]` letters  



# Pandas scripts:  

Know the maximum width of columns:   

`pd.options.display.max_colwidth` 

Adjust the the width, by simply assigning a value:  

`pd.options.display.max_colwidth = 500`  

Extract string from column values:  

`pd.Series.extract('(TCGA-\w{2}\-)', expand=False)`  
- I am using `(` and `)` to signify the `capturing group` i.e. the group of regex that I want to capture.     
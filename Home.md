# Unix scripts:

Append a header using `sed`:  

`sed -i $'1 i\id\tfilename\tmd5\tsize\tstate' segment_a[b-z]`
  
- `$`: permits adding `\t`, `\n` to the expression.  
- `segment_a[b-z]`: this will append to the `segment_a` files that its name ends with `[b-z]` letters.  
  
Split large file into file with smaller chunks using `split`:  

`split -l 50 manifest.txt segment_`  
  
- `-l` option to specifies the number of lines (chunks) that we would like to be in each of the smaller files.  
- `manifest.txt`, is the large `filename` to be chunked.  
- `segment_`, is a prefix that will be used in front of each of the smaller files' names.  
  
Run a command iteratively on each of the files using a `for` loop:  
```
for file in ./*  
do  
    gdc-client download -m "$file"  
done
```       
    
# Pandas scripts:  

Know the maximum width of columns:   

`pd.options.display.max_colwidth` 

Adjust the the width, by simply assigning a value:  

`pd.options.display.max_colwidth = 500`  

Extract string from column values:  

`pd.Series.extract('(TCGA-\w{2}\-)', expand=False)`  
- I am using `(` and `)` to signify the `capturing group` i.e. the group of regex that I want to capture.     

# <p style="text-align: center;" align="center">markdown2rst</p>

<p style="text-align: center;" align="center">Convert a markdown to reStructured using pandoc  </p>

---

```notes
Version    : 1.0
File Name  : markdown2rst.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : April-02-2020
```

---
    
Convert a markdown to reStructured using pandoc. 
Download pandoc from https://pandoc.org/.
    
To convert all the markdown file in a folder 
specify the first argument as a the folder instead 
of a markdown file.
    

  

## Syntax

```powershell
markdown2rst [<CommonParameters>]  
```

## Parameters

### CommonParameters

This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see 
about_CommonParameters (https:/go.microsoft.com/fwlink/?LinkID=113216).


## Inputs

[System.String[]]
    
    
## Outputs

[System.String[]]
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
markdown2rst file.md
```
    
This will generates file.rst in the same folder
    
    
    
    
##  EXAMPLE 2 

    
```powershell
markdown2rst file.md ./dist/
```
    
This will generates file.rst in the folder ./dist 
relative to the working dir.
    
    
    
    
##  EXAMPLE 3 

    
```powershell
markdown2rst ./md_doc/ ./md_rst/ -Recurse
```
    
Generate the reStructured files for all the markdown 
in the folder ./md_doc/ and it sub folders into the 
folder ./md_rst/.
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

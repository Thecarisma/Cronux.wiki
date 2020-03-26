
# <p style="text-align: center;" align="center">touch</p>

<p style="text-align: center;" align="center">Create a new file in the current directory  </p>

---

```notes
Version    : 1.0
File Name  : touch.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : March-26-2019
```

---
    
Creates an empty file in the current working 
directory.
    

  

## Syntax

```powershell
touch [[-FileName] 
<String>] [<CommonParameters>]  
```

## Parameters

### -FileName :String

the name of the file to create

```powershell
Required?                    false
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### CommonParameters

This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see 
about_CommonParameters (https:/go.microsoft.com/fwlink/?LinkID=113216).


## Inputs

System.String
    
    
## Outputs

    
    
    
    
##  EXAMPLE 1 

    
```powershell
touch file.txt
```
    
Creates the file file.txt in the current folder
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

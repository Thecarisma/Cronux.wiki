
# <p style="text-align: center;" align="center">psdoc</p>

<p style="text-align: center;" align="center">  </p>

---

```notes
Version    : 1.0
File Name  : psdoc.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : March-12-2019
```

---
    
Add the -Verbose switch to see more output in the 
shell
    

  

## Syntax

```powershell
psdoc [-Path] <String> 
[-OutputFolder] <String> [-Silent] [-Recurse] [<CommonParameters>]  
```

## Parameters

### -Path :String

The path to the powershell scri[t to extract documentation

```powershell
Required?                    true
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -OutputFolder :String

the folder to put generated exported documenation

```powershell
Required?                    true
Position?                    2
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -Silent [:SwitchParameter]

whether to print anything to the console

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -Recurse [:SwitchParameter]

generate psdoc in subfolders?

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### CommonParameters

This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see 
about_CommonParameters (https:/go.microsoft.com/fwlink/?LinkID=113216).


## Inputs

None
    
    
## Outputs

System.String
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
psdoc .\ .\dist\cronux_doc\ -Recurse
```
    
    
    
    
    
    
##  EXAMPLE 2 

    
```powershell

```
    
    
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

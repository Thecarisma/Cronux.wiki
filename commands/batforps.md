
# <p style="text-align: center;" align="center">batforps</p>

<p style="text-align: center;" align="center">  </p>

---

```notes
Version    : 1.0
File Name  : batforps.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : Jan-06-2020
```

---
    
    

  

## Syntax

```powershell
batforps [-Command] [-powershell_script_path] 
<String> [-output_folder_path] <String> [-Absolute] [<CommonParameters>]  
```

## Parameters

### -Command [:SwitchParameter]


```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -powershell_script_path :String


```powershell
Required?                    true
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -output_folder_path :String


```powershell
Required?                    true
Position?                    2
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -Absolute [:SwitchParameter]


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

    
    
    
## Outputs

    
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
batforps ./commands/printhead.ps1 ./dist/
```
    
    
    
    
    
    
##  EXAMPLE 2 

    
```powershell
batforps -Command Set-Location ./dist/
```
    
The commands above creates a batch script wrapper for 
the powershell `Set-Location` command
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

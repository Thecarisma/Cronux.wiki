
# <p style="text-align: center;" align="center">psdoc2markdown</p>

<p style="text-align: center;" align="center">  </p>

---

```notes
Version    : 1.0
File Name  : markdownpsdoc.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : Jan-08-2020
```

---
    
Even though this command do a fine job in converting 
a .psdoc file to markdown it not a proper parser, there 
are million ways to do this better, but I go for the 
fastest and hackiest method in this script.
    
Add the -Verbose switch to see more output in the 
shell
    

  

## Syntax

```powershell
psdoc2markdown [-PsDocPath] 
<String> [-OutputFolder] <String> [[-ProjectName] <String>] [-SkipHtml] [-SkipNotes] [-SkipIndex] [-Silent] [-Recurse] 
[<CommonParameters>]  
```

## Parameters

### -PsDocPath :String

The path to the psdoc file or folder to convert to markdown

```powershell
Required?                    true
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -OutputFolder :String

the folder to put generated markdown

```powershell
Required?                    true
Position?                    2
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -ProjectName :String

The project name

```powershell
Required?                    false
Position?                    3
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -SkipHtml [:SwitchParameter]

do not use html to position and format document

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -SkipNotes [:SwitchParameter]

do not add notes detail before description

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -SkipIndex [:SwitchParameter]

do not generate index.md for each folder

```powershell
Required?                    false
Position?                    named
Default value                False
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

generate markdown in subfolders?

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
markdownpsdoc .\dist\cronux_doc\commands\gencert.psdoc .\dist\cronux_markdown\
```
    
    
    
    
    
    
##  EXAMPLE 2 

    
```powershell

```
    
    
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

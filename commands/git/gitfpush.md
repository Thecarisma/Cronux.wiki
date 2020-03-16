
# <p style="text-align: center;" align="center">gitfpush</p>

<p style="text-align: center;" align="center">Add and commit all the edited file to git with the commit message as the variadic arguments without quotes and forcefully push the update to remote  </p>

---

```notes
File Name  : gitfpush.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : Mar-01-2019
```

---
    
A short compact command to quickly add all edited files 
to a commit with the commit messages and forcefully push 
the changes to the currently active branch. 
    
If your push is rejected you should merge or do what is 
right. Force push to wreck havoc.
    

  

## Syntax

```powershell
gitfpush [[-args] <String[]>] 
[<CommonParameters>]  
```

## Parameters

### -args :String[]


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

System.String[]
    
    
## Outputs

some text and analysis I don't need
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
gitfpush from here is the commit message
```
    
your changes will be commit with the message 
"from here is the commit message". The command is 
equivalent to 
git add .; git commit -m "from here is the commit message"; git push origin HEAD
    
    
    
    
##  EXAMPLE 2 

    
```powershell
gitfpush
```
    
This will commit your changes without any messages. 
git add .; git commit -m ""; git push origin HEAD
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux
 - https://git-scm.com/docs/git-add
 - https://git-scm.com/docs/git-commit
 - https://git-scm.com/docs/git-push





    

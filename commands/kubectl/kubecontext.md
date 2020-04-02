
# <p style="text-align: center;" align="center">kubecontext</p>

<p style="text-align: center;" align="center">View and change the kubernetes configuration context  </p>

---

```notes
Version    : 1.0
File Name  : kubecontext.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : March-27-2020
```

---
    
This command list all the context in the current 
kubernetes and also switch the context also if an 
extra parameter is specified.
    
Adding the switch -All without any other parameter 
shows the all the context in the configuration.
    
The -User switch display the first user and the -Users 
list all the users. The switch -User and -Users should 
not be combined.
    

  

## Syntax

```powershell
kubecontext [[-ContextName] <String>] 
[-All] [-User] [-Users] [<CommonParameters>]  
```

## Parameters

### -ContextName :String

the name of the context to switch to

```powershell
Required?                    false
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -All [:SwitchParameter]

view all the context in the configuration

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -User [:SwitchParameter]

display the first user

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -Users [:SwitchParameter]

list all the users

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

System.String
    
    
## Outputs

    
    
    
    
##  EXAMPLE 1 

    
```powershell
kubecontext
```
    
View the current context
    
    
    
    
##  EXAMPLE 2 

    
```powershell
kubecontext -All
```
    
List all the context in the configuration
    
    
    
    
##  EXAMPLE 3 

    
```powershell
kubecontext test
```
    
Switch your kubernetes context to 'test'
    
    
    
    
##  EXAMPLE 4 

    
```powershell
kubecontext prod
```
    
Switch your kubernetes context to 'prod'
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux





    

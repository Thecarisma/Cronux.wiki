
# <p style="text-align: center;" align="center">deletepod</p>

<p style="text-align: center;" align="center">Delete a pod using it full name or select from matching pods.  </p>

---

```notes
Version    : 1.0
File Name  : deletepod.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : March-31-2020
```

---
    
Delete a pod using it full name or select from 
matching pods.
Kubectl is required for this command to work, 
it can be downloaded from 
 - https://kubernetes.io/docs/tasks/tools/install-kubectl/
    

  

## Syntax

```powershell
deletepod [-PodName] <String> 
[<CommonParameters>]  
```

## Parameters

### -PodName :String

the full pod name or matching part of pod name

```powershell
Required?                    true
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

[System.String]
    
    
## Outputs

[System.String[]]
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
deletepod mypod
```
    
Find all pod that match the name 'mypod' the use 
the index to select which pod to delete.
    
    
    
    
##  EXAMPLE 2 

    
```powershell
deletepod mypod-service-5d94df45ff-pnnn
```
    
Delete the pod mypod-service-5d94df45ff-pnnn if found 
in the current context.
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux
 - https://kubernetes.io/docs/reference/kubectl





    

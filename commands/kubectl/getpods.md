
# <p style="text-align: center;" align="center">getpods</p>

<p style="text-align: center;" align="center">List the ip addresses of a url  </p>

---

```notes
Version    : 1.0
File Name  : getpods.ps1
Author     : Adewale Azeez - azeezadewale98@gmail.com
Date       : March-25-2019
```

---
    
Find pod by it name or matching part of a pod name using 
kubectl. Kubectl is required for this command to work, it 
can be downloaded from https://kubernetes.io/docs/tasks/tools/install-kubectl/
    
If more than one pod is found that matches the specified 
name, they will be printed. This command returns an iterabele 
array of the Pod Object.
    
Pod Object
 - ----------
{
Name
Ready
Status
Restarts
Age
Namespace
Priority
PriorityClassName
Node
StartTime
IP
Image      
}
    

  

## Syntax

```powershell
getpods [[-PodName] <String>] 
[-BasicInfo] [-Single] [<CommonParameters>]  
```

## Parameters

### -PodName :String

the full pod name or matching part of name

```powershell
Required?                    false
Position?                    1
Default value                
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -BasicInfo [:SwitchParameter]

this only fetch the basic info of a pod, name, ready, status. restarts, age

```powershell
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false

```

### -Single [:SwitchParameter]

get only the first pod that matches the name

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

[System.String]
    
    
## Outputs

[Pod[]]
    
    
    
    
    
##  EXAMPLE 1 

    
```powershell
getpods mypod-service-5d94df45ff-pnnn
```
    
This will print out the pod detail of that specific pod 
if found else nothin is printed out
    
    
    
    
##  EXAMPLE 2 

    
```powershell
getpods mypod
```
    
If more than one pod has the name 'mypod' all the pod 
with the name 'mypod' will be printed in the terminal
    
    
    
    
    
## Related links

 - https://thecarisma.github.io/Cronux
 - https://kubernetes.io/docs/reference/kubectl





    

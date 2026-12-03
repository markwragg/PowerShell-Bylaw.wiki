# Kubernetes

## SYNOPSIS
A policy on what runs in Kubernetes clusters, for Mode = 'Microsoft.Kubernetes.Data'. Use it
instead of Effect.

## SYNTAX

```
Kubernetes [[-Options] <Object>] [-Effect <Object>] [-TemplateUrl <String>] [-TemplateFile <String>] [-MutationUrl <String>] [-MutationFile <String>] [-ApiGroups <Object>] [-Kinds <Object>] [-Namespac
es <Object>] [-ExcludedNamespaces <Object>] [-LabelSelector <Object>] [-Values <IDictionary>] [-Source <Object>] [-Warn <Object>] [<CommonParameters>]
```

## DESCRIPTION
The rule is a Gatekeeper constraint template, or for Mutate a Gatekeeper mutation, given as
a URL or a local file, which is embedded. The other options say what in the cluster the
constraint applies to, and the values it is given. Resource names the cluster types,
Microsoft.ContainerService/managedClusters and Microsoft.Kubernetes/connectedClusters, with
no block.

One-line form:  Kubernetes -Effect (Param Effect) -TemplateUrl https://... -Kinds Pod
Hashtable form: Kubernetes @{ Effect = (Param Effect); TemplateUrl = 'https://...'; Kinds = 'Pod' }

## USED IN
Policy

## EXAMPLES

### Example 1
```powershell
Kubernetes -Effect (Param Effect) -TemplateFile ./templates/block-host-namespace.yaml -Kinds Pod -ExcludedNamespaces (Param ExcludedNamespaces)
```

## PARAMETERS

### -Options
The options as a hashtable, with the keys below.

```yaml
Type: Object
Required: false
Position: 1
Accept pipeline input: false
```

### -Effect
Audit, Deny or Disabled with a template; Mutate or Disabled with a mutation; or a
parameter, (Param Effect).

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -TemplateUrl
A constraint template at a public URL.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -TemplateFile
A constraint template file, YAML, relative to the .bylaw.ps1 file's folder. It is
embedded in the definition.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -MutationUrl
A Gatekeeper mutation at a public URL, for Mutate.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -MutationFile
A Gatekeeper mutation file, YAML, relative to the .bylaw.ps1 file's folder, for Mutate.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -ApiGroups
The Kubernetes API groups the constraint applies to: a list, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Kinds
The Kubernetes kinds the constraint applies to, such as Pod: a list, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Namespaces
The namespaces it applies to, or all of them without it: a list, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -ExcludedNamespaces
The namespaces it doesn't apply to: a list, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -LabelSelector
A label selector the objects must match: an object, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Values
The constraint's parameter values: name -> a literal, Param or Arm.

```yaml
Type: IDictionary
Required: false
Position: named
Accept pipeline input: false
```

### -Source
What Gatekeeper evaluates: All, Original or Generated, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Warn
Whether Deny warns instead of denying: $true or $false, or a parameter.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

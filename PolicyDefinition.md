# PolicyDefinition

## SYNOPSIS
A policy the initiative includes: a policy from this build by name, or any definition by ID.

## SYNTAX

```
PolicyDefinition [[-Name] <String>] [-Id <String>] [-ReferenceId <String>] [-Parameters <IDictionary>] [-Version <String>] [-Group <String[]>] [<CommonParameters>]
```

## USED IN
Initiative

## EXAMPLES

### Example 1
```powershell
PolicyDefinition 'general-require-tag' -Parameters @{ tagName = Param RequiredTag }
```

### Example 2
```powershell
PolicyDefinition -Id cd3aa116-8754-49c9-a813-ad46512ece54 -ReferenceId 'InheritCostCenter' -Version '1.*.*' -Parameters @{ tagName = 'CostCenter' }
```

### Example 3
```powershell
$inheritCostCenter = @{
    Id          = 'cd3aa116-8754-49c9-a813-ad46512ece54'
    ReferenceId = 'InheritCostCenter'
    Version     = '1.*.*'
    Parameters  = @{ tagName = 'CostCenter' }
}
PolicyDefinition @inheritCostCenter
```

## PARAMETERS

### -Name
The name of a policy in this build.

```yaml
Type: String
Required: false
Position: 1
Accept pipeline input: false
```

### -Id
A definition ID, for a built-in policy or one outside this build. A GUID on its own is a
built-in policy: /providers/Microsoft.Authorization/policyDefinitions/<guid>.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -ReferenceId
The member's policyDefinitionReferenceId. Defaults to the policy name; required with -Id.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -Parameters
Values for the member's parameters: a literal, Param, Arm or ResourceGroupTag.

```yaml
Type: IDictionary
Required: false
Position: named
Accept pipeline input: false
```

### -Version
The definition version to use, e.g. '1.*.*'.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -Group
The definition groups the member belongs to.

```yaml
Type: String[]
Required: false
Position: named
Accept pipeline input: false
```

# ResourceGroupTag

## SYNOPSIS
The resource group's value for a tag: [resourceGroup().tags['name']] (ADR-0020). Use it as a
value, or pipe it to Must to test it (ADR-0025).

## SYNTAX

```
ResourceGroupTag [-Name] <Object> [<CommonParameters>]
```

## USED IN
Anywhere in a Policy, as a value or piped to Must; and in PolicyDefinition -Parameters

## EXAMPLES

### Example 1
```powershell
Tag CostCenter | Must -Be (ResourceGroupTag CostCenter)
```

### Example 2
```powershell
When { ResourceGroupTag CostCenter | Must -Not -Be '' }
```

## PARAMETERS

### -Name
The tag name, or (Param Name) for a parameter that holds it.

```yaml
Type: Object
Required: true
Position: 1
Accept pipeline input: false
```

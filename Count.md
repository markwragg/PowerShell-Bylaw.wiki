# Count

## SYNOPSIS
The number of array elements, or of members of a list, that match -Where. Pipe it to Must.

## SYNTAX

```
Count [[-Path] <String>] [-Value <Object>] [-Name <String>] [-Where <ScriptBlock>] [<CommonParameters>]
```

## USED IN
When, Require, Each, AnyOf, AllOf, Count -Where

## EXAMPLES

### Example 1
```powershell
Count networkAcls.ipRules[*] | Must -BeGreaterThan 0
```

### Example 2
```powershell
Count securityRules[*] -Where { Field access | Must -Be 'Allow' } | Must -BeLessOrEqual 2
```

### Example 3
```powershell
Count -Value (Param NamePatterns) -Name pattern -Where {
    Field name | Must -BeLike (Current pattern)
} | Must -BeGreaterThan 0
```

## PARAMETERS

### -Path
An array path ending in [*], for a field count.

```yaml
Type: String
Required: false
Position: 1
Accept pipeline input: false
```

### -Value
The list to count the members of, for a value count: an array, Param or Arm.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Name
The name Current uses for a value count's member. Letters and digits.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -Where
Selects the elements or members to count. Without it, all are counted.

```yaml
Type: ScriptBlock
Required: false
Position: named
Accept pipeline input: false
```

# Remove

## SYNOPSIS
Removes the piped tag. Use inside Modify. Only tags can be removed.

## SYNTAX

```
Remove [-InputObject <Object>] [[-Value] <Object>] [-Condition <Object>] [<CommonParameters>]
```

## USED IN
Modify

## EXAMPLES

### Example 1
```powershell
Tag TempResource | Remove
```

## PARAMETERS

### -InputObject
The tag to remove, piped to Remove.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: true (ByValue)
```

### -Value
Not allowed: accepted only so that Remove 'x' gets a clear error.

```yaml
Type: Object
Required: false
Position: 1
Accept pipeline input: false
```

### -Condition
Only apply the operation when this Arm expression is true.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

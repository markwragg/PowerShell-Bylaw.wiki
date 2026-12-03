# Manual

## SYNOPSIS
The manual effect: resource owners attest compliance. Use it instead of Effect.

## SYNTAX

```
Manual [[-DefaultState] <String>] [-Effect <Object>] [<CommonParameters>]
```

## USED IN
Policy

## EXAMPLES

### Example 1
```powershell
Manual -DefaultState Unknown
```

## PARAMETERS

### -DefaultState
The compliance state before anyone attests: Unknown (Azure's default), Compliant or
NonCompliant.

```yaml
Type: String
Required: false
Position: 1
Accept pipeline input: false
```

### -Effect
The effect as a parameter, (Param Effect). Without it, the effect is Manual.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

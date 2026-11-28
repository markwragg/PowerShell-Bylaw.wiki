# AllOf

## SYNOPSIS
Inside AnyOf, one alternative made of several statements that must all hold (ADR-0026).

## SYNTAX

```
AllOf [-Body] <ScriptBlock> [<CommonParameters>]
```

## USED IN
AnyOf

## EXAMPLES

### Example 1
```powershell
AnyOf {
    Field publicNetworkAccess | Must -Be 'Disabled'
    AllOf {
        Field networkAcls.defaultAction | Must -Be 'Deny'
        Field networkAcls.bypass | Must -Be 'AzureServices'
    }
}
```

## PARAMETERS

### -Body
The statements that must all hold for this alternative.

```yaml
Type: ScriptBlock
Required: true
Position: 1
Accept pipeline input: false
```

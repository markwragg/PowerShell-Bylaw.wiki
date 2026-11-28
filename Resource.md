# Resource

## SYNOPSIS
Scopes the policy to a resource type and sets the alias resolution context.
Resource * means no type condition.

## SYNTAX

```
Resource [-Type] <String> [-Body] <ScriptBlock> [<CommonParameters>]
```

## DESCRIPTION
Resource emits a type condition, and short field names inside it are resolved against
that type's aliases. With Resource *, the policy applies to every resource type, and fields
are reserved fields such as location or tags, or full aliases.

## USED IN
Policy

## EXAMPLES

### Example 1
```powershell
Resource 'Microsoft.Storage/storageAccounts' {
    Require 'TLS 1.2 or later' {
        Field minimumTlsVersion | Must -Be 'TLS1_2'
    }
}
```

### Example 2
```powershell
Resource * {
    Require 'An allowed location' {
        Field location | Must -BeIn (Param AllowedLocations)
    }
}
```

## PARAMETERS

### -Type
The resource type, e.g. Microsoft.Storage/storageAccounts, or * for every type.

```yaml
Type: String
Required: true
Position: 1
Accept pipeline input: false
```

### -Body
When and Require blocks.

```yaml
Type: ScriptBlock
Required: true
Position: 2
Accept pipeline input: false
```

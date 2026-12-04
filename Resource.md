# Resource

## SYNOPSIS
Scopes the policy to one or more resource types and sets the alias resolution context.
Resource * means no type condition. Every policy has at least one; the { } block after it
is optional.

## SYNTAX

```
Resource [-Type] <String[]> [[-Body] <ScriptBlock>] [<CommonParameters>]
```

## DESCRIPTION
Resource emits a type condition, and short field names inside it are resolved against
that type's aliases. With several types, the condition is type in [ ... ], and a short name
must resolve to the same alias on every type. With Resource *, the policy applies to every
resource type, and fields are reserved fields such as location or tags, or full aliases.
Without a block, every resource of the type is selected, as with AuditIfNotExists and
DeployIfNotExists, whose conditions are in their own block.

A policy can have several Resource blocks, each with its own When and Require, for types
whose conditions differ. A resource is non-compliant when it violates any block that
matches it. Resource * is used on its own (ADR-0055).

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

### Example 3
```powershell
Resource 'Microsoft.KeyVault/vaults'
```

Every key vault, with no { } block and so no requirements: for an AuditIfNotExists or
DeployIfNotExists policy, whose conditions are in its own block.

### Example 4
```powershell
Resource 'Microsoft.Compute/virtualMachines', 'Microsoft.Compute/virtualMachineScaleSets' {
    Require 'Windows Server licence' {
        Field licenseType | Must -Be 'Windows_Server'
    }
}
```

Both types, with a short name that is the same alias on each.

### Example 5
```powershell
Resource 'Microsoft.Compute/virtualMachines' {
    Require 'Encryption at host' {
        Field securityProfile.encryptionAtHost | Must -Be $true
    }
}
Resource 'Microsoft.Compute/virtualMachineScaleSets' {
    Require 'Encryption at host' {
        Field virtualMachineProfile.securityProfile.encryptionAtHost | Must -Be $true
    }
}
```

Two blocks, each with the property where its own type keeps it.

## PARAMETERS

### -Type
The resource type, e.g. Microsoft.Storage/storageAccounts, several types, or * for every
type. Under Mode = 'Microsoft.Kubernetes.Data', one or both cluster types (ADR-0051).

```yaml
Type: String[]
Required: true
Position: 1
Accept pipeline input: false
```

### -Body
Optional: without it, every resource of the type is selected (ADR-0002).

```yaml
Type: ScriptBlock
Required: false
Position: 2
Accept pipeline input: false
```

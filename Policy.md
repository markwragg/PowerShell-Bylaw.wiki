# Policy

## SYNOPSIS
Declares one Azure Policy definition.

## SYNTAX

```
Policy [-Name] <String> [-Body] <ScriptBlock> [<CommonParameters>]
```

## DESCRIPTION
The only top-level Bylaw DSL command.
The scriptblock describes the compliant state of a
resource using the inner keywords (Properties, Parameter, Resource, When, Require, Each,
AnyOf, AllOf, Field, Element, Tag, ResourceGroupTag, Must, Effect, Modify, AddOrReplace,
Add, Remove, Append, DenyAction, Manual, AuditIfNotExists, DeployIfNotExists, Deployment,
Count, Current, Param, Arm), which exist only while the block runs.

Errors inside the block are recorded as diagnostics with file, line and keyword, and are
reported together by Build-Bylaw.

## EXAMPLES

### EXAMPLE 1
```
Policy 'storage-deny-public-network-access' {
    Properties @{ DisplayName = 'Storage accounts should disable public network access' }
    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'Public network access is disabled' {
            Field publicNetworkAccess | Must -Be 'Disabled'
        }
    }
    Effect Deny
}
```

## PARAMETERS

### -Name
The definition name.
It is the definition's identity and output file name, so renaming it
creates a new definition.
1 to 64 characters, without \< \> * % & : \ ?
. + / " | or control
characters, and not starting or ending with a space (ADR-0010).

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Body
The policy description.

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```


### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

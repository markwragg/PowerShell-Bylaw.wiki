# Update-BylawAliasCache

## SYNOPSIS
Writes your alias cache: a fresh Azure Policy alias snapshot, which Bylaw then validates
field names against in place of the snapshot bundled with the module.

## SYNTAX

```
Update-BylawAliasCache [[-OutputPath] <String>] [-ResourceType <String[]>] [-Namespace <String[]>] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Reads alias metadata with Get-AzPolicyAlias -ListAvailable (read-only) and writes a Bylaw
alias snapshot.
Resource types with no aliases, such as Microsoft.Resources/subscriptions and
resourceGroups, are included with none, so policies can target them; API endpoints with no
aliases, such as .../operations and .../checkNameAvailability, are left out.
Requires Az.Resources and a signed-in context (Connect-AzAccount).
Compiling policies never
needs Az; it uses the snapshot offline (ADR-0008).

By default the alias cache is $HOME/.bylaw/aliases.json, which Build-Bylaw, ConvertTo-Bylaw
and Get-BylawAlias use in preference to the bundled snapshot.
-OutputPath writes it
elsewhere, such as beside your policies, for -AliasCachePath or aliasCache in bylaw.json.

Beside it, it writes each alias's path in a resource's JSON, such as
properties.minimumTlsVersion, to a file named as the cache is with .paths.json in place of
.json: aliases.paths.json for aliases.json.
Builds don't read it; evaluating a policy
against an example resource does (ADR-0038).

## EXAMPLES

### EXAMPLE 1
```
Connect-AzAccount
Update-BylawAliasCache
```

### EXAMPLE 2
```
Update-BylawAliasCache -ResourceType 'Microsoft.Storage/storageAccounts' -OutputPath ./aliases.json
```

## PARAMETERS

### -OutputPath
Where to write the alias cache.
Defaults to $HOME/.bylaw/aliases.json.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Get-BylawUserAliasCachePath)
Accept pipeline input: False
Accept wildcard characters: False
```

### -ResourceType
Only include these resource types, e.g.
'Microsoft.Storage/storageAccounts'.
The cache
records what it covers, so Bylaw uses it for these types and the bundled snapshot for every
other (ADR-0008).

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Namespace
Only include these resource provider namespaces, e.g.
'Microsoft.Storage'.
The cache records
what it covers, so Bylaw uses it for these namespaces and the bundled snapshot for every
other (ADR-0008).

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Return a summary object (path, paths file, type count, alias count).

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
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

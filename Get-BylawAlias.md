# Get-BylawAlias

## SYNOPSIS
Lists the Azure Policy aliases in the alias snapshot, offline.

## SYNTAX

```
Get-BylawAlias [[-ResourceType] <String[]>] [[-Name] <String[]>] [-Modifiable] [-AliasCachePath <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Searches the alias snapshot that Build-Bylaw checks field names against, so you can find the
name to give Field without signing in to Azure.
Each result has the resource type, the name
to use with Field under Resource '\<type\>', whether Modify can change it, and the full alias.

The snapshot used is the first of: -AliasCachePath, the user cache ($HOME/.bylaw/aliases.json)
and the snapshot bundled with the module.
Refresh it with Update-BylawAliasCache for types or
aliases Azure has added since.

A resource type given without wildcards that isn't in the snapshot is an error, with the
closest type when one is close.
A type that is in the snapshot but has no aliases, such as
Microsoft.Resources/subscriptions, returns nothing.

## EXAMPLES

### EXAMPLE 1
```
Get-BylawAlias Microsoft.Storage/storageAccounts -Name *tls*
```

Finds the alias for a storage account's minimum TLS version: Field minimumTlsVersion.

### EXAMPLE 2
```
Get-BylawAlias Microsoft.Storage/storageAccounts -Modifiable
```

Lists the storage account fields that Modify can change.

### EXAMPLE 3
```
Get-BylawAlias 'Microsoft.KeyVault/*' -Name *publicNetworkAccess*
```

Searches every Key Vault type at once.

## PARAMETERS

### -ResourceType
The resource types to list, such as 'Microsoft.Storage/storageAccounts'.
Wildcards are
allowed, such as 'Microsoft.KeyVault/*', and case is ignored.
Defaults to every type.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: *
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: True
```

### -Name
Only aliases whose Field name or full alias matches one of these, such as '*tls*'.
Wildcards
are allowed, and case is ignored.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: *
Accept pipeline input: False
Accept wildcard characters: True
```

### -Modifiable
Only aliases that Modify can change (ADR-0024).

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

### -AliasCachePath
The alias snapshot to read, instead of the user cache or the bundled snapshot.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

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

### Bylaw.Alias
## NOTES

## RELATED LINKS

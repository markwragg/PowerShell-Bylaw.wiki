# Properties

## SYNOPSIS
Policy metadata: DisplayName, Description, Category, Version, Mode, Preview, Deprecated, Metadata.

## SYNTAX

```
Properties [-Values] <IDictionary> [<CommonParameters>]
```

## DESCRIPTION
DisplayName, Description, Category, Version and Mode are strings; Preview and Deprecated
are $true or $false; Metadata is a hashtable of any other metadata. EPAC output needs
Category and Version. Mode is All (the default) or Indexed. An initiative takes the same
keys except Mode. Unknown keys fail the build.

## USED IN
Policy, Initiative

## EXAMPLES

### Example 1
```powershell
Properties @{
    DisplayName = 'Storage accounts require TLS 1.2'
    Category    = 'Storage'
    Version     = '1.0.0'
    Mode        = 'Indexed'
}
```

## PARAMETERS

### -Values
The properties, as a hashtable.

```yaml
Type: IDictionary
Required: true
Position: 1
Accept pipeline input: false
```

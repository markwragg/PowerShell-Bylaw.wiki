# DefinitionGroup

## SYNOPSIS
A policy definition group in an initiative, such as a regulatory compliance control.

## SYNTAX

```
DefinitionGroup [-Name] <String> [-DisplayName <String>] [-Category <String>] [-Description <String>] [-AdditionalMetadataId <String>] [<CommonParameters>]
```

## USED IN
Initiative

## EXAMPLES

### Example 1
```powershell
DefinitionGroup 'AC-2' -DisplayName 'Account Management' -Category 'Access Control'
```

## PARAMETERS

### -Name
The group's name, which PolicyDefinition -Group refers to.

```yaml
Type: String
Required: true
Position: 1
Accept pipeline input: false
```

### -DisplayName
The group's name as shown in the portal. Not allowed in EPAC output.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -Category
The group's category, such as a regulatory domain. Not allowed in EPAC output.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -Description
A description of the group. Not allowed in EPAC output.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

### -AdditionalMetadataId
The ID of a policyMetadata object with more about the group, such as a control's details.

```yaml
Type: String
Required: false
Position: named
Accept pipeline input: false
```

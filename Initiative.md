# Initiative

## SYNOPSIS
Declares one Azure Policy initiative (policy set definition).

## SYNTAX

```
Initiative [-Name] <String> [-Body] <ScriptBlock> [<CommonParameters>]
```

## DESCRIPTION
A top-level Bylaw DSL command, like Policy (ADR-0033).
The scriptblock uses the inner
keywords Properties, Parameter, PolicyDefinition and DefinitionGroup, with Param, Arm and
ResourceGroupTag for values.
They exist only while the block runs.

Members are policies from the same build, by name, or other definitions by ID.
Members from
the build are checked against the compiled policies once every file has compiled
(ADR-0034).

## EXAMPLES

### EXAMPLE 1
```
Initiative 'tagging-baseline' {
    Properties @{ DisplayName = 'Tagging baseline'; Category = 'Tags'; Version = '1.0.0' }
    Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit
```

PolicyDefinition 'tags-require-mandatory-tags' -Parameters @{ effect = Param Effect }
}

## PARAMETERS

### -Name
The definition name.
It is the initiative's identity and output file name, so renaming it
creates a new initiative.
The same rule as for Policy names applies (ADR-0010), and names
are unique across the policies and initiatives in a build.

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
The initiative description.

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

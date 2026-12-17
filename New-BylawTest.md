# New-BylawTest

## SYNOPSIS
Writes behaviour tests for the policies in *.bylaw.ps1 files, or a policy definition's JSON
file: a Pester file beside each one.

## SYNTAX

```
New-BylawTest [[-Path] <String[]>] [-ModulePath <String>] [-Force] [-PassThru] [-Restricted]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Writes a first file of behaviour tests for each .bylaw.ps1 file's policies (ADR-0063),
beside it, named as it is with .Tests.ps1, such as storage-tls.Tests.ps1 for
storage-tls.bylaw.ps1.
It's a start: rename the tests for what they mean, change the values
to ones that matter to you, and add the cases that matter.

It also writes tests for a policy definition written as JSON, given by its file's path, such
as one from the portal or the Azure Landing Zones Library: storage-tls.json gets
storage-tls.Tests.ps1, whose tests read the JSON file.
A folder gives only its .bylaw.ps1
files, as the JSON beside them is usually what they build.

For each policy, it reads which fields the compiled rule reads, with values its conditions
suggest, and evaluates example resources with Test-BylawCompliance to find:

- a resource that complies;
- for each field, a change that makes it violate the policy, or puts it out of the
  policy's reach;
- for AuditIfNotExists and DeployIfNotExists, a related resource that satisfies the
  existence condition, and the changes to it that make the resource violate the policy.

For a Modify or Append policy, a violation the operations fix is tested with
Should -BeRemediatedBy (ADR-0069).
One they leave non-compliant is marked TODO.
One Azure
would deny, or whose operations Test-BylawCompliance can't apply, is tested with
Should -ViolatePolicy, with a comment that says why.

Every test it writes has been checked to give the result it expects, so the file passes as
it is.
Where it can't find a case, such as a violation that needs more items in an array, it
writes a test marked TODO, which fails until it is filled in.
For a policy
Test-BylawCompliance can't decide, such as one with a Manual effect, a comment says why.
A parameter with no default is given a value to change, in $Parameters.

A test file that exists is left as it is, and a warning says so: -Force replaces it.
A file
with only initiatives has no tests: an initiative's behaviour is its policies'.
Building a
file runs it, as Build-Bylaw does: to write tests for files you don't control, use
-Restricted.
The tests need Pester 5 or later to run.

## EXAMPLES

### EXAMPLE 1
```
New-BylawTest ./policies/storage-tls.bylaw.ps1
```

Writes ./policies/storage-tls.Tests.ps1, and Invoke-Pester ./policies runs it.

### EXAMPLE 2
```
New-BylawTest ./policies
```

Writes tests for every .bylaw.ps1 file in ./policies without them.

### EXAMPLE 3
```
New-BylawTest ./definitions/deny-public-ip.json
```

Writes ./definitions/deny-public-ip.Tests.ps1, for the policy definition in the JSON file.

### EXAMPLE 4
```
(New-BylawTest ./policies/storage-tls.bylaw.ps1 -PassThru).Text
```

Shows the tests without writing them.

## PARAMETERS

### -Path
Source files or folders, as for Build-Bylaw, or a policy definition's JSON file.
Defaults to
the current folder.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases: FullName

Required: False
Position: 1
Default value: .
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -ModulePath
The Bylaw module the tests import, such as a clone's src/Bylaw.psd1, by its path from the
test file.
Without it, they import Bylaw by name.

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

### -Force
Replaces a test file that exists.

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

### -PassThru
Writes no files, and returns each file's tests instead: SourceFile, Path, where it would be
written, and Text.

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

### -Restricted
Builds the files in restricted mode, which runs only Bylaw's keywords (ADR-0047), as
Build-Bylaw -Restricted does.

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

### Bylaw.TestFile
## NOTES

## RELATED LINKS

[Test-BylawCompliance]()

[https://bylaw.cloud/latest/guide/testing/](https://bylaw.cloud/latest/guide/testing/)


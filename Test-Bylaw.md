# Test-Bylaw

## SYNOPSIS
Checks *.bylaw.ps1 files without building them, and returns every diagnostic as an object.

## SYNTAX

```
Test-Bylaw [[-Path] <String[]>] [-Quiet] [-Partial] [-Restricted] [-WarningsAsErrors] [-IncludeSuppressed]
 [-Format <String>] [-DefinitionScope <String>] [-SettingsPath <String>] [-AliasCachePath <String>]
 [-RoleCachePath <String>] [-AllowUnknownAlias] [-ThrottleLimit <Int32>]
 [<CommonParameters>]
```

## DESCRIPTION
Makes every check Build-Bylaw makes, with the same code (ADR-0061): finds the files,
compiles each one in a fresh runspace, and checks the build as a whole.
It writes no files
and doesn't throw when it finds a problem.
It returns each diagnostic as an object instead:
errors, warnings and Information alike, ordered by file, line, column and code.

Use it to check files in an editor, or in a pipeline that wants the problems as data, such
as to annotate a pull request.
Use -Quiet to ask only whether a build would succeed.

Checking a file runs it, as building it does: .bylaw.ps1 files are PowerShell scripts and
run with your permissions.
To check files you don't control, use -Restricted (ADR-0047).

Each object has Severity (Error, Warning or Information), Code, Message, File, Line, Column,
Keyword, HelpUri, Suppressed and SuppressionReason.
Line and Column start at 1, and are 0
when not known; Column is where the keyword's call starts.
File is empty for a problem with
the command's input, such as -DefinitionScope.
Each prints as the line the console shows
for it.

## EXAMPLES

### EXAMPLE 1
```
Test-Bylaw -Path ./policies
```

Lists every problem in the policies, without building them.

### EXAMPLE 2
```
if (-not (Test-Bylaw -Path ./policies -Quiet -WarningsAsErrors)) { throw 'Fix the policies first.' }
```

Stops a script when a build would fail, counting warnings.

### EXAMPLE 3
```
Test-Bylaw -Path ./policies/storage.bylaw.ps1 -Partial -Restricted
```

Checks one file of a project, as an editor does when it is saved, without reporting the
members and partner policies it can't see.

### EXAMPLE 4
```
Test-Bylaw ./policies | ForEach-Object {
    $level = @{ Error = 'error'; Warning = 'warning'; Information = 'notice' }[$_.Severity]
    "::$level file=$($_.File),line=$($_.Line),col=$($_.Column)::$($_.Code) $($_.Message)"
}
```

Annotates a GitHub pull request with each problem, in a workflow step.

## PARAMETERS

### -Path
Source files or folders.
Defaults to the current folder.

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

### -Quiet
Returns $true when a build of the same files would succeed, and $false when it would fail,
instead of the diagnostics.
A build fails on an error, and, with -WarningsAsErrors or
"warningsAsErrors": true in bylaw.json, on a warning.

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

### -Partial
Says the files given are part of a larger build, such as the one file an editor has just
saved.
The checks whose finding rests on something being absent from the build are left
out, since the rest of the project isn't checked: BYL3120, a member by name that isn't in
the build, and BYL3145 and BYL3146, a policy with no partner checking the other way.
A full
check, such as in CI, makes them.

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
Checks only files made of Bylaw's keywords, literals, hashtables, arrays and variables
assigned those, as Build-Bylaw -Restricted builds them (ADR-0047).
A file that uses anything
else fails with BYL1068 at its line and doesn't run.
"restricted": true in bylaw.json does
the same, and nothing turns it off.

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

### -WarningsAsErrors
With -Quiet, a warning that isn't suppressed means the build would fail, as it does for
Build-Bylaw -WarningsAsErrors.
The diagnostics themselves keep their severity.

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

### -IncludeSuppressed
Also returns the diagnostics a bylaw-suppress comment or bylaw.json's suppress hid
(ADR-0054), with Suppressed set and the suppression's reason.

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

### -Format
The output format whose checks to make: PlainJson, Epac or Bicep.
Defaults to format in bylaw.json,
then to PlainJson.
EPAC output has checks of its own (BYL4xxx).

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

### -DefinitionScope
The scope the build's policies are deployed at, as for Build-Bylaw.
Defaults to
definitionScope in bylaw.json.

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

### -SettingsPath
Path to a bylaw.json settings file.
-Settings is an alias.
By default, the nearest bylaw.json
at or above -Path is used, up to the repository root.

```yaml
Type: String
Parameter Sets: (All)
Aliases: Settings

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -AliasCachePath
Alias snapshot to resolve and validate aliases against, instead of the default.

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

### -RoleCachePath
Role map to resolve Modify -Role names against, instead of the default.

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

### -AllowUnknownAlias
Reports unknown aliases as warnings instead of errors.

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

### -ThrottleLimit
How many files to compile at once, each in its own fresh runspace, in this process.
Without
it, half the number of processors at once, at most 4, and a build of 40 or more files
compiles in separate PowerShell processes, which use more of the processors (ADR-0066).
Use 1 to compile one file at a time.
Output is the same either way.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```


### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### Bylaw.Diagnostic
### bool
## NOTES

## RELATED LINKS

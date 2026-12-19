# BYL5xxx: Build and settings

Reported by Build-Bylaw itself: reading bylaw.json and its parameters, finding and running the .bylaw.ps1 files, and checks across the whole build.

| Code | Severity | Meaning |
|---|---|---|
| [BYL5001](#byl5001) | Error | bylaw.json isn't valid |
| [BYL5002](#byl5002) | Error | Unknown setting |
| [BYL5003](#byl5003) | Error | Settings file not found |
| [BYL5004](#byl5004) | Error | Unsupported languageVersion |
| [BYL5005](#byl5005) | Error | Setting needs a path |
| [BYL5006](#byl5006) | Error | Invalid definition scope |
| [BYL5007](#byl5007) | Error | Unknown output format |
| [BYL5008](#byl5008) | Error | Invalid suppress, warningsAsErrors, restricted, provenance or fileSuffix |
| [BYL5010](#byl5010) | Error | The file failed |
| [BYL5011](#byl5011) | Error | The file wrote an error |
| [BYL5012](#byl5012) | Error | The file could not be compiled |
| [BYL5013](#byl5013) | Error | Param( at the start of a block |
| [BYL5014](#byl5014) | Error | Arguments to a file run directly |
| [BYL5015](#byl5015) | Error | Unknown Bicep target scope |
| [BYL5016](#byl5016) | Error | No relative path for a Bicep module |
| [BYL5020](#byl5020) | Error | Name used twice in the build |
| [BYL5021](#byl5021) | Warning | File with no definitions |
| [BYL5030](#byl5030) | Warning | Output file not produced by this build |
| [BYL5040](#byl5040) | Error | Path not found |
| [BYL5041](#byl5041) | Error | Output folder can't be used |
| [BYL5050](#byl5050) | Warning | bylaw-suppress comment that can't apply |
| [BYL5051](#byl5051) | Information | bylaw-suppress comment that suppressed nothing |
| [BYL5052](#byl5052) | Warning | Error named in a suppression |
| [BYL5053](#byl5053) | Information | Retired code in suppress |

## BYL5001

**bylaw.json isn't valid** (error)

The settings file isn't valid JSON, or isn't a JSON object.

**To fix it:** Correct the JSON. The file is an object of settings.

For example:

```powershell
{
  "languageVersion": "1.0",
  "definitionScope": "/providers/Microsoft.Management/managementGroups/contoso"
}
```

## BYL5002

**Unknown setting** (error)

bylaw.json has a key Bylaw doesn't know, so a misspelled setting fails instead of being ignored. The message suggests the closest key.

**To fix it:** Use one of languageVersion, aliasCache, roleCache, initiativeOutputPath and definitionScope.

## BYL5003

**Settings file not found** (error)

The file given with -Settings doesn't exist.

**To fix it:** Correct the path, or leave -Settings out to use the nearest bylaw.json at or above the -Path folder, if there is one.

## BYL5004

**Unsupported languageVersion** (error)

languageVersion pins the language's behaviour, so upgrading Bylaw doesn't change existing output. Only the versions this Bylaw knows are accepted, written as a string.

**To fix it:** Use a supported version, such as "1.0", in quotes.

See [ADR-0012](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0012-language-versioning.md).

## BYL5005

**Setting needs a path** (error)

aliasCache, roleCache and initiativeOutputPath are paths, relative to bylaw.json, and must be non-empty strings.

**To fix it:** Give the setting a path, e.g. "aliasCache": "./aliases.json", or remove it.

## BYL5006

**Invalid definition scope** (error)

-DefinitionScope and definitionScope are the management group or subscription the build's policies are deployed at, as a resource ID, or a token your deployment replaces with one, written {name}.

**To fix it:** Use /providers/Microsoft.Management/managementGroups/<id> or /subscriptions/<id>, or a token such as {policyLocationResourceId}: a letter or underscore, then letters, digits and underscores, in braces.

See [ADR-0035](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0035-initiative-output.md).

## BYL5007

**Unknown output format** (error)

format in bylaw.json isn't one of the output formats. It sets the format for every build that uses the settings file, as -Format does for one build (ADR-0011).

**To fix it:** Set format to "PlainJson", the default, "Epac" or "Bicep", spelled as -Format spells it.

For example:

```powershell
{
  "format": "Epac"
}
```

See [ADR-0011](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0011-output-formats-and-layout.md).

## BYL5008

**Invalid suppress, warningsAsErrors, restricted, provenance or fileSuffix** (error)

suppress in bylaw.json is an object of Bylaw diagnostic codes, each with the reason the project accepts it, and warningsAsErrors, restricted, provenance and fileSuffix are true or false (ADR-0054, ADR-0047, ADR-0019). A code that isn't a Bylaw code, or one without a reason, is an error, so a suppression always says why.

**To fix it:** Give each code its reason, and warningsAsErrors, restricted, provenance and fileSuffix a boolean.

For example:

```powershell
{
  "suppress": {
    "BYL3029": "Parameters are kept for assignments that set them."
  },
  "warningsAsErrors": true
}
```

See [ADR-0054](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0054-suppressing-diagnostics.md).

## BYL5010

**The file failed** (error)

The .bylaw.ps1 file stopped with an error outside any Policy or Initiative block, for example in code at the top of the file. The message is PowerShell's own.

**To fix it:** Fix the line the message points to, as in any script.

## BYL5011

**The file wrote an error** (error)

The .bylaw.ps1 file wrote an error outside any Policy or Initiative block without stopping, for example with Write-Error or a command that failed. The build treats it as an error, so problems aren't lost.

**To fix it:** Fix the cause, or handle the error in the file.

## BYL5012

**The file could not be compiled** (error)

The file couldn't be run at all, for example because it has a syntax error or couldn't be read.

**To fix it:** Open the file in an editor with PowerShell support, which shows syntax errors, and fix them.

## BYL5013

**Param( at the start of a block** (error)

PowerShell reads Param( at the start of a scriptblock as a parameter declaration, not as the Param keyword, so the file can't be parsed.

**To fix it:** Write Param Name without brackets, or put the call in parentheses: (Param Name).

For example:

```powershell
Effect (Param Effect)
```

## BYL5014

**Arguments to a file run directly** (error)

Running a .bylaw.ps1 file builds it and returns its JSON (ADR-0062). A build passes a file no arguments, and nothing in Build-Bylaw or bylaw.json can give it any, so JSON built from the arguments couldn't be reproduced, and JSON built without them wouldn't be what was asked for. This includes a value entered when PowerShell prompted for a mandatory parameter of the file's param block.

**To fix it:** Run the file without arguments. For a value that changes per environment, declare a policy Parameter, which each assignment sets.

For example:

```powershell
Parameter AllowedLocations -Type Array -Default uksouth, ukwest
```

See [ADR-0062](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0062-running-a-file-builds-it.md).

## BYL5015

**Unknown Bicep target scope** (error)

targetScope in bylaw.json isn't a scope Bicep output can target. It sets targetScope in every .bicep file the build writes, as -TargetScope does for one build (ADR-0064). Bicep fixes a file's target scope when it compiles, so it can't be a parameter of the file.

**To fix it:** Set targetScope to "managementGroup", the default, or "subscription", spelled as -TargetScope spells it.

For example:

```powershell
{
  "format": "Bicep",
  "targetScope": "subscription"
}
```

See [ADR-0064](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0064-bicep-output.md).

## BYL5016

**No relative path for a Bicep module** (error)

A Bicep initiative deploys each of its policies from the build as a module, by the path from the initiative's file to the policy's (ADR-0064). Bicep takes only a relative path there, and there is none between two folders on different drives, such as -OutputPath on C: and -InitiativeOutputPath on D:. Nothing is written.

**To fix it:** Put -OutputPath and -InitiativeOutputPath, or initiativeOutputPath in bylaw.json, on the same drive.

For example:

```powershell
Build-Bylaw ./policies -OutputPath ./out/policies -InitiativeOutputPath ./out/initiatives -Format Bicep
```

See [ADR-0064](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0064-bicep-output.md).

## BYL5020

**Name used twice in the build** (error)

Policy and initiative names become definition names and file names, so they must be unique across the build, ignoring case, policies and initiatives together. The message gives the first one.

**To fix it:** Rename one of them.

See [ADR-0013](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0013-discovery-by-convention.md).

## BYL5021

**File with no definitions** (warning)

A .bylaw.ps1 file ran without declaring any Policy or Initiative. It may be a helper file, or the blocks may be missing.

**To fix it:** Add the definitions, or give a helper file another extension, such as .ps1, and dot-source it.

See [ADR-0013](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0013-discovery-by-convention.md).

## BYL5030

**Output file not produced by this build** (warning)

The output folder has a .json file that this build didn't write, usually from a policy that has since been renamed or removed. Bylaw never deletes output. With "fileSuffix": true in bylaw.json, only .policy.json and .initiative.json files are checked, so other JSON in the folder is left alone.

**To fix it:** Delete the file if its policy or initiative is gone.

See [ADR-0011](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0011-output-formats-and-layout.md).

## BYL5040

**Path not found** (error)

A path given to Build-Bylaw -Path doesn't exist.

**To fix it:** Correct the path. -Path takes files and folders, and folders are searched for *.bylaw.ps1 files.

See [ADR-0013](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0013-discovery-by-convention.md).

## BYL5041

**Output folder can't be used** (error)

An output folder given to Build-Bylaw or ConvertTo-Bylaw, with -OutputPath, -InitiativeOutputPath or the settings file's initiativeOutputPath, is an existing file, is on a drive that doesn't exist, or isn't a valid path. It is checked before anything is compiled or converted, so nothing is written. A folder that doesn't exist yet is fine: it is created. In restricted mode, an initiativeOutputPath in the settings file that isn't under the project root, the folder holding bylaw.json, is refused the same way, since a pull request can change the file (ADR-0047). -OutputPath and -InitiativeOutputPath aren't limited.

**To fix it:** Give a folder, or the path of one to create, on a drive that exists. A relative path is relative to the current location. In restricted mode, keep initiativeOutputPath under the folder holding bylaw.json, or give -InitiativeOutputPath.

See [ADR-0013](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0013-discovery-by-convention.md).

## BYL5050

**bylaw-suppress comment that can't apply** (warning)

A # bylaw-suppress comment has no reason, names something that isn't a Bylaw diagnostic code, or has no line of code after it to apply to, so it suppresses nothing (ADR-0054).

**To fix it:** Write the codes, a colon, then the reason, at the end of the line the diagnostic points to, or on its own line directly above it.

For example:

```powershell
# bylaw-suppress BYL3041: denies every public IP address, by design
Resource 'Microsoft.Network/publicIPAddresses'
```

See [ADR-0054](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0054-suppressing-diagnostics.md).

## BYL5051

**bylaw-suppress comment that suppressed nothing** (information)

A # bylaw-suppress comment named a code that didn't occur at the line it applies to, in a build where every file compiled. The diagnostic may have been fixed, the comment may be on the wrong line, or the code may be retired, which the message says. Information, so a stale comment is found without failing anything (ADR-0054).

**To fix it:** Remove the comment, or move it to the line the diagnostic points to, or the line above it.

See [ADR-0054](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0054-suppressing-diagnostics.md).

## BYL5052

**Error named in a suppression** (warning)

A # bylaw-suppress comment or bylaw.json's suppress names an error that occurred. An error is something Azure rejects or Bylaw can't compile, so it is always reported, and the build fails (ADR-0054).

**To fix it:** Fix the error, and remove its code from the suppression.

See [ADR-0054](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0054-suppressing-diagnostics.md).

## BYL5053

**Retired code in suppress** (information)

bylaw.json's suppress names a code that is retired: Bylaw no longer reports it, so the entry suppresses nothing. A retired code keeps its number, which is never given to another check, and its page says when and why it was retired. Information, so an upgrade that retires a code fails no build (ADR-0054).

**To fix it:** Remove the code from suppress.

See [ADR-0054](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0054-suppressing-diagnostics.md).

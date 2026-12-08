# Policy

## SYNOPSIS
Declares one Azure Policy definition.

## SYNTAX

```
Policy [-Name] <String> [-Body] <ScriptBlock> [<CommonParameters>]
```

## DESCRIPTION
A top-level block of a .bylaw.ps1 file, like Initiative. The scriptblock describes the
compliant state of a resource using the inner keywords (Properties, Parameter, Resource,
When, Require, Each, AnyOf, AllOf, Field, Element, Tag, ResourceGroupTag, Caller, Must,
Effect, Modify, AddOrReplace, Add, Remove, Append, DenyAction, Manual, AuditIfNotExists,
DeployIfNotExists, Deployment, Count, Current, Param, Arm), which exist only while the
block runs.

Errors inside the block are recorded as diagnostics with file, line and keyword, and are
reported together by Build-Bylaw.

Running a .bylaw.ps1 file directly, such as ./storage.bylaw.ps1 or F5 in an editor, builds
it (ADR-0062). The file's first Policy or Initiative builds the whole file as Build-Bylaw
would, with the nearest bylaw.json, and returns one JSON string per policy and initiative,
writing nothing. Errors throw the build's error. The checks that need the rest of the
project are left out, as with Test-Bylaw -Partial. A build passes a file no arguments, so a
run given any fails with BYL5014. A Policy at the prompt or in a Pester test collects as
before.

## USED IN
The top level of a .bylaw.ps1 file

## EXAMPLES

### Example 1
```powershell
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

### Example 2
```powershell
./policies/storage-deny-public-network-access.bylaw.ps1
```

Builds the file and returns the JSON of each policy and initiative in it, without writing
any files.

## PARAMETERS

### -Name
The definition name. It is the definition's identity and output file name, so renaming it
creates a new definition. 1 to 64 characters, without < > * % & : \ ? . + / " | or control
characters, and not starting or ending with a space (ADR-0010).

```yaml
Type: String
Required: true
Position: 1
Accept pipeline input: false
```

### -Body
The policy description.

```yaml
Type: ScriptBlock
Required: true
Position: 2
Accept pipeline input: false
```

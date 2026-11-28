# Bylaw

<img src="https://raw.githubusercontent.com/markwragg/PowerShell-Bylaw/main/bylaw-logo.png" align="right" width="100">

Bylaw is a PowerShell module for writing Azure Policy in a Pester-style language. You describe what a *compliant* resource looks like, and Bylaw compiles it into Azure Policy definition JSON: in the [Enterprise Policy as Code (EPAC)](https://github.com/Azure/enterprise-azure-policy-as-code) format, or as plain definitions for other tools.

> **Compiling a policy file runs it.** A `.bylaw.ps1` file is a PowerShell script, and `Build-Bylaw` runs it with your permissions. Don't build files you don't trust.

```powershell
Policy 'storage-require-tls12' {

    Properties @{
        DisplayName = 'Storage accounts should require TLS 1.2'
        Category    = 'Storage'
        Version     = '1.0.0'
        Mode        = 'Indexed'
    }

    Resource 'Microsoft.Storage/storageAccounts' {
        Require 'TLS 1.2 or later' {
            Field minimumTlsVersion | Must -Be 'TLS1_2'
        }
    }

    Effect Deny
}
```

Bylaw works out the `if` condition that finds the resources breaking each requirement, checks every field against Azure's aliases, and generates the effect parameter, so a mistake fails the build instead of producing a policy that silently never matches.

## Get started

Bylaw needs PowerShell 7.2 or later, on Windows, Linux or macOS. It's a preview, so install it with `-Prerelease`:

```powershell
Install-PSResource -Name Bylaw -Prerelease
```

Save policies as `*.bylaw.ps1` files, then compile a folder of them:

```powershell
Build-Bylaw ./policies -OutputPath ./Definitions/policyDefinitions
```

If anything is wrong, the build writes nothing and reports each problem with its file, line and keyword, and a code you can look up under [[Diagnostics]].

## This wiki

The reference pages are generated from Bylaw's source on every release, so they always match the module.

| | |
|---|---|
| **Commands** | [[Build-Bylaw]] compiles policy files. [[Update-BylawAliasCache]] and [[Update-BylawRoleCache]] refresh the alias snapshot and the role map from Azure. |
| **Keywords** | [[Policy]] and [[Initiative]] are top level keywords that declare definitions. There is page for each keyword used inside a `Policy` or `Initiative`, with its parameters, examples and where it can be used. Start with [[Resource]], [[Require]], [[Field]] and [[Must]]. The sidebar lists them all. |
| **Diagnostics** | Every error and warning the build can report, what it means and how to fix it: [[Diagnostics]]. |

## Guides

The [README](https://github.com/markwragg/PowerShell-Bylaw#readme) explains the language in order:

* [Quick start](https://github.com/markwragg/PowerShell-Bylaw#quick-start) and [Before and after](https://github.com/markwragg/PowerShell-Bylaw#before-and-after): a policy and the JSON it compiles to.
* [Writing policies](https://github.com/markwragg/PowerShell-Bylaw#writing-policies), [Operators](https://github.com/markwragg/PowerShell-Bylaw#operators) and [Missing fields](https://github.com/markwragg/PowerShell-Bylaw#missing-fields): how requirements become rules.
* [Counts](https://github.com/markwragg/PowerShell-Bylaw#counts): conditions on arrays.
* [Modify](https://github.com/markwragg/PowerShell-Bylaw#modify), [Append, DenyAction and Manual](https://github.com/markwragg/PowerShell-Bylaw#append-denyaction-and-manual) and [Related resources](https://github.com/markwragg/PowerShell-Bylaw#related-resources-auditifnotexists-and-deployifnotexists): the effects with details.
* [Initiatives](https://github.com/markwragg/PowerShell-Bylaw#initiatives): policy sets, checked against the policies they include.
* [Building](https://github.com/markwragg/PowerShell-Bylaw#building): `Build-Bylaw`'s options, output formats and `bylaw.json`.

The [examples](https://github.com/markwragg/PowerShell-Bylaw/tree/main/examples) folder has a policy for each feature, with the JSON it compiles to beside it.

## More

* [Change log](https://github.com/markwragg/PowerShell-Bylaw/blob/main/CHANGELOG.md): what each release changed.
* [Design decisions](https://github.com/markwragg/PowerShell-Bylaw/tree/main/docs/adr): why Bylaw works the way it does, as architecture decision records.
* [PowerShell Gallery](https://www.powershellgallery.com/packages/Bylaw) and [issues](https://github.com/markwragg/PowerShell-Bylaw/issues).

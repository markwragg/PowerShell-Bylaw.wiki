# BYL6xxx: Conversion

Reported by ConvertTo-Bylaw while it converts policy definition JSON into .bylaw.ps1 files. Every converted file is compiled and compared with its input before it is written, so a definition that can't be converted exactly is reported, not written.

| Code | Severity | Meaning |
|---|---|---|
| [BYL6001](#byl6001) | Error | Input isn't a policy definition |
| [BYL6002](#byl6002) | Error | Definition can't be converted |
| [BYL6003](#byl6003) | Error | Conversion failed |
| [BYL6004](#byl6004) | Error | Converted file isn't equivalent |
| [BYL6005](#byl6005) | Warning | Converted with raw conditions |
| [BYL6006](#byl6006) | Warning | Output file already exists |
| [BYL6007](#byl6007) | Warning | Type or alias not in the alias snapshot |
| [BYL6008](#byl6008) | Warning | Definition named after its file |
| [BYL6009](#byl6009) | Warning | The converted file compiles with a warning |
| [BYL6010](#byl6010) | Warning | Initiative member named by ConvertTo-Bylaw |
| [BYL6011](#byl6011) | Error | Two definitions would write the same file |
| [BYL6012](#byl6012) | Warning | Policy with no mode converted as Indexed |
| [BYL6013](#byl6013) | Error | Definition breaks a Bylaw check |
| [BYL6014](#byl6014) | Error | Parameter key Azure doesn't have |
| [BYL6015](#byl6015) | Warning | Rule on its own returned, not written |
| [BYL6016](#byl6016) | Warning | Display name taken from -Name |
| [BYL6017](#byl6017) | Warning | Members scoped by a token |
| [BYL6018](#byl6018) | Warning | Split into a policy for each type |
| [BYL6019](#byl6019) | Information | EPAC input completed as the EPAC build writes it |

## BYL6001

**Input isn't a policy definition** (error)

The input isn't valid JSON, or isn't a JSON object. ConvertTo-Bylaw reads EPAC definitions, plain { name, properties } JSON, or a properties object, from .json and .jsonc files or the pipeline. A parameters map, or a list of an initiative's members or groups, such as Community-Policy's azurepolicy.parameters.json, azurepolicyset.definitions.json and azurepolicyset.groups.json, is only part of a definition, and an ARM deployment template, such as one ConvertTo-Bylaw writes to templates, isn't a definition: each is skipped when found in a folder or piped from Get-ChildItem, and reported when given on its own. A bare policy rule ({ if, then }), such as azurepolicy.rules.json, is skipped when found too, but given on its own it converts to its Resource block and effect (BYL6015).

**To fix it:** Check the file is a single policy definition. Comments and trailing commas are allowed, as in EPAC's .jsonc files. For a file that is part of a definition, convert the full definition it comes from, such as the azurepolicy.json or azurepolicyset.json beside it. For a deployment template, convert the policy that deploys it.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6002

**Definition can't be converted** (error)

The definition uses something this version of ConvertTo-Bylaw doesn't convert, or that Bylaw's keywords can't write: a resource provider mode, an effect parameter it doesn't declare, effect details of an unknown shape, a DenyAction other than delete, or whose cascade behavior is a parameter or expression, a related resource type that is an expression it can't split into a policy for each type (BYL6018, ADR-0068), a Modify operation other than addOrReplace, add or remove, a Modify or DeployIfNotExists without roles, a deployment with a template link, a mode other than incremental, or properties other than its mode, template and parameters, or in an initiative a member or group with properties Bylaw doesn't write, a group with a display name, category or description in EPAC (which its schema doesn't allow), or policyDefinitionName in plain JSON. Also a top-level version in EPAC, whose schemas don't have it (ADR-0016) and a deployment parameter passed as something other than a value or a Key Vault reference. Also a definition with no name given on the pipeline, which has no file to be named after, and one with a name of its own given with -Name, which only names a definition without one. The message says which.

**To fix it:** Write the policy in Bylaw by hand for now, using the JSON as a guide. Later versions convert more. For a definition with no name, give it one with -Name; for one with a name, leave -Name out.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6003

**Conversion failed** (error)

ConvertTo-Bylaw failed while converting the definition, or the file it wrote for it doesn't compile. That's a bug in ConvertTo-Bylaw, not in your definition, so nothing was written.

**To fix it:** Report it with the definition, if you can share it. The message has the error, or the first compile errors.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6004

**Converted file isn't equivalent** (error)

The converted file compiles, but its output couldn't be proven to mean the same as the input, so it wasn't written. The comparison never reports equivalence wrongly, but it can fail to prove it, for example when two conditions are related in a way it treats as independent (ADR-0041). The message gives the first differences.

**To fix it:** Check the differences in the message. If they are real, report them as a ConvertTo-Bylaw bug; if not, write the policy by hand.

See [ADR-0041](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0041-semantic-comparison.md).

## BYL6005

**Converted with raw conditions** (warning)

Some conditions can't be written with Bylaw's keywords, so they are written as raw JSON with Condition (ADR-0040). The file is still proven equivalent to its input.

**To fix it:** Check the Condition statements. Replace them with Bylaw's own statements where they can express them, which gives you its missing-field handling and checks.

See [ADR-0040](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0040-raw-conditions.md).

## BYL6006

**Output file already exists** (warning)

A .bylaw.ps1 file with the definition's name is already in the output folder, so it was left as it is, in case it has been edited.

**To fix it:** Use -Force to replace it, or convert into another folder.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6007

**Type or alias not in the alias snapshot** (warning)

The definition uses a resource type or alias that isn't in the alias snapshot: its own type, a related type, or a field, including one in a Condition. Those fields are written as full aliases, with -AllowUnknownAlias where Field takes it, and the file builds only with Build-Bylaw -AllowUnknownAlias. The bundled snapshot has every type as of the module's release; Update-BylawAliasCache gets types Azure has added since.

**To fix it:** Refresh the snapshot with Update-BylawAliasCache, then convert again to get short field names.

See [ADR-0008](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0008-bundled-alias-snapshot.md).

## BYL6008

**Definition named after its file** (warning)

The definition has no name, as when a file holds only the properties object, so it is named after its file: the part of the file name before the first dot. The name is the definition's identity in Azure and its output file name, so renaming it later creates a new definition.

**To fix it:** Check the name in the converted file's Policy line, and change it there if it isn't the one you deploy the definition with. To choose the name when converting, give it with -Name.

See [ADR-0010](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0010-definition-name-stability.md).

## BYL6009

**The converted file compiles with a warning** (warning)

The converted file compiles, and is proven equivalent to its input, but Build-Bylaw will warn about it: the definition does something Bylaw advises against, such as a location check under Mode All (BYL3040), or a DeployIfNotExists on its own resource type without the resource's name (BYL3090). The message gives the warning's own code and the line in the converted file.

**To fix it:** Look up the code the message names, and decide whether to change the definition. The conversion itself is correct.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6010

**Initiative member named by ConvertTo-Bylaw** (warning)

An initiative member has no policyDefinitionReferenceId. Azure generates one when it's left out, but Bylaw always writes one, so the member is named after its policy: the policy's name, or the last part of its definition ID (the GUID, for a built-in policy), with -2, -3 and so on when that is taken. The reference ID is how an assignment's non-compliance messages, an exemption, and remediation refer to a member, so a different one in a deployed initiative breaks those references.

**To fix it:** If the initiative isn't deployed yet, keep the names or change -ReferenceId to something readable. If it is, set -ReferenceId to the ID Azure gave each member, from the deployed initiative's policyDefinitions (Get-AzPolicySetDefinition, or az policy set-definition show).

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6011

**Two definitions would write the same file** (error)

Two inputs convert to definitions with the same name in the same output folder, so both would be written to one .bylaw.ps1 file. The first is written, and the others aren't. This happens when a folder holds two copies of one definition, such as files built from it, or files written by an earlier run.

**To fix it:** Convert only one copy: remove the others from the input, or give -Path the folders to convert. If the definitions are different, give them different names.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6012

**Policy with no mode converted as Indexed** (warning)

The policy definition has no mode. Azure documents that a null mode is the same as Indexed, so the converted file sets Mode = 'Indexed', and the compiled definition is equivalent to the input. Bylaw writes Indexed because its own default, when Mode is left out, is All. Azure PowerShell's New-AzPolicyDefinition is the exception: it sets the mode to All when the definition has none, so a definition deployed that way is All in Azure. Many built-in policies, such as the Microsoft Managed Control policies, have no mode.

**To fix it:** Nothing, if the definition was deployed with the Azure CLI, an ARM or Bicep template, EPAC or the REST API. If it was deployed with New-AzPolicyDefinition, check its mode in Azure, and set Mode = 'All' if that is what it has.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6013

**Definition breaks a Bylaw check** (error)

The converted file doesn't compile because of a value ConvertTo-Bylaw copied from the definition as it is, so the definition itself breaks the check, and nothing was written. The message gives the check's own code, the place in the JSON it is about, such as properties.parameters.softDeleteValue.type, and the check's message, with parameters named as the JSON spells them. The diagnostic's line is that place's line in the file. A compile error from anything else is a ConvertTo-Bylaw bug, and is reported as BYL6003.

The checks, and the part of the JSON each one reads:

| Check | What in the JSON breaks it |
|---|---|
| [BYL1015](Diagnostics-BYL1xxx#byl1015) | A parameter's type that Azure doesn't have, such as int, which is ARM template syntax: properties.parameters.<name>.type. The type meant is Integer. |
| [BYL1060](Diagnostics-BYL1xxx#byl1060) | A condition in the policy rule without exactly one of allOf, anyOf, not, field, value or count, such as Community Policy's {"source": "action", "like": ...}, which ConvertTo-Bylaw copies into Condition as it is. |
| [BYL3002](Diagnostics-BYL3xxx#byl3002) | properties.displayName over 128 characters. |
| [BYL3003](Diagnostics-BYL3xxx#byl3003) | properties.description over 512 characters. |
| [BYL3007](Diagnostics-BYL3xxx#byl3007) | properties.metadata over Azure's limit. |
| [BYL3023](Diagnostics-BYL3xxx#byl3023) | A comparison with one value, such as equals, in the policy rule whose value is a parameter of type Array. |
| [BYL3024](Diagnostics-BYL3xxx#byl3024) | An in or notIn in the policy rule whose list is a parameter that isn't of type Array. |
| [BYL3027](Diagnostics-BYL3xxx#byl3027) | A parameter's defaultValue that isn't of its type: properties.parameters.<name>.defaultValue. |
| [BYL3060](Diagnostics-BYL3xxx#byl3060) | A role definition ID that doesn't end in a role's GUID, such as one with a character missing: properties.policyRule.then.details.roleDefinitionIds[n]. |
| [BYL3062](Diagnostics-BYL3xxx#byl3062), [BYL3072](Diagnostics-BYL3xxx#byl3072) | An effect parameter's allowedValues with an effect the policy can't have. |
| [BYL3064](Diagnostics-BYL3xxx#byl3064) | A Modify operation's field that Azure doesn't mark as modifiable: properties.policyRule.then.details.operations[n].field. |
| [BYL3093](Diagnostics-BYL3xxx#byl3093) | A parameter a deployment passes that its template doesn't declare: properties.policyRule.then.details.deployment.properties.parameters.<name>. |
| [BYL3094](Diagnostics-BYL3xxx#byl3094) | A deployment template parameter with no defaultValue that the deployment doesn't pass: properties.policyRule.then.details.deployment.properties.template.parameters.<name>. |
| [BYL3111](Diagnostics-BYL3xxx#byl3111) | An initiative member's policyDefinitionId that isn't a policy definition ID, or is an initiative's: properties.policyDefinitions[n].policyDefinitionId. A token a deployment pipeline replaces, written {name} such as {policyLocationResourceId}, is read as the definition scope instead (BYL6017). A token in another form breaks the check: replace it before converting. |

Each check's own page describes it as Bylaw writes it, such as a Parameter declaration; the table gives the JSON it comes from.

**To fix it:** Find the place the message names in the JSON, fix it as the check's page says, and convert the definition again. Or write the policy in Bylaw by hand, using the JSON as a guide.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6014

**Parameter key Azure doesn't have** (error)

A parameter in the definition has a key a policy parameter doesn't have, such as minValue or maxValue, which come from ARM template parameters. A policy or initiative parameter takes type, metadata, defaultValue, allowedValues and schema, and Azure rejects a definition with any other key: "Could not find member 'minValue' on object of type 'PolicyParameterDefinition'", in every API version (measured 2026-12-02). So there is nothing faithful to convert, and nothing was written.

**To fix it:** Remove the keys from the definition: Azure rejects them rather than ignoring them. To limit a number, use allowedValues, or check the value in the rule. Then convert it again.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6015

**Rule on its own returned, not written** (warning)

The input is a policy rule on its own, { "if": ..., "then": ... }, or one wrapped only in policyRule and piped without -Name, as in Microsoft Learn's examples, which converts to the part of a file a rule is: its Resource block and effect. That isn't a file Build-Bylaw can build, since a Resource outside a Policy is an error, so with -OutputPath it is returned rather than written, with Partial set on the result.

**To fix it:** Use the returned Script to see how the rule reads in Bylaw. To write a file, put it in a Policy block with Properties, or convert the whole definition the rule comes from.

For example:

```powershell
Policy 'deny-non-network-resources' {
    Properties @{ DisplayName = 'Only network resources in network resource groups' }

    Resource * {
        When { Arm '[resourceGroup().name]' | Must -BeLike '*netrg' }
        Require 'type is like Microsoft.Network/*' {
            Field type | Must -BeLike 'Microsoft.Network/*'
        }
    }

    Effect Deny
}
```

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6016

**Display name taken from -Name** (warning)

The definition has no display name, as Microsoft Learn's examples often don't, and Bylaw requires one (ADR-0016). It was named with -Name, so that name is its display name too. The proof compares the input with the display name filled in, so the rule is still proved the same.

**To fix it:** Change DisplayName in the converted file's Properties to describe what the policy requires. A display name can be changed without creating a new definition in Azure.

See [ADR-0039](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0039-decompiler.md).

## BYL6017

**Members scoped by a token** (warning)

The initiative names some members by an ID whose scope is a token your deployment replaces, such as AzPolicyFactory's {policyLocationResourceId}/providers/Microsoft.Authorization/policyDefinitions/<name>. Those are policies deployed with the initiative, so they are written as members from the build, PolicyDefinition '<name>'. Build-Bylaw gives a member from the build a full ID only with a definition scope, so the converted file needs the token as one. Then the output has the IDs the input has, token and all. The proof builds it that way, so the IDs are proved the same.

**To fix it:** Set "definitionScope": "{policyLocationResourceId}" in bylaw.json, or pass -DefinitionScope '{policyLocationResourceId}' to Build-Bylaw, with the token the message names. Build the member policies in the same build: each is checked to exist.

For example:

```powershell
{
  "languageVersion": "1.0",
  "definitionScope": "{policyLocationResourceId}"
}
```

See [ADR-0035](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0035-initiative-output.md).

## BYL6018

**Split into a policy for each type** (warning)

The policy's AuditIfNotExists or DeployIfNotExists related resource type is an expression that picks one for each type the policy covers, as Community Policy's DSC policies pick a virtual machine or an Arc machine extension. Bylaw takes the related type written out (ADR-0030), so the definition was split, in one file, into a policy for each type, named <name>-<type>, with that type's related type, and an initiative with the definition's name that assigns them with the same parameters. Each was proved against a definition derived from the input. The deployment template is kept whole in each. The definitions have new names, so a policy already deployed under the old name keeps its assignments, exemptions and remediation tasks until you remove them. In plain JSON the initiative names its members by ID, which Build-Bylaw gives them only with a definition scope (ADR-0035).

**To fix it:** Assign the initiative where the policy was assigned, with the same parameters, and remove the policy's assignments. In plain JSON, build the file with the scope the policies are deployed at as its definition scope: "definitionScope" in bylaw.json, or -DefinitionScope. Rename the policies if you like: the initiative refers to them by name.

For example:

```powershell
{
  "languageVersion": "1.0",
  "definitionScope": "/providers/Microsoft.Management/managementGroups/contoso"
}
```

See [ADR-0068](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0068-splitting-related-type-expressions.md).

## BYL6019

**EPAC input completed as the EPAC build writes it** (information)

The EPAC definition leaves out something Bylaw's EPAC build always writes (ADR-0023): a parameter's display name, which EPAC's schema requires, the effect parameter's display name, Effect, and description, or an effect parameter for a literal effect, whose default is that effect. The converted file builds with them, so the proof compared the input with them added, only where the input has none, and the message lists what was added. The rule is the same; the EPAC file Build-Bylaw writes has these values where the input didn't.

**To fix it:** Nothing is needed. To keep your own text, set DisplayName or Description on the parameter in the converted file. For a literal effect, the generated parameter's default is the effect, so the policy behaves as written unless an assignment overrides it.

See [ADR-0023](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0023-epac-schema-conformance.md).

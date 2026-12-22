# BYL3xxx: Validation

Reported after a file has run and its fields have been resolved: checks of names, properties, parameters, operators, effects and Azure's limits, and, once every file has compiled, of each initiative's members against the policies they include.

| Code | Severity | Meaning |
|---|---|---|
| [BYL3001](#byl3001) | Error | Invalid policy or initiative name |
| [BYL3002](#byl3002) | Error | Missing or long DisplayName |
| [BYL3003](#byl3003) | Error | Description too long |
| [BYL3004](#byl3004) | Error | Unsupported Mode |
| [BYL3005](#byl3005) | Error | Invalid Version |
| [BYL3006](#byl3006) | Error | Metadata key set elsewhere |
| [BYL3007](#byl3007) | Error | Invalid or oversized metadata |
| [BYL3010](#byl3010) | Error | -Be with a list |
| [BYL3011](#byl3011) | Error | -BeLike with more than one * |
| [BYL3012](#byl3012) | Warning | * in -ContainText |
| [BYL3013](#byl3013) | Warning | Match pattern that looks like a regular expression |
| [BYL3014](#byl3014) | Error | Text operator needs a string |
| [BYL3016](#byl3016) | Error | Comparison needs a number, string or date |
| [BYL3017](#byl3017) | Error | -BeIn with a single value |
| [BYL3020](#byl3020) | Error | Parameter used but not declared |
| [BYL3021](#byl3021) | Error | Default not in the allowed values |
| [BYL3022](#byl3022) | Error | Two parameters with the same JSON name |
| [BYL3023](#byl3023) | Error | Array parameter where a single value is needed |
| [BYL3024](#byl3024) | Error | -BeIn with a parameter that isn't an Array |
| [BYL3025](#byl3025) | Error | Text operator with a parameter that isn't a String |
| [BYL3026](#byl3026) | Error | Comparison with a parameter Azure can't order |
| [BYL3027](#byl3027) | Error | Default of the wrong type |
| [BYL3028](#byl3028) | Error | Allowed values of the wrong type |
| [BYL3029](#byl3029) | Warning | Parameter never used |
| [BYL3030](#byl3030) | Error | Unsupported effect |
| [BYL3031](#byl3031) | Error | Effect parameter isn't a String |
| [BYL3032](#byl3032) | Error | Effect parameter needs allowed values |
| [BYL3033](#byl3033) | Error | Effect parameter allows an unsupported effect |
| [BYL3034](#byl3034) | Error | Tag name parameter isn't a String |
| [BYL3035](#byl3035) | Warning | Empty allowed values |
| [BYL3036](#byl3036) | Warning | Schema on a parameter that isn't an Object |
| [BYL3037](#byl3037) | Information | Parameter name starts with an acronym |
| [BYL3040](#byl3040) | Warning | Tags or location checked with Mode All |
| [BYL3041](#byl3041) | Warning | Policy has no Require block |
| [BYL3042](#byl3042) | Error | Policy with no conditions |
| [BYL3043](#byl3043) | Error | Mode Indexed on resource groups or subscriptions |
| [BYL3044](#byl3044) | Warning | Mode Indexed with a When on resource groups or subscriptions |
| [BYL3050](#byl3050) | Error | Too many field counts on one array |
| [BYL3051](#byl3051) | Error | Rule too large |
| [BYL3052](#byl3052) | Error | Too many value counts |
| [BYL3053](#byl3053) | Error | Value count iterates too many times |
| [BYL3054](#byl3054) | Error | IP filtering with an effect Azure doesn't allow |
| [BYL3060](#byl3060) | Error | Role not found |
| [BYL3061](#byl3061) | Error | Role given twice |
| [BYL3062](#byl3062) | Error | Modify effect parameter allows an effect Modify can't use |
| [BYL3063](#byl3063) | Error | Remove on something other than a tag |
| [BYL3064](#byl3064) | Error | Field Modify can't change |
| [BYL3065](#byl3065) | Error | identity.type on an unsupported type |
| [BYL3066](#byl3066) | Error | Modify on nested array elements |
| [BYL3067](#byl3067) | Error | Field changed twice |
| [BYL3068](#byl3068) | Error | Unsupported function in -Condition |
| [BYL3069](#byl3069) | Warning | Tag modified with Mode All |
| [BYL3070](#byl3070) | Warning | Modified field not checked |
| [BYL3071](#byl3071) | Warning | Alias modified without -ConflictEffect Audit |
| [BYL3072](#byl3072) | Error | Effect parameter allows an effect the policy can't use |
| [BYL3073](#byl3073) | Error | -CascadeBehavior needs Mode Indexed |
| [BYL3074](#byl3074) | Warning | DenyAction on a type it never applies to |
| [BYL3075](#byl3075) | Warning | Modify on array elements is in preview |
| [BYL3076](#byl3076) | Warning | Effect parameter allows Audit or Deny on a policy with details |
| [BYL3080](#byl3080) | Error | Append on nested array elements |
| [BYL3081](#byl3081) | Error | Field added twice |
| [BYL3082](#byl3082) | Warning | Tag added with Append |
| [BYL3083](#byl3083) | Warning | Appended field not checked |
| [BYL3090](#byl3090) | Warning | IfNotExists on the resource itself needs its name |
| [BYL3091](#byl3091) | Information | AuditIfNotExists on the resource itself |
| [BYL3092](#byl3092) | Warning | Option ignored for a child resource |
| [BYL3093](#byl3093) | Error | Value passed to a template parameter that doesn't exist |
| [BYL3094](#byl3094) | Error | Required template parameter not passed |
| [BYL3095](#byl3095) | Error | -EvaluationDelay parameter with values Azure doesn't accept |
| [BYL3096](#byl3096) | Information | AuditIfNotExists with roles |
| [BYL3100](#byl3100) | Error | Count compared with something other than a whole number |
| [BYL3101](#byl3101) | Error | Count -Value with a parameter that isn't an Array |
| [BYL3110](#byl3110) | Error | Reference ID used twice |
| [BYL3111](#byl3111) | Error | Invalid PolicyDefinition -Id |
| [BYL3112](#byl3112) | Error | Definition group declared twice |
| [BYL3113](#byl3113) | Error | Member in an undeclared group |
| [BYL3114](#byl3114) | Information | Definition group with no members |
| [BYL3115](#byl3115) | Error | Initiative too large |
| [BYL3120](#byl3120) | Error | Member policy not in the build |
| [BYL3121](#byl3121) | Error | Value passed to a parameter the policy doesn't have |
| [BYL3122](#byl3122) | Error | Required policy parameter not passed |
| [BYL3123](#byl3123) | Error | Passed value doesn't fit the parameter |
| [BYL3124](#byl3124) | Error | Initiative parameter of the wrong type |
| [BYL3125](#byl3125) | Error | Initiative parameter allows values the policy doesn't |
| [BYL3126](#byl3126) | Error | -Version doesn't match the policy |
| [BYL3127](#byl3127) | Warning | Member name differs from the policy's in case |
| [BYL3128](#byl3128) | Warning | Initiative parameter allows any value |
| [BYL3129](#byl3129) | Warning | -Version on a member from the build |
| [BYL3130](#byl3130) | Error | Invalid Param -Length |
| [BYL3131](#byl3131) | Warning | Built-in member not in the snapshot |
| [BYL3132](#byl3132) | Warning | Deprecated built-in member |
| [BYL3133](#byl3133) | Information | Preview built-in member |
| [BYL3134](#byl3134) | Warning | Member doesn't fit the built-in policy |
| [BYL3140](#byl3140) | Warning | substring() without a length check |
| [BYL3141](#byl3141) | Warning | Compared value is only tryGet() |
| [BYL3142](#byl3142) | Warning | Identity claim read directly |
| [BYL3143](#byl3143) | Warning | VM OS type tested on creation |
| [BYL3144](#byl3144) | Warning | siteConfig setting required without -IfPresent |
| [BYL3145](#byl3145) | Warning | NSG security rules checked one way only |
| [BYL3146](#byl3146) | Warning | App Service setting checked one way only |
| [BYL3150](#byl3150) | Information | Description repeats the display name |
| [BYL3151](#byl3151) | Information | type compared with a broad operator |
| [BYL3152](#byl3152) | Information | Logical function in a value condition |
| [BYL3153](#byl3153) | Information | length() of an array alias |
| [BYL3160](#byl3160) | Error | Kubernetes without its mode, or its mode without Kubernetes |
| [BYL3162](#byl3162) | Error | Invalid Resource for a Kubernetes policy |
| [BYL3163](#byl3163) | Error | AddToNetworkGroup without its mode, or the mode without it |
| [BYL3164](#byl3164) | Error | Field Microsoft.Network.Data doesn't allow |
| [BYL3165](#byl3165) | Error | Require under Microsoft.Network.Data |
| [BYL3166](#byl3166) | Warning | A type a network group can't hold |
| [BYL3167](#byl3167) | Warning | Resource block repeated |
| [BYL3168](#byl3168) | Error | Caller with an effect Azure rejects |
| [BYL3169](#byl3169) | Error | Effect parameter allows an effect Azure rejects with Caller |
| [BYL3170](#byl3170) | Information | Tests the caller, so compliance is NotApplicable |
| [BYL3171](#byl3171) | Error | Caller in an existence condition |
| [BYL3172](#byl3172) | Warning | Caller Type that never matches |
| [BYL3173](#byl3173) | Error | Not an IP range |
| [BYL3174](#byl3174) | Error | -BeInRange parameter that isn't a String |
| [BYL3175](#byl3175) | Warning | Ordering a Boolean, Array or Object field |
| [BYL3176](#byl3176) | Warning | Whole Array or Object compared as one value |
| [BYL3177](#byl3177) | Error | Constant -Condition |

## BYL3001

**Invalid policy or initiative name** (error)

The name becomes the definition's name in Azure and its file name, so it must be 1 to 64 characters, with none of < > * % & : \ ? . + / " |, no control characters, no leading or trailing space, and not a name Windows reserves for files, such as CON.

**To fix it:** Rename the Policy or Initiative. Renaming a deployed definition creates a new one, so choose a name you can keep.

See [ADR-0010](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0010-definition-name-stability.md).

## BYL3002

**Missing or long DisplayName** (error)

Every definition needs a DisplayName, the name shown in the portal, and Azure allows at most 128 characters. Some built-ins have longer ones, but Azure rejects a custom policy or initiative whose display name is over 128 (measured 2026-12-02), so ConvertTo-Bylaw reports such a built-in as BYL6013.

**To fix it:** Add DisplayName to Properties, or shorten it. Put the detail in Description.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3003

**Description too long** (error)

Azure allows at most 512 characters in a definition's description. It rejects a custom policy or initiative whose description is longer (measured 2026-12-02), though some built-ins are.

**To fix it:** Shorten the Description. Longer guidance can go in Metadata or in your own documentation.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3004

**Unsupported Mode** (error)

Bylaw supports the All and Indexed modes, Microsoft.Kubernetes.Data with the Kubernetes keyword, and Microsoft.Network.Data with AddToNetworkGroup (ADR-0056). Azure allows the other resource provider modes in the built-ins, such as Microsoft.KeyVault.Data, only in built-in definitions: it rejects a custom definition in them (InvalidPolicyDefinitionMode, measured 2026-12-02), so Bylaw, which builds custom definitions, can't use them (ADR-0051).

**To fix it:** Use Mode = 'All' or 'Indexed', 'Microsoft.Kubernetes.Data' with Kubernetes, or 'Microsoft.Network.Data' with AddToNetworkGroup.

See [ADR-0051](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0051-resource-provider-modes.md).

## BYL3005

**Invalid Version** (error)

A definition's version is major.minor.patch, optionally with -preview or -deprecated, so tools and initiative members can compare versions.

**To fix it:** Use a version such as '1.0.0' or '2.1.0-preview'.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3006

**Metadata key set elsewhere** (error)

Metadata can't set a key that Bylaw writes from Properties, such as version or category, deployedBy, which EPAC sets when it deploys, or generatedBy, which Bylaw writes with "provenance": true in bylaw.json (ADR-0019). A value Properties can't take, such as preview = 'true', a string where Properties takes $true or $false, is kept in Metadata as written.

**To fix it:** Set it with its own Properties key, e.g. Properties @{ Version = '1.0.0' }, leave deployedBy to EPAC, and turn on generatedBy with "provenance": true in bylaw.json.

See [ADR-0011](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0011-output-formats-and-layout.md).

## BYL3007

**Invalid or oversized metadata** (error)

Each metadata value must have a JSON form, so no scriptblocks or other PowerShell objects. Azure limits the whole metadata, as emitted with version, category, preview and deprecated, to 65536 bytes, which it counts as two per character of its JSON: 32768 characters. Learn gives 1024 characters per value, but Azure doesn't apply that, and built-ins such as the Guest Configuration baselines go over it (measured 2026-12-02).

**To fix it:** Use strings, numbers, booleans, arrays and hashtables, and keep the metadata under 32768 characters as JSON.

## BYL3010

**-Be with a list** (error)

-Be compares with one value. A list would be emitted as an equals with an array, which is never true for a single value.

**To fix it:** Use -BeIn for a list of values.

For example:

```powershell
Field minimumTlsVersion | Must -BeIn 'TLS1_2', 'TLS1_3'
```

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3011

**-BeLike with more than one *** (error)

Azure's like operator allows at most one * wildcard in a pattern.

**To fix it:** Use one *, or test the parts with several conditions, or use -Match for a fixed-length pattern.

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3012

*** in -ContainText** (warning)

Azure's contains operator has no wildcards: it looks for a * literally. That's right when the text you're looking for has a * in it, as in a built-in that checks for a literal *, but a * meant as a wildcard matches nothing.

**To fix it:** Use -BeLike for a wildcard match. Leave the * when it's meant literally.

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3013

**Match pattern that looks like a regular expression** (warning)

Azure's match patterns aren't regular expressions: # is a digit, ? a letter, . any character, and everything else is literal. A pattern with ^, $, \d, [, ( or + is probably meant as a regex and won't match what you expect.

**To fix it:** Rewrite the pattern with #, ? and ., or use -BeLike for a wildcard match.

For example:

```powershell
Field name | Must -Match 'st????##'
```

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3014

**Text operator needs a string** (error)

-BeLike, -Match, -MatchCase, -ContainText and -ContainKey compare text, so their value must be a string.

**To fix it:** Quote the value, or use a String parameter.

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3016

**Comparison needs a number, string or date** (error)

-BeGreaterThan, -BeGreaterOrEqual, -BeLessThan and -BeLessOrEqual compare numbers, strings or dates. Azure can't order other values, such as booleans or arrays.

**To fix it:** Compare with a number, a string or a date string.

See [ADR-0015](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0015-must-operator-vocabulary.md).

## BYL3017

**-BeIn with a single value** (error)

ResourceGroupTag is one value, so it can't be the list -BeIn needs.

**To fix it:** Use -Be to compare with the tag's value.

For example:

```powershell
Tag CostCenter | Must -Be (ResourceGroupTag CostCenter)
```

See [ADR-0020](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0020-arm-expression-helpers.md).

## BYL3020

**Parameter used but not declared** (error)

A Param refers to a parameter that the Policy or Initiative doesn't declare, so the emitted [parameters('name')] would fail when the policy is deployed. The message says where it is used: in a rule, an effect, a tag name, a count, a deployment or an initiative member.

**To fix it:** Declare the parameter with Parameter, or correct the name in Param. Names are matched as written in Parameter.

For example:

```powershell
Parameter AllowedLocations -Type Array -Metadata @{ strongType = 'location' }
Field location | Must -BeIn (Param AllowedLocations)
```

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3021

**Default not in the allowed values** (error)

A parameter's default must be one of its allowed values, or Azure rejects the definition.

**To fix it:** Change the default, or add it to -AllowedValues.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3022

**Two parameters with the same JSON name** (error)

Parameter names are emitted with a lower-case first letter, so Effect and effect, for example, would both become effect.

**To fix it:** Rename one of them, or give one an explicit -JsonName.

See [ADR-0018](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0018-parameter-name-casing.md).

## BYL3023

**Array parameter where a single value is needed** (error)

The operator compares with one value, but the parameter is an Array.

**To fix it:** Use -BeIn to test against the list, or declare the parameter as a single value.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3024

**-BeIn with a parameter that isn't an Array** (error)

-BeIn needs a list, but the parameter holds a single value.

**To fix it:** Declare the parameter with -Type Array, or use -Be.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3025

**Text operator with a parameter that isn't a String** (error)

-BeLike, -Match, -MatchCase, -ContainText and -ContainKey need text, but the parameter is of another type.

**To fix it:** Declare the parameter as a String.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3026

**Comparison with a parameter Azure can't order** (error)

The comparison operators need a number, string or date, but the parameter is of another type, such as Boolean or Array.

**To fix it:** Declare the parameter as an Integer, Float, String or DateTime.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3027

**Default of the wrong type** (error)

A parameter's default must be of its type, or Azure rejects the definition: for example a list for an Array, or $true or $false for a Boolean.

**To fix it:** Correct the default, or the -Type.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3028

**Allowed values of the wrong type** (error)

Every allowed value must be of the parameter's type. The message lists the ones that aren't.

**To fix it:** Correct the allowed values, or the -Type.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3029

**Parameter never used** (warning)

A parameter is declared but no rule, effect or value uses it, or in an initiative, no member is passed it. An assignment could set it to no effect, which is usually a mistake.

**To fix it:** Use the parameter, or remove it.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3030

**Unsupported effect** (error)

Effect takes Audit, Deny or Disabled; the other effects have keywords of their own. The message lists the supported effects, and says which keyword to use for an effect with details.

**To fix it:** Use one of the effects the message lists, or the effect's own keyword, such as Modify or DeployIfNotExists.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3031

**Effect parameter isn't a String** (error)

An effect parameter holds the name of an effect, so it must be a String.

**To fix it:** Declare it with -Type String, or leave -Type out and give it -AllowedValues.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3032

**Effect parameter needs allowed values** (error)

Without allowed values, an assignment could set any effect, including one the policy can't use. Azure's built-in policies always list them.

**To fix it:** Add -AllowedValues with the effects the policy supports.

For example:

```powershell
Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Audit
Effect (Param Effect)
```

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3033

**Effect parameter allows an unsupported effect** (error)

One of the effect parameter's allowed values isn't an effect Bylaw supports for this kind of policy.

**To fix it:** Remove that value from -AllowedValues.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3034

**Tag name parameter isn't a String** (error)

A parameter used as a tag name, as in Tag (Param TagName), must hold one name, so it must be a String.

**To fix it:** Declare the parameter with -Type String.

See [ADR-0020](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0020-arm-expression-helpers.md).

## BYL3035

**Empty allowed values** (warning)

A parameter has -AllowedValues with no values. Azure treats an empty list as no restriction, so any value is allowed, which is probably not what was meant. Bylaw doesn't write it to the definition.

**To fix it:** List the values the parameter may take, or remove -AllowedValues.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3036

**Schema on a parameter that isn't an Object** (warning)

A parameter's Schema is a JSON Schema that Azure checks the assigned value against. Azure documents it only for Object parameters, so on another type it may not be checked.

**To fix it:** Declare the parameter with -Type Object, or remove the Schema.

See [ADR-0021](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0021-parameter-usage-validation.md).

## BYL3037

**Parameter name starts with an acronym** (information)

A parameter's JSON name is its name with only the first letter lower-cased, so a name that starts with two capitals, such as VMSku, is emitted as vMSku.

**To fix it:** To emit the name exactly as written, set JsonName to it as well. JsonName is emitted as given, so it can also be any other name you want in the JSON, such as vmSku.

For example:

```powershell
Parameter VMSku @{ Type = 'String'; JsonName = 'VMSku' }
```

See [ADR-0018](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0018-parameter-name-casing.md).

## BYL3040

**Tags or location checked with Mode All** (warning)

With Mode All, the policy also evaluates resource types that don't support tags or location, which are then reported as non-compliant. Azure recommends Indexed for policies on tags and location. A Resource block on resource groups or subscriptions alone isn't warned about, since Indexed never evaluates them (BYL3043).

**To fix it:** Add Mode = 'Indexed' to Properties, unless the policy is meant for resource groups or subscriptions.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3041

**Policy has no Require block** (warning)

Without a Require, every resource that matches the resource type and When is non-compliant. When is emitted as written, not inverted as Require is, so a condition there describes the resources to flag: with Deny, When { Field sku.name | Must -BeLike 'Standard_D*' } denies the D series, and doesn't require it. The policy is valid, and sometimes intended, for example to deny a resource type, but usually a Require is missing. With several Resource blocks, each block is checked (ADR-0055).

**To fix it:** Add a Require describing a compliant resource. A When that describes what to deny can usually be written as a Require with -Not, as in the example, which also makes a resource without the field non-compliant. If the policy is as you intend, such as one that denies a resource type outright, suppress the warning with the reason: # bylaw-suppress BYL3041: denies every public IP address, by design.

For example:

```powershell
Resource 'Microsoft.Compute/virtualMachines' {
    Require 'SKU is not in the G series' {
        Field sku.name | Must -Not -BeLike 'Standard_G*'
    }
}
```

See [ADR-0002](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0002-desired-state-semantics.md).

## BYL3042

**Policy with no conditions** (error)

Resource * with no When and no Require would match every resource in scope, which is almost never intended and, with Deny, would block every deployment.

**To fix it:** Add a When or Require, or give the policy a resource type.

## BYL3043

**Mode Indexed on resource groups or subscriptions** (error)

Mode Indexed evaluates only resource types that support tags and location, and leaves out resource groups and subscriptions. A policy whose Resource is Microsoft.Resources/subscriptions/resourceGroups or Microsoft.Resources/subscriptions with Mode Indexed compiles and deploys, but never applies to anything. In a policy with several Resource blocks, the message is about the block that names only those types, which never applies.

**To fix it:** Use Mode = 'All', which evaluates resource groups and subscriptions.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3044

**Mode Indexed with a When on resource groups or subscriptions** (warning)

Mode Indexed leaves out resource groups and subscriptions. The policy names one of them among other types, in Resource or, with Resource *, in a When on type, so the policy never applies to that type, though it still applies to the others.

**To fix it:** Use Mode = 'All', or move the resource group or subscription part into a policy with Mode All.

See [ADR-0016](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0016-properties-mapping-and-defaults.md).

## BYL3050

**Too many field counts on one array** (error)

Azure allows at most 5 field count expressions on the same array in a rule. Each Each and Count on that array is one.

**To fix it:** Combine the Each blocks for the array into one, with several statements inside.

See [ADR-0032](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0032-count-expressions.md).

## BYL3051

**Rule too large** (error)

Azure allows at most 4096 condition expressions in a rule's if. This usually comes from a loop that generates many requirements.

**To fix it:** Split the policy into several, for example one per group of settings, and put them in an initiative.

## BYL3052

**Too many value counts** (error)

Azure allows at most 10 value counts (Count -Value) in a rule.

**To fix it:** Combine counts over the same list, or split the policy.

See [ADR-0032](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0032-count-expressions.md).

## BYL3053

**Value count iterates too many times** (error)

Azure allows a value count at most 100 iterations, with nested counts multiplied. A literal list that long, or nested lists that multiply to it, exceeds that.

**To fix it:** Count a shorter list, or pass the list as a parameter, which Azure evaluates at assignment time.

See [ADR-0032](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0032-count-expressions.md).

## BYL3054

**IP filtering with an effect Azure doesn't allow** (error)

The rule uses requestContext().clientIpAddress (IP filtering, in preview). Azure rejects such a definition (InvalidClientIpAddressExpression) unless its effect is Deny, DenyAction or AuditAction, or, for an effect parameter, unless every allowed value is one of those or Disabled. A literal Disabled is rejected too. Azure matches the expression as text, ignoring case, wherever it is in the rule (measured 2026-12-02).

**To fix it:** Use Effect Deny, or DenyAction. For an effect parameter, allow only Deny and Disabled, or DenyAction, AuditAction and Disabled.

For example:

```powershell
Parameter Effect -AllowedValues Deny, Disabled -Default Deny
```

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3060

**Role not found** (error)

A -Role name isn't a built-in role in the role map, so Bylaw can't turn it into a role definition ID. The message suggests the closest name.

**To fix it:** Correct the role name, give a custom role by its GUID or full role definition ID, or refresh the role map with Update-BylawRoleCache.

See [ADR-0022](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0022-modify-role-resolution.md).

## BYL3061

**Role given twice** (error)

Two -Role values resolve to the same role, for example its name and its GUID.

**To fix it:** Give each role once.

See [ADR-0022](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0022-modify-role-resolution.md).

## BYL3062

**Modify effect parameter allows an effect Modify can't use** (error)

The effect parameter of a Modify policy can allow Modify, Audit and Disabled. Another effect with details, such as Append, would find details it can't read. Deny is reported as BYL3076, a warning.

**To fix it:** Remove the other values from -AllowedValues.

For example:

```powershell
Parameter Effect -AllowedValues Modify, Audit, Disabled -Default Modify
```

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3063

**Remove on something other than a tag** (error)

Azure's Modify can only remove tags.

**To fix it:** Use AddOrReplace to change the field instead.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3064

**Field Modify can't change** (error)

Modify can change tags, identity.type and aliases that Azure marks as modifiable. The field is none of those, according to the alias snapshot.

**To fix it:** Change a modifiable alias instead, use Append to add the value on create, or use DeployIfNotExists.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3065

**identity.type on an unsupported type** (error)

Azure's Modify can only change identity.type on virtual machines and virtual machine scale sets, and skips the operation on other types, so the policy would do nothing.

**To fix it:** Scope the policy to Microsoft.Compute/virtualMachines or virtualMachineScaleSets, or remove the operation.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3066

**Modify on nested array elements** (error)

Learn documents Modify on one array level, x[*] or x[*].property, not on arrays inside array elements.

**To fix it:** Modify the outer array's elements, or the whole array alias with the complete value.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3067

**Field changed twice** (error)

Two Modify operations change the same field, and Azure would apply them in an order you can't rely on.

**To fix it:** Use one operation per field.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3068

**Unsupported function in -Condition** (error)

A Modify operation's condition can't use the field(), resourceGroup() or subscription() functions, which Azure doesn't support there.

**To fix it:** Use other policy functions, such as parameters() or requestContext(), or move the condition into When.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3069

**Tag modified with Mode All** (warning)

Azure recommends Mode = 'Indexed' for Modify policies on tags, so resource types that don't support tags aren't evaluated. The exception is a policy on resource groups or subscriptions, which Indexed never evaluates (BYL3043), so it isn't warned about.

**To fix it:** Add Mode = 'Indexed' to Properties, unless the policy targets resource groups or subscriptions.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3070

**Modified field not checked** (warning)

Modify changes the field, but no Require checks it. Azure only remediates non-compliant resources, so the change would never be triggered by that field, and a remediated resource could still be non-compliant.

**To fix it:** Add a Require that checks the field has the value Modify sets.

For example:

```powershell
Modify -Role 'Tag Contributor' {
    Tag Environment | AddOrReplace 'Production'
}
Resource * {
    Require 'Environment is Production' {
        Tag Environment | Must -Be 'Production'
    }
}
```

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3071

**Alias modified without -ConflictEffect Audit** (warning)

An alias can be modifiable in some API versions and not others. Azure recommends -ConflictEffect Audit when Modify changes aliases, so requests using other API versions are audited rather than denied.

**To fix it:** Add -ConflictEffect Audit to Modify.

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3072

**Effect parameter allows an effect the policy can't use** (error)

The effect parameter of an Append, DenyAction, Manual, AuditIfNotExists or DeployIfNotExists policy allows an effect that kind of policy can't use, such as DeployIfNotExists on an AuditIfNotExists policy, whose details have no deployment, or a name that isn't an Azure effect. The message lists the ones it can. Audit and Deny are reported as BYL3076, a warning, except on a Kubernetes or AddToNetworkGroup policy, whose modes don't support them (ADR-0051, ADR-0056).

**To fix it:** Remove the other values from -AllowedValues.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3073

**-CascadeBehavior needs Mode Indexed** (error)

Azure only supports DenyAction's cascade behavior in policies with Mode = 'Indexed'.

**To fix it:** Add Mode = 'Indexed' to Properties, or remove -CascadeBehavior.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3074

**DenyAction on a type it never applies to** (warning)

Azure's denyAction never applies to some resource types: policy assignments, deny assignments, blueprint assignments, deployment stacks, subscriptions and locks. A DenyAction policy on one of them has no effect.

**To fix it:** Scope the policy to the resources you want to protect.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3075

**Modify on array elements is in preview** (warning)

Learn documents Modify's add and addOrReplace on array elements, x[*] and x[*].property, as in preview. Add on x[*] adds a member; AddOrReplace on x[*] removes every existing member first, then adds this one; on x[*].property, either sets the property in every member.

**To fix it:** Check the behaviour on a test resource. To keep the existing members, use Add rather than AddOrReplace on x[*].

See [ADR-0024](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0024-modify-effect.md).

## BYL3076

**Effect parameter allows Audit or Deny on a policy with details** (warning)

The effect parameter of a Modify, Append, AuditIfNotExists, DeployIfNotExists, DenyAction or Manual policy allows Audit or Deny. Azure accepts it: those effects read nothing from details, so an assignment that chooses one audits or denies every resource that matches the policy rule's if, without the details' existence condition, operations or actions. Some built-ins do this on purpose, such as Audit on an AuditIfNotExists policy. Bylaw compiles it as written.

**To fix it:** Remove Audit or Deny from -AllowedValues, unless an assignment should audit or deny everything the policy applies to.

For example:

```powershell
Parameter Effect -AllowedValues AuditIfNotExists, Disabled -Default AuditIfNotExists
```

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

## BYL3080

**Append on nested array elements** (error)

Learn documents Append on one array level: x[*] adds an element to the array, and x[*].property adds the property to every element. It doesn't document arrays inside array elements, such as x[*].y[*].

**To fix it:** Add to the outer array's elements, with each element as a hashtable, or add the whole array.

For example:

```powershell
Append {
    Field 'networkAcls.ipRules[*]' | Add @{ value = '203.0.113.0/24'; action = 'Allow' }
}
```

See [ADR-0029](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0029-append-effect.md).

## BYL3081

**Field added twice** (error)

Two Add operations add to the same field.

**To fix it:** Use one Add per field. To add several array elements, add an array.

See [ADR-0029](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0029-append-effect.md).

## BYL3082

**Tag added with Append** (warning)

Azure recommends Modify for tags: it can also remediate existing resources, and Append can't.

**To fix it:** Use Modify -Role 'Tag Contributor' { Tag ... | Add ... } instead.

See [ADR-0029](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0029-append-effect.md).

## BYL3083

**Appended field not checked** (warning)

Append adds the field, but no Require checks it, so existing resources are reported as non-compliant whatever their value.

**To fix it:** Add a Require that checks the field has the value Append adds.

See [ADR-0029](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0029-append-effect.md).

## BYL3090

**IfNotExists on the resource itself needs its name** (warning)

When -Type is the Resource type, Learn requires -Name to be the evaluated resource's own name. Azure accepts other names, or none, but then the existence check may find a different resource of the same type.

**To fix it:** Use -Name (Arm "[field('name')]"), or (Arm "[field('fullName')]") for a child resource.

See [ADR-0030](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0030-if-not-exists-effects.md).

## BYL3091

**AuditIfNotExists on the resource itself** (information)

AuditIfNotExists checks the resource being evaluated, not a related one. Learn suggests the Audit effect for this, which is simpler and evaluated straight away.

**To fix it:** Use Effect Audit, with the existence condition as a Require block.

See [ADR-0030](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0030-if-not-exists-effects.md).

## BYL3092

**Option ignored for a child resource** (warning)

The related type is a child of the Resource type, and Azure only looks for child resources under the evaluated resource, so -ResourceGroupName or -ExistenceScope has no effect.

**To fix it:** Remove the option.

See [ADR-0030](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0030-if-not-exists-effects.md).

## BYL3093

**Value passed to a template parameter that doesn't exist** (error)

Deployment -Parameters passes a name the template doesn't declare, so the deployment would fail when a remediation task runs. The message lists the template's parameters.

**To fix it:** Correct the name, or add the parameter to the template.

See [ADR-0031](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0031-deployment-templates.md).

## BYL3094

**Required template parameter not passed** (error)

The template has a parameter with no defaultValue, and Deployment doesn't pass it, so the deployment would fail.

**To fix it:** Pass it in -Parameters, or give it a defaultValue in the template.

See [ADR-0031](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0031-deployment-templates.md).

## BYL3095

**-EvaluationDelay parameter with values Azure doesn't accept** (error)

A parameter passed to -EvaluationDelay is emitted as [parameters('...')], so its value must be an evaluation delay: a String whose default and allowed values are AfterProvisioning, AfterProvisioningSuccess, AfterProvisioningFailure, or an ISO 8601 duration from 0 to 360 minutes.

**To fix it:** Declare the parameter as a String, and fix its -Default and -AllowedValues.

For example:

```powershell
Parameter EvaluationDelay -Default PT10M
DeployIfNotExists 'Microsoft.Network/privateEndpoints/privateDnsZoneGroups' -Role 'Network Contributor' -EvaluationDelay (Param EvaluationDelay) { ... }
```

See [ADR-0030](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0030-if-not-exists-effects.md).

## BYL3096

**AuditIfNotExists with roles** (information)

AuditIfNotExists only audits, so Azure doesn't use the roles it is given: roles are for the managed identity that DeployIfNotExists and Modify use to change resources. Azure accepts them, and some built-in policies, such as AADDisableLocalAuth_Linux_AINE, have them, so ConvertTo-Bylaw keeps them.

**To fix it:** Remove -Role, unless the definition must match one that has roleDefinitionIds.

See [ADR-0030](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0030-if-not-exists-effects.md).

## BYL3100

**Count compared with something other than a whole number** (error)

A count is a whole number, so it is compared with whole numbers: a literal, an Integer parameter, an Array parameter for -BeIn, or Arm.

**To fix it:** Compare with a number, or declare the parameter as an Integer.

For example:

```powershell
Count securityRules[*] | Must -BeLessOrEqual (Param MaxRules)
```

See [ADR-0032](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0032-count-expressions.md).

## BYL3101

**Count -Value with a parameter that isn't an Array** (error)

A value count goes through the members of a list, so its parameter must be an Array.

**To fix it:** Declare the parameter with -Type Array.

See [ADR-0032](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0032-count-expressions.md).

## BYL3110

**Reference ID used twice** (error)

Each member of an initiative needs its own reference ID, ignoring case. A policy can be a member more than once, with different reference IDs.

**To fix it:** Give each member its own -ReferenceId.

For example:

```powershell
PolicyDefinition 'tags-inherit-from-resource-group' -ReferenceId 'inherit-cost-center' -Parameters @{ tagName = 'CostCenter' }
PolicyDefinition 'tags-inherit-from-resource-group' -ReferenceId 'inherit-owner' -Parameters @{ tagName = 'Owner' }
```

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3111

**Invalid PolicyDefinition -Id** (error)

-Id must be a policy definition ID: /providers/Microsoft.Authorization/policyDefinitions/<name>, optionally after a management group or subscription, or a built-in policy's GUID on its own. An initiative can't include another initiative.

**To fix it:** Correct the ID. To use an initiative's policies, include them one by one.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3112

**Definition group declared twice** (error)

Each DefinitionGroup name can be declared once in an initiative.

**To fix it:** Remove the second declaration, or rename it.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3113

**Member in an undeclared group** (error)

A PolicyDefinition -Group names a group that no DefinitionGroup declares, which Azure rejects.

**To fix it:** Declare the group with DefinitionGroup, or correct the name.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3114

**Definition group with no members** (information)

One or more DefinitionGroups aren't used by any PolicyDefinition -Group. Azure allows this, and regulatory compliance initiatives rely on it: they declare a group for each control of a standard, including controls no policy checks, so those still show in the compliance view. It can also be a mistake, such as a misspelt -Group on the member that belongs to it. One warning lists them all, at the first.

**To fix it:** If the groups are controls no policy checks, leave them. Otherwise add each group to the members that belong to it, or remove it.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3115

**Initiative too large** (error)

Azure allows an initiative at most 1000 members and 400 parameters.

**To fix it:** Split the initiative into several.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

## BYL3120

**Member policy not in the build** (error)

A PolicyDefinition by name must be a policy in this build, so its parameters can be checked and EPAC can resolve it. The message suggests the closest name. Test-Bylaw -Partial, which checks part of a project, leaves it out, since the rest of the project isn't checked (ADR-0061).

**To fix it:** Correct the name, add the policy to the build, or include a policy defined elsewhere with PolicyDefinition -Id.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3121

**Value passed to a parameter the policy doesn't have** (error)

A member's -Parameters passes a name that isn't one of the policy's parameters, as the policy is emitted. The message lists them.

**To fix it:** Use the parameter's JSON name, which starts with a lower-case letter, e.g. effect, or remove the value.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3122

**Required policy parameter not passed** (error)

The policy has a parameter with no default, and the member doesn't pass it, so an assignment of the initiative would fail.

**To fix it:** Pass it in -Parameters, as a value or an initiative parameter, or give it a default in the policy.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3123

**Passed value doesn't fit the parameter** (error)

A literal passed to a member is of the wrong type for the policy's parameter, or isn't one of its allowed values.

**To fix it:** Pass a value of the parameter's type, from its allowed values.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3124

**Initiative parameter of the wrong type** (error)

An initiative parameter passed to a member is of a different type from the policy's parameter.

**To fix it:** Declare the initiative parameter with the same type as the policy's.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3125

**Initiative parameter allows values the policy doesn't** (error)

An initiative parameter passed to a member has a default, or allowed values, that the policy's parameter doesn't allow, so an assignment could pass a value the policy rejects.

**To fix it:** Limit the initiative parameter's -AllowedValues and default to values the policy allows.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3126

**-Version doesn't match the policy** (error)

A member's -Version asks for a version the policy in this build isn't, or the policy has no Version, so the assignment would use a version this build doesn't produce.

**To fix it:** Make -Version match the policy's Version, e.g. '1.*.*' for 1.2.0, or remove it.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3127

**Member name differs from the policy's in case** (warning)

Azure ignores case in names, but tools such as EPAC may match them exactly, and the member is emitted as written.

**To fix it:** Write the name exactly as the Policy declares it.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3128

**Initiative parameter allows any value** (warning)

An initiative parameter with no allowed values is passed to a policy parameter that has some, so an assignment could pass a value the policy rejects.

**To fix it:** Give the initiative parameter -AllowedValues within the policy's.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3129

**-Version on a member from the build** (warning)

Azure matches definitionVersion against a definition's top-level version property, which Bylaw emits only from PolicyVersion, in plain JSON: Version goes to metadata.version. Azure gives a definition without one version 1.0.0, so a pin such as 1.2.* may not select the version you expect.

**To fix it:** Remove -Version from members in this build, unless the pin is 1.*.*, or give the policy a PolicyVersion and build with -Format PlainJson.

See [ADR-0034](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0034-initiative-member-checks.md).

## BYL3130

**Invalid Param -Length** (error)

Param -Length is Azure's length() of a parameter, which takes an Array, String or Object, and it is a whole number, so it is tested with -Be or a comparison.

**To fix it:** Use -Length on an Array, String or Object parameter, and compare it with -Be, -BeIn or a comparison operator.

For example:

```powershell
Count -Value (Param NamePatterns) -Name pattern -Where { Field name | Must -BeLike (Current pattern) } | Must -Be (Param NamePatterns -Length)
```

See [ADR-0020](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0020-arm-expression-helpers.md).

## BYL3131

**Built-in member not in the snapshot** (warning)

A PolicyDefinition -Id names a built-in policy, at /providers/Microsoft.Authorization/policyDefinitions/ with no scope, that isn't in Bylaw's snapshot of the public cloud's built-in policies (ADR-0058), so its parameters and version aren't checked. Either the ID is wrong, or the policy is newer than the snapshot, or it is only in another cloud, such as Azure Government. It's a warning, not an error, because the snapshot is some weeks old.

**To fix it:** Check the ID against the built-in in the portal or with Get-AzPolicyDefinition -Name <guid>. If it is right, a later release's snapshot will know it; suppress the warning until then, or for another cloud's built-ins.

See [ADR-0058](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0058-built-in-policy-snapshot.md).

## BYL3132

**Deprecated built-in member** (warning)

A PolicyDefinition -Id includes a built-in policy that Microsoft has deprecated: it is no longer maintained, and may be removed. Its display name usually starts [Deprecated]: and often names the policy that replaces it.

**To fix it:** Include the policy that replaces it, or remove the member.

See [ADR-0058](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0058-built-in-policy-snapshot.md).

## BYL3133

**Preview built-in member** (information)

A PolicyDefinition -Id includes a built-in policy in preview. Preview policies can change, or be withdrawn, before they are generally available.

**To fix it:** Nothing, if the preview is what you want. Check the policy's changes when Bylaw's snapshot moves.

See [ADR-0058](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0058-built-in-policy-snapshot.md).

## BYL3134

**Member doesn't fit the built-in policy** (warning)

A PolicyDefinition -Id includes a built-in policy, and Bylaw's snapshot of the built-in policies (ADR-0058) says Azure would reject the member: it passes a name that isn't one of the policy's parameters, leaves out one without a default, passes a value of the wrong type or one the parameter doesn't allow, or asks for a -Version that matches none of the versions Azure keeps. The message says which. A member from the build gets these checks as errors (BYL3121 to BYL3126). For a built-in they are a warning, because the snapshot can be older than the policy, and an error couldn't be suppressed until a release brought a newer one; -WarningsAsErrors fails the build on them. A member pinned to an older version than the snapshot's isn't checked for parameters: the snapshot has the latest version's only.

**To fix it:** Correct the member as the message says. If the built-in has changed since the snapshot, suppress the warning on that member until a newer release.

See [ADR-0058](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0058-built-in-policy-snapshot.md).

## BYL3140

**substring() without a length check** (warning)

An expression takes substring() of a value that isn't a literal, such as a field or a parameter. substring() fails when the value is shorter than the range, and Learn says a failed evaluation is an implicit deny, so every request with a shorter value is blocked, whether the policy meant to block it or not. A substring() inside an if() whose test uses length() is taken to be guarded. Follows azure-policy-linter's unguarded-substring-function.

**To fix it:** Check the length first, and use the whole value when it's shorter.

For example:

```powershell
Arm "[if(greaterOrEquals(length(field('name')), 3), substring(field('name'), 0, 3), field('name'))]" | Must -Be 'abc'
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3141

**Compared value is only tryGet()** (warning)

The value a field or expression is compared with is a tryGet() call and nothing else. tryGet() is null when the property is missing, comparing with null fails evaluation, and a failed evaluation denies the request. tryGet() as the subject of a value condition isn't reported: the equality and text operators, such as equals, in, like and contains, treat a null subject as an empty string. Follows azure-policy-linter's unguarded-tryget-operator-value.

**To fix it:** Give it a fallback with coalesce(), one no real value matches.

For example:

```powershell
Field name | Must -Be (Arm "[coalesce(tryGet(field('tags'), 'owner'), '')]")
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3142

**Identity claim read directly** (warning)

An expression reads a claim of requestContext().identity directly, as requestContext().identity.appid or requestContext().identity['...']. A claim isn't in every token, reading a missing one fails evaluation, and a failed evaluation denies the request. Follows azure-policy-linter's unguarded-request-context-identity-access.

**To fix it:** Read it with tryGet(), which is null for a missing claim, and coalesce() for a fallback.

For example:

```powershell
Arm "[coalesce(tryGet(requestContext().identity, 'appid'), '')]" | Must -BeIn (Param AllowedClientAppIds)
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3143

**VM OS type tested on creation** (warning)

The rule tests Microsoft.Compute/virtualMachines/storageProfile.osDisk.osType, which Azure sets only after the VM is created. A request to create a VM doesn't have it, so an Audit, Deny, Append or Modify policy that depends on it doesn't act on new VMs as intended. Compliance of existing VMs is right. AuditIfNotExists and DeployIfNotExists evaluate after creation, so they aren't reported. Follows azure-policy-linter's vm-os-type-field-alias.

**To fix it:** Identify the OS from the request: osProfile.linuxConfiguration or osProfile.windowsConfiguration exists, or the image, with Microsoft.Compute/imagePublisher, imageOffer, imageSku or imageId.

For example:

```powershell
When { Field osProfile.linuxConfiguration | Must -Exist }
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3144

**siteConfig setting required without -IfPresent** (warning)

A Require statement checks an App Service siteConfig setting, Microsoft.Web/sites/siteConfig.* or its slots equivalent, so a missing value is a violation (ADR-0004). Azure returns some siteConfig settings as null when it reads an app, and a request can leave a setting out without changing it, so the policy reports or blocks apps whose setting is in fact compliant. Follows azure-policy-linter's app-service-config-field-alias.

**To fix it:** Add -IfPresent, so only a value that is set is checked, and check the setting through Microsoft.Web/sites/config too, which reports it reliably.

For example:

```powershell
Field siteConfig.ftpsState | Must -BeIn 'FtpsOnly', 'Disabled' -IfPresent
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3145

**NSG security rules checked one way only** (warning)

A security rule can be created or changed in a network security group's securityRules property, which Azure evaluates against Microsoft.Network/networkSecurityGroups, or on its own, as a Microsoft.Network/networkSecurityGroups/securityRules resource, which it evaluates only against that type. The policy checks one of the two, and no policy in the build checks the other, so rules made the other way aren't checked. It is checked across the build, so a policy whose partner is in another file isn't reported. A count of the rules alone, with no condition on them, is about the group and isn't reported. Follows azure-policy-linter's nsg-security-rule-parent-only-enforcement and nsg-security-rule-child-only-enforcement. Test-Bylaw -Partial, which checks part of a project, leaves it out, since the rest of the project isn't checked (ADR-0061).

**To fix it:** Add a policy for the other type, as the network-deny-inbound-from-internet example does.

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3146

**App Service setting checked one way only** (warning)

An App Service setting can be changed in the app's siteConfig, which Azure evaluates against Microsoft.Web/sites, or through the app's Microsoft.Web/sites/config resource, which it evaluates only against that type. The same goes for slots. The policy checks the setting one way, and no policy in the build checks the same setting the other way. Only settings with an alias both ways are reported. It is checked across the build, so a policy whose partner is in another file isn't reported. Follows azure-policy-linter's app-service-config-field-alias. Test-Bylaw -Partial, which checks part of a project, leaves it out, since the rest of the project isn't checked (ADR-0061).

**To fix it:** Add a policy for the other type that checks the same setting: siteConfig.<setting> with -IfPresent on Microsoft.Web/sites, or <setting> on Microsoft.Web/sites/config.

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3150

**Description repeats the display name** (information)

The description is the display name again, ignoring case and surrounding spaces. The portal shows both, so the description is the place to say what the policy checks and why. Information, so it is shown only with -InformationAction Continue. Follows azure-policy-linter's description-duplicates-display-name.

**To fix it:** Describe what the policy checks and why, or leave Description out.

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3151

**type compared with a broad operator** (information)

The type field is compared with like, match or contains, or their negations. They match by pattern or text, so they can match resource types you didn't mean: contains 'virtualMachines' matches Microsoft.Compute/virtualMachines/extensions too, and like 'Microsoft.Compute/*' every Compute type. That can be what's meant, with Resource *, so it is Information. Follows azure-policy-linter's broad-type-matching-operator.

**To fix it:** Use -Be for one type, or -BeIn with a list.

For example:

```powershell
When { Field type | Must -BeIn 'Microsoft.Compute/virtualMachines', 'Microsoft.Compute/virtualMachineScaleSets' }
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3152

**Logical function in a value condition** (information)

A value condition's expression is and(), or() or not() of other checks. Compliance details then show only its result, not which check failed. if() isn't reported: it is how an expression avoids a failed evaluation, as BYL3140 suggests. Follows azure-policy-linter's logical-functions-in-value-conditions.

**To fix it:** Write each check as its own statement, combined with AllOf or AnyOf, or negated with -Not, unless the function is needed to avoid a failed evaluation.

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3153

**length() of an array alias** (information)

An expression is length() of an array alias, as a value condition, or as what a count of the same array is compared with. Count says the first directly, and a count compared with its array's own length is "every element" or "none", which Each, or a count of the elements that don't match compared with 0, says directly. Follows azure-policy-linter's length-function-on-array-alias and count-less-than-array-length.

**To fix it:** Use Count path[*], with -Where for the elements to count, or Each.

For example:

```powershell
Count securityRules[*] | Must -BeLessOrEqual 10
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3160

**Kubernetes without its mode, or its mode without Kubernetes** (error)

Mode = 'Microsoft.Kubernetes.Data' and the Kubernetes keyword go together. The mode evaluates what runs in a cluster, which only a constraint template or mutation describes, and the keyword's details mean nothing in another mode (ADR-0051).

**To fix it:** With Kubernetes, set Mode = 'Microsoft.Kubernetes.Data' in Properties. With that mode, use Kubernetes in place of Effect.

See [ADR-0051](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0051-resource-provider-modes.md).

## BYL3162

**Invalid Resource for a Kubernetes policy** (error)

Under Mode = 'Microsoft.Kubernetes.Data', one Resource names the clusters the policy applies to, Microsoft.ContainerService/managedClusters, Microsoft.Kubernetes/connectedClusters or both, and has no block: the constraint template decides what complies, and Kubernetes -Kinds, -Namespaces and -LabelSelector what it applies to (ADR-0051).

**To fix it:** Name one or both cluster types in one Resource, and leave out the block.

For example:

```powershell
Resource 'Microsoft.ContainerService/managedClusters', 'Microsoft.Kubernetes/connectedClusters'
```

See [ADR-0051](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0051-resource-provider-modes.md).

## BYL3163

**AddToNetworkGroup without its mode, or the mode without it** (error)

Mode = 'Microsoft.Network.Data' and AddToNetworkGroup go together. Azure allows the addToNetworkGroup effect in no other mode, and only addToNetworkGroup and Disabled in this one, measured in a sandbox (ADR-0056).

**To fix it:** With AddToNetworkGroup, set Mode = 'Microsoft.Network.Data' in Properties. With that mode, use AddToNetworkGroup in place of Effect.

See [ADR-0056](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0056-network-data-mode.md).

## BYL3164

**Field Microsoft.Network.Data doesn't allow** (error)

Under Mode = 'Microsoft.Network.Data', a rule can test only id, name, type, location and tags. Azure rejects every alias, and fields such as kind and fullName, when the definition is created, measured in a sandbox (ADR-0056).

**To fix it:** Select the virtual networks by id, name, location or tags, or by a value condition such as resourceGroup().name.

For example:

```powershell
When {
    Field name | Must -BeLike 'vnet-prod-*'
    Tag Environment | Must -Be 'Production'
}
```

See [ADR-0056](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0056-network-data-mode.md).

## BYL3165

**Require under Microsoft.Network.Data** (error)

An AddToNetworkGroup policy adds the virtual networks its rule selects to the network group. A Require block would add the ones that break the requirement, which reads backwards, so the conditions go in When (ADR-0056).

**To fix it:** Move the conditions to When, as what a virtual network must be to join the group.

For example:

```powershell
Resource 'Microsoft.Network/virtualNetworks' {
    When {
        Tag Environment | Must -Be 'Production'
    }
}
```

See [ADR-0056](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0056-network-data-mode.md).

## BYL3166

**A type a network group can't hold** (warning)

A Virtual Network Manager network group holds virtual networks or subnets. Azure accepts an AddToNetworkGroup policy on any type, but one on another type adds nothing (ADR-0056).

**To fix it:** Use Resource 'Microsoft.Network/virtualNetworks', or 'Microsoft.Network/virtualNetworks/subnets' for a group of subnets.

See [ADR-0056](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0056-network-data-mode.md).

## BYL3167

**Resource block repeated** (warning)

Two Resource blocks name the same types and have the same block, so the second is the same branch of the rule again and adds nothing. It is usually a copy that was meant to change (ADR-0055).

**To fix it:** Remove the repeated block, or change its types or what it checks.

See [ADR-0055](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0055-several-resource-types.md).

## BYL3168

**Caller with an effect Azure rejects** (error)

Azure accepts requestContext().identity only with the Deny, Audit, DenyAction, AuditAction and Disabled effects, and rejects a definition with any other when it is created (InvalidRequestContextIdentityExpression), measured on 2026-12-06: Modify, Append, AuditIfNotExists, DeployIfNotExists and Manual. Learn lists Modify and DeployIfNotExists, but Azure rejects them (ADR-0044).

**To fix it:** Use Deny or DenyAction to block the request, or Audit or AuditAction to let it through.

For example:

```powershell
Require 'Only approved apps write resources' {
    Caller AppId | Must -BeIn (Param AllowedClientAppIds)
}
Effect Deny
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3169

**Effect parameter allows an effect Azure rejects with Caller** (error)

Azure rejects a definition that uses requestContext().identity if its effect parameter allows an effect other than Deny, Audit, DenyAction, AuditAction and Disabled, measured on 2026-12-06 with Modify and Disabled (ADR-0044).

**To fix it:** Allow only Deny, Audit, DenyAction, AuditAction and Disabled.

For example:

```powershell
Parameter Effect -AllowedValues Audit, Deny, Disabled -Default Deny
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3170

**Tests the caller, so compliance is NotApplicable** (information)

Azure tests the identity making the request only when a request is made. A compliance scan has no request to test, so it marks the policy NotApplicable. That is how Azure works, not a mistake. With Audit or AuditAction, each request that matches is recorded in the activity log, as a Microsoft.Authorization/policies/audit/action event, measured on 2026-12-06 (ADR-0044).

**To fix it:** Nothing to fix. To see what an Audit policy found, read the activity log. To report on resources too, write a separate policy that tests them.

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3171

**Caller in an existence condition** (error)

The Require blocks of AuditIfNotExists and DeployIfNotExists describe the related resource, which Azure checks after the request, so there is no caller to test. Azure rejects requestContext().identity with either effect anyway (BYL3168) (ADR-0044).

**To fix it:** Test the caller in the policy's own When or Require.

For example:

```powershell
When { Caller Type | Must -Be 'user' }
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3172

**Caller Type that never matches** (warning)

Learn documents user and app as the values of the idtyp claim, which Caller Type reads, so another value would never match. It is a warning, in case Azure adds types (ADR-0044).

**To fix it:** Compare with user or app.

For example:

```powershell
Caller Type | Must -Be 'app'
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3173

**Not an IP range** (error)

ipRangeContains takes an IPv4 or IPv6 address, a CIDR range, or a start and end address of one family. Anything else fails when the policy is evaluated, which denies the request (ADR-0044).

**To fix it:** Write the range as an address, a CIDR range or start-end.

For example:

```powershell
Caller IpAddress | Must -BeInRange '203.0.113.0/24', '192.168.0.1-192.168.0.9', '2001:db8::/32'
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3174

**-BeInRange parameter that isn't a String** (error)

ipRangeContains takes one range, so -BeInRange takes one range from a parameter. A list of ranges in an Array parameter could mix IPv4 and IPv6, and testing an address against a range of the other family fails evaluation, which denies the request. Bylaw checks the family of ranges you list, but can't check a parameter's (ADR-0044).

**To fix it:** Declare the parameter as a String, and use one parameter for each range, or list the ranges themselves.

For example:

```powershell
Parameter AllowedRange -Type String
...
Caller IpAddress | Must -BeInRange (Param AllowedRange)
```

See [ADR-0044](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0044-caller-identity.md).

## BYL3175

**Ordering a Boolean, Array or Object field** (warning)

A Must orders a field, with -BeGreaterThan, -BeGreaterOrEqual, -BeLessThan or -BeLessOrEqual, that the alias snapshot says is a Boolean, an Array or an Object. Those operators order numbers, text and dates. Azure accepts the definition, but the comparison is probably not what was meant. Text isn't reported: Azure orders it ordinally, as TLS version policies rely on. Only aliases whose type Azure gives are checked. Follows azure-policy-linter's ordering-operator-on-incompatible-field-type.

**To fix it:** Use -Be for a Boolean. For an Array, count its elements, or test each with Each. For an Object, name the property to compare.

For example:

```powershell
Field supportsHttpsTrafficOnly | Must -Be $true
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3176

**Whole Array or Object compared as one value** (warning)

A Must compares a field with -Be, -BeIn, -BeLike, -Match or -MatchCase, or their -Not forms, and the alias snapshot says the field is an Array or an Object. Those operators compare one value, so the whole array or object is compared, which is rarely what was meant. Azure accepts the definition. Only aliases whose type Azure gives are checked. Follows azure-policy-linter's array-compared-as-scalar and object-compared-as-scalar.

**To fix it:** For an Array, test its elements with Each path[*], or count them with Count path[*] -Where. For an Object, name the property to compare.

For example:

```powershell
Each networkAcls.ipRules[*] {
    Field action | Must -Be 'Allow'
}
```

See [ADR-0053](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0053-diagnostics-from-linter-rules.md).

## BYL3177

**Constant -Condition** (error)

A Modify operation's -Condition reads none of parameters(), requestContext(), policy() or utcNow(), so its value is the same for every request. Azure refuses such a definition, with InvalidModifyOperationCondition: "Modify operation conditions require at least one assignment-time or evaluation-time expressions". Learn doesn't say so; it was measured in a sandbox for ADR-0069. A condition that uses field(), resourceGroup() or subscription() is BYL3068 instead.

**To fix it:** Read a parameter, or the request, in the condition, as a condition on the API version does. If the operation should always apply, remove the condition. If it should never apply, remove the operation.

For example:

```powershell
Field minimumTlsVersion | AddOrReplace 'TLS1_2' -Condition (Arm "[greaterOrEquals(requestContext().apiVersion, '2019-04-01')]")
```

See [ADR-0069](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0069-simulating-modify-and-append.md).

## Retired codes

These codes are no longer reported. Each keeps its number, which is never given to another check.

### BYL3077

**Effect parameter allows AuditAction** (retired on 2026-12-02)

A DenyAction policy's effect parameter that allowed AuditAction was a warning until a sandbox run showed that Azure checks AuditAction as it checks DenyAction, and that an assignment with it lets the action through and logs it as a policy audit event. DenyAction's effect parameter may now allow it, so nothing is reported.

See [ADR-0017](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0017-effects-in-language-version-1-0.md).

### BYL3116

**-Version fixes the patch** (retired on 2026-12-01)

PolicyDefinition -Version with a fixed patch, such as 1.0.3, was a warning. A sandbox run showed Azure rejects one on an initiative member, so it is now part of BYL1053, an error. It was never released.

See [ADR-0033](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0033-initiatives.md).

### BYL3161

**Resource with several types** (retired on 2026-12-03)

Resource took several types only under Mode = 'Microsoft.Kubernetes.Data'. Since ADR-0055, any policy can name several types, so it is no longer an error.

See [ADR-0055](https://github.com/markwragg/PowerShell-Bylaw/blob/main/docs/adr/0055-several-resource-types.md).

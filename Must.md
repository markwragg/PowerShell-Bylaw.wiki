# Must

## SYNOPSIS
Asserts the compliant state of the piped field. Exactly one operator per Must.

## SYNTAX

```
Must [-InputObject <Object>] [-Be <Object>] [-BeIn <Object[]>] [-BeInRange <Object[]>] [-BeLike <Object>] [-Match <Object>] [-MatchCase <Object>] [-ContainText <Object>] [-ContainKey <Object>] [-Exist
] [-BeGreaterThan <Object>] [-BeGreaterOrEqual <Object>] [-BeLessThan <Object>] [-BeLessOrEqual <Object>] [-Not] [-IfPresent] [-Strict] [<CommonParameters>]
```

## USED IN
When, Require, Each, AnyOf, AllOf, Count -Where

## EXAMPLES

### Example 1
```powershell
Field publicNetworkAccess | Must -Be 'Disabled'
```

### Example 2
```powershell
Each networkAcls.ipRules[*] { Field value | Must -Not -Be '0.0.0.0/0' }
```

### Example 3
```powershell
Field minimumTlsVersion | Must -BeIn 'TLS1_2', 'TLS1_3' -IfPresent
```

Every operator is named, as in Field x | Must -Be 'y': none takes a position.

## PARAMETERS

### -InputObject
What is tested: a Field, Tag, Element, Count or value, piped to Must.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: true (ByValue)
```

### -Be
Compliant when the value equals this. Emits equals; the violation is notEquals.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -BeIn
Compliant when the value is one of these. Emits in; the violation is notIn.

```yaml
Type: Object[]
Required: false
Position: named
Accept pipeline input: false
```

### -BeInRange
For Caller IpAddress: compliant when the address is in one of these ranges, each an
address, a CIDR range or start-end, or in the range a String parameter holds. Emits
ipRangeContains.

```yaml
Type: Object[]
Required: false
Position: named
Accept pipeline input: false
```

### -BeLike
Compliant when the value matches this wildcard pattern, with at most one *. Emits like.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Match
Compliant when the value matches this Azure match pattern (# a digit, ? a letter, . any
character), ignoring case. Emits matchInsensitively.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -MatchCase
As -Match, but case-sensitive. Emits match.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -ContainText
Compliant when the value contains this text. Emits contains.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -ContainKey
Compliant when the value has this key, such as a tag name. Emits containsKey.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Exist
Compliant when the value is present. Emits exists: true.

```yaml
Type: SwitchParameter
Required: false
Position: named
Accept pipeline input: false
```

### -BeGreaterThan
Compliant when the value is greater than this. Emits greater.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -BeGreaterOrEqual
Compliant when the value is greater than or equal to this. Emits greaterOrEquals.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -BeLessThan
Compliant when the value is less than this. Emits less.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -BeLessOrEqual
Compliant when the value is less than or equal to this. Emits lessOrEquals.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

### -Not
Inverts the operator.

```yaml
Type: SwitchParameter
Required: false
Position: named
Accept pipeline input: false
```

### -IfPresent
A missing field is compliant (top level only, ADR-0004).

```yaml
Type: SwitchParameter
Required: false
Position: named
Accept pipeline input: false
```

### -Strict
A missing element field is a violation (inside Each only, ADR-0004).

```yaml
Type: SwitchParameter
Required: false
Position: named
Accept pipeline input: false
```

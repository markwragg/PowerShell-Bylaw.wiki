# Caller

## SYNOPSIS
A claim of the identity making the request, tested at request time (ADR-0044). Pipe it to
Must in Require or When.

## SYNTAX

```
Caller [-Name] <String> [<CommonParameters>]
Caller -Claim <String> [<CommonParameters>]
```

## DESCRIPTION
Caller emits [tryGet(requestContext().identity, '<claim>')], and Bylaw guards each test with
[contains(requestContext().identity, '<claim>')], so a request without the claim does what
the source says: in Require it is a violation, unless the Must has -IfPresent, and in When
the policy doesn't apply to it. Must -Exist tests whether the claim is there.

Azure accepts an identity condition only with Deny, Audit, DenyAction, AuditAction and
Disabled, and tests it only when a request is made. A compliance scan marks the policy
NotApplicable.

Caller IpAddress is the IP address the request came from, in preview, tested with
Must -BeInRange. Azure allows it only with Deny, DenyAction and AuditAction.

## USED IN
When, Require, AnyOf, AllOf

## EXAMPLES

### Example 1
```powershell
Caller AppId | Must -BeIn (Param AllowedClientAppIds)
```

### Example 2
```powershell
Caller AuthContext | Must -ContainText 'p1'
```

### Example 3
```powershell
When { Caller Type | Must -Be 'user' }
```

### Example 4
```powershell
Caller IpAddress | Must -BeInRange '203.0.113.0/24', '2001:db8::/32'
```

## PARAMETERS

### -Name
The claim: Type, AppId, ObjectId, Issuer, AuthContext, AuthMethods or ManagedIdentity, or
IpAddress for the address the request came from.

```yaml
Type: String
Required: true
Position: 1
Accept pipeline input: false
```

### -Claim
Any other claim, by the exact name Azure reads, such as xms_idrel.

```yaml
Type: String
Required: true
Position: named
Accept pipeline input: false
```

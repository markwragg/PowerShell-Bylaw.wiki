# AddToNetworkGroup

## SYNOPSIS
Adds the virtual networks the policy selects to an Azure Virtual Network Manager network
group, for Mode = 'Microsoft.Network.Data'. Use it instead of Effect.

## SYNTAX

```
AddToNetworkGroup [[-NetworkGroupId] <Object>] [-Effect <Object>] [<CommonParameters>]
```

## DESCRIPTION
The policy's Resource and When select the virtual networks, or subnets, to add, by id, name,
type, location and tags: the mode allows no other fields. -NetworkGroupId is the group's full
resource ID, written out: Azure doesn't take a parameter there. When the definition is
created, Azure checks that the group exists and that you can join virtual networks to it.

## USED IN
Policy

## EXAMPLES

### Example 1
```powershell
AddToNetworkGroup -NetworkGroupId '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-network/providers/Microsoft.Network/networkManagers/nm-hub/networkGroups/ng-production'
```

## PARAMETERS

### -NetworkGroupId
The network group's full resource ID:
/subscriptions/<id>/resourceGroups/<group>/providers/Microsoft.Network/networkManagers/<manager>/networkGroups/<name>.

```yaml
Type: Object
Required: false
Position: 1
Accept pipeline input: false
```

### -Effect
The effect as a parameter, (Param Effect), which allows addToNetworkGroup and Disabled.
Without it, the effect is addToNetworkGroup.

```yaml
Type: Object
Required: false
Position: named
Accept pipeline input: false
```

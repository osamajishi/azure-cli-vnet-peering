# Configuring Hub-and-Spoke Virtual Network Peering with Azure CLI

## Objective

Build a hub-and-spoke virtual network topology with Azure CLI, peer the hub to regional and global spokes, and validate private connectivity between virtual machines in different networks.

## Resources Created

- Hub virtual network `MarketingVNet`, East US, `10.2.0.0/16`, subnet `Apps` `10.2.1.0/24`
- Spoke virtual network `SalesVNet`, East US, `10.1.0.0/16`, subnet `Apps` `10.1.1.0/24`
- Spoke virtual network `ResearchVNet`, West US, `10.3.0.0/16`, subnet `Data` `10.3.1.0/24`
- Ubuntu virtual machines `SalesVM` (`10.1.1.4`), `MarketingVM` (`10.2.1.4`), and `ResearchVM` (`10.3.1.4`), Standard B2s
- Regional peering between `MarketingVNet` and `SalesVNet`
- Global peering between `MarketingVNet` and `ResearchVNet`
- ARM template `template.json` at the repository root

## Implementation

### 1. Create the virtual networks

Deployed three virtual networks with non-overlapping address spaces: `SalesVNet` (`10.1.0.0/16`, East US, subnet `Apps` `10.1.1.0/24`), `MarketingVNet` (`10.2.0.0/16`, East US, subnet `Apps` `10.2.1.0/24`), and `ResearchVNet` (`10.3.0.0/16`, West US, subnet `Data` `10.3.1.0/24`).

![Create Sales virtual network](images/02-create-sales-virtual-network.png)

![Create Marketing virtual network](images/03-create-marketing-virtual-network.png)

![Create Research virtual network](images/04-create-research-virtual-network.png)

### 2. Validate the virtual networks

Queried the virtual networks and confirmed all three reached a Succeeded provisioning state in East US and West US.

![Validate virtual networks](images/05-validate-virtual-networks.png)

### 3. Deploy the virtual machines

Provisioned Ubuntu Linux virtual machines with Azure CLI: `SalesVM` in `SalesVNet`, `MarketingVM` in `MarketingVNet`, and `ResearchVM` in `ResearchVNet`, each Standard B2s.

![Create Sales virtual machine](images/06-create-sales-virtual-machine.png)

![Create Marketing virtual machine](images/07-create-marketing-virtual-machine.png)

![Create Research virtual machine](images/08-create-research-virtual-machine.png)

### 4. Validate virtual machine state and IP addresses

Confirmed all three virtual machines were running and verified their private and public IP addresses: `SalesVM` `10.1.1.4`, `MarketingVM` `10.2.1.4`, and `ResearchVM` `10.3.1.4`.

![Validate virtual machine state](images/09-validate-virtual-machine-state.png)

![Verify IP addresses](images/10-verify-ip-addresses.png)

### 5. Configure hub-and-spoke peering

Created reciprocal peering between hub `MarketingVNet` and spokes `SalesVNet` (regional) and `ResearchVNet` (global), with virtual network access allowed.

![Create Marketing to Sales peering](images/11-create-marketing-to-sales-peering.png)

![Create Sales to Marketing peering](images/12-create-sales-to-marketing-peering.png)

![Create Marketing to Research peering](images/13-create-marketing-to-research-peering.png)

![Create Research to Marketing peering](images/14-create-research-to-marketing-peering.png)

### 6. Validate peering status

Verified all peering links reached a Connected state on `MarketingVNet`, `SalesVNet`, and `ResearchVNet`.

![Validate Marketing peering](images/15-validate-marketing-peering.png)

![Validate Sales peering](images/16-validate-sales-peering.png)

![Validate Research peering](images/17-validate-research-peering.png)

### 7. Inspect effective routes

Inspected effective route tables and confirmed peering next hops: `VNetPeering` for regional routes and `VNetGlobalPeering` for global routes.

![Effective routes Sales](images/18-effective-routes-sales.png)

![Effective routes Marketing](images/19-effective-routes-marketing.png)

![Effective routes Research](images/20-effective-routes-research.png)

### 8. Review the deployed resources

Reviewed the resource group to confirm the virtual networks, virtual machines, network interfaces, public IP addresses, disks, and network security groups were deployed.

![Resource group resources](images/01-resources.png)

## Validation

Connected by SSH to `SalesVM` through its public IP address, then nested SSH sessions through private IP addresses to `MarketingVM` (`10.2.1.4`) and onward to `ResearchVM` (`10.3.1.4`), confirming end-to-end private connectivity across the regional and global peering links.

![Connect to Sales virtual machine](images/21-connect-to-sales-virtual-machine.png)

![Connect to Marketing virtual machine](images/22-connect-to-marketing-virtual-machine.png)

![Connect to Research virtual machine](images/23-connect-to-research-virtual-machine.png)

## Key Learnings

- Azure CLI virtual network and virtual machine deployment
- Regional and global virtual network peering
- Hub-and-spoke network topology
- Effective route tables and peering next hops
- Validating private connectivity with nested SSH sessions

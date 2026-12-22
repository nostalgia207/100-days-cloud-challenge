### It's basically the same as last challenge so i'll do it in CLI instead.


Used this documentation as a guideline: https://learn.microsoft.com/en-us/cli/azure/azure-cli-vm-tutorial-2?view=azure-cli-latest&tabs=bash

____

![](../99%20Print%20screens/Pasted%20image%2020261222210007.png)

```bash
az network vnet create \                             # command to create a VNet
  --name devops-vnet \                               # Name of said VNet
  --resource-group kml_rg_main-5b86beac4c7a4e4b \    # Existing resource group
  --location southcentralus \                        # Region for the VNet
  --address-prefixes 192.168.0.0/24                  # VNet block
```


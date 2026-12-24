
### Well this is part of learning as well.

I just understood that the credentials they give me in the first and second challenges are supposed to be used in the portal and I was reading documentation and doing everything through CLI.

I'll just skip the explanation on this one since I've already done the same in challenge 2.

Here's a template for creating a VM instead:

```bash
az vm create \
  -g xxxxxxxxxxxxxxxxxx \
  --name datacenter-vm \
  --image Ubuntu2204 \
  --size Standard_B2ls_v2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --storage-sku Standard_LRS \
  --os-disk-size-gb 30
```
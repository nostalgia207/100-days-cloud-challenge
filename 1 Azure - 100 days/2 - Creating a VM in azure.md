
## Creating a VM in CLI

Just a simple VM in cli with a couple parameters:

-  name = xfusion-vm
-  region = southcentralus
-  Image = ubuntu 24.04
-  Size = standard_b2ts_v2
-  NSG = Allow ssh
-  OS Disk size = 30 GB
-  SSH with pub key auth

```bash
az vm create \
  --resource-group "name" \   # Resource group ID
  --name "name" \             # VM Name
  --location southcentralus \ # example of region
  --image Ubuntu2404 \        # OS Image
  --size Standard_B2ts_v2 \   # VM Size
  --os-disk-size-gb 30 \      # OS Disk size
  --nsg-rule SSH \            # NSH Rule that allows SSH
  --admin-username "user" \   # Just the user that has permissions
  --generate-ssh-keys         # Command to generate the key pair
```

____
## Testing SSH

Now since the challenge asks me to test SSH into the VM I'll list the VM so I can know the IP and then ssh with user@ip since I have the private key in my machine.

> [!NOTE]
> Command to check the VM and its IP:
>
> ```bash
> az vm list -d -o table
> ```

![](<../99 Print screens/Pasted image 20261213192612.png>)

--

Then I'll just SSH to the VM I created and accept. No pwd needed

```bash
ssh user@IP
```
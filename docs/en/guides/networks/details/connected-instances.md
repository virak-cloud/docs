# Connected Instances

The **Connected Instances** tab displays all Instances currently connected to this network. From here, you can inspect network interface parameters, check the default network status, and manage secondary private IP addresses.

::: tip Note
This tab is the only section available in both **Virtual Switch (Layer 2)** and **Virtual Router (Layer 2 + 3)** networks; however, the table columns adapt depending on the network layer.
:::

## Connected Servers Table Columns

<DarkModeImage
  dark-src="/images/guides/en/dark/networks/vm-connected.webp"
  light-src="/images/guides/en/light/networks/vm-connected.webp"
  alt="List of connected Instances"
/>

### In Virtual Router (Layer 2 + 3):

- **Number:** Row index.
- **Instance Name:** Name of the connected Instance. Clicking the name navigates directly to that instance's details page.
- **IP Address:** Private IPv4 address assigned to the instance within this network, with a copy button.
- **IPv6 Address:** Displays the instance's IPv6 address if the network plan supports IPv6.
- **MAC Address:** MAC address of the network interface attached to this network, with a copy button.
- **Secondary IPs:** A badge indicating the number of secondary IP addresses assigned to this interface.
- **Default Network:** Shows whether this network is configured as the default gateway and outbound routing path for the server (Yes / No).
- **Actions:** Buttons to add a secondary IP and expand the row to view or remove existing ones.

### In Virtual Switch (Layer 2):

Because a Layer 2 network does not provision a router, IP addressing is not assigned by the panel and must be configured manually inside the guest OS. Therefore, only the **Number**, **Instance Name**, **MAC Address**, and **Default Network** columns are displayed.

## Managing Secondary IPs

Secondary IPs allow you to assign multiple private IP addresses to a single network interface on a instance. This is useful for hosting multiple SSL-enabled websites, containerized workloads, or routing specific services through Port Forwarding or Static NAT.

### Adding a Secondary IP:

1. In the target server's row, click the green **Add Secondary IP** icon under the Actions column.
2. A confirmation dialog appears; upon confirming, a new private IP from the network range is assigned to the server in the panel.

::: tip Operating System Configuration
After assigning a secondary IP in the panel, you must configure it on the server's network interface inside the operating system. For example, in Linux run:

```bash
sudo ip addr add <SECONDARY_IP>/32 dev <INTERFACE>
```

_(Replace `<SECONDARY_IP>` with the assigned IP, and `<INTERFACE>` with your network interface name, such as `eth0` or `ens3`)._
:::

### Viewing and Deleting Secondary IPs:

- If a server has secondary IPs, clicking its row or the expand arrow opens an expanded details section.
- All secondary IPs assigned to that server are listed.
- Clicking the red cross icon beside any address removes and releases that secondary IP.

::: warning Limitations

- Each cloud instance can have a maximum of **10 secondary IP addresses** in a network.
- If the instance is in a suspended status or another IP operation is currently in progress, the Add Secondary IP button is disabled.
  :::

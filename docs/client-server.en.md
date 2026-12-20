# OPC DA on two PCs — client and server setup

[Home](../README.md) · [User guide](usage.en.md) · [FAQ](faq.en.md) · [简体中文](client-server.md)

**Client A initiates the connection. Server B supplies the tags.** If an OPC DA server is already available, start by installing DComEasy on A. B can receive the checks without a second copy of DComEasy.

## Which PC should I use?

| Task | Client A | Server B |
| --- | --- | --- |
| Software | DComEasy for testing, or the final data collection application | The vendor’s OPC DA server. Install DComEasy here if you want to use its local diagnostics or configuration tools on B |
| Diagnostics and Configuration | Inspect or change A’s local settings | Run on B to inspect or change B’s settings |
| Network and Connection | Enter B’s address as the target and host | Confirm the service is available and identify a readable tag |
| Local firewall | Rules saved on A affect inbound traffic to A | To allow A to reach B, select B’s local IP and enter A as the source on B |

For example, a workstation running DComEasy is A. A separate Windows PC or virtual machine running the vendor’s server is B. If both PCs supply tags, swap their roles to test the other direction separately.

## Step 1 — Check the server and tags on B

1. Use the vendor’s console to check the OPC DA server. For a Windows service, press **Win + R**, enter `services.msc`, press **Enter** and locate the service. Some servers run only when a client connects.
2. Ask the server operator for a ProgID or CLSID and the complete ItemID of a readable tag. You can also discover registered servers via OPCEnum from A.
3. On B, press **Win + R**, enter `cmd`, press **Enter** and run `ipconfig`. Identify the IPv4 address of the network adapter A can reach. If you need to restrict inbound traffic by source, check A’s address as well.

**OPCEnum** helps clients find registered OPC DA servers. The vendor’s server supplies the tags. Installing DComEasy or starting OPCEnum does not create tags.

## Step 2 — Check communication from A

1. Run DComEasy as administrator and open **Network**. Enter B’s address, keep port `135`, leave **OPC server** blank and click **Check**. Basic checks require no OPC credentials.
2. Inspect **TCP 135** and **RPC** separately, even when Ping receives no reply. If TCP 135 fails, verify the address and B’s inbound policy before retrying.
3. Open **Configuration → OPC Credentials**, enter the local test account on A and press **Enter** in the password field. Successful validation means A accepted the credentials. B must also recognize the identity and allow access. There is no need to click **Apply** just to validate credentials.
4. If you know the ProgID or CLSID, enter it in **OPC server** on **Network** and click **Check** again. After remote RPC succeeds, review the separate dynamic port results for OPCEnum and the target server. For untested items, read the explanation in that row.

## Step 3 — Read a tag from A

1. Open **Connection**. Set the host to B’s address and keep port `135`. Enter the ProgID directly or click the magnifier beside ProgID, then open the drop-down and select a server.
2. If the server operator supplies the exact CLSID, enter it in the optional CLSID field. It takes precedence over ProgID. Clear the old CLSID when switching servers.
3. Click **Test**. After a successful connection, expand the tree on the left. Right-click a readable tag and choose **Add to monitoring**. Right-click the tag on the right and select **Read once**. Alternatively, enter the complete ItemID in the search field and press **Enter**.
4. Check the value, quality and server timestamp, then repeat the read. A constant value can stay the same. Use a known changing tag to verify updates. Finally, retest with the actual data collection application under its own runtime account.

## Change settings only where needed

| Symptom | Where to act | What to do |
| --- | --- | --- |
| Local automation component missing on A | A | Run **Diagnostics → Start diagnosis**, then select the relevant item in **Configuration → Environment repairs**. Preview and confirm |
| Server discovery fails | B | Check the vendor server and OPCEnum registration and service state. If DComEasy is installed, run local diagnostics and open the blue recommendation for the affected item |
| TCP 135 passes, dynamic port times out | B and the network between the PCs | Identify the affected service and traffic direction. If B blocks inbound traffic, review the steps below |
| Remote launch, activation or access denied | B | Check the identity recognized by B, machine restrictions and application-specific permissions. Change only the required permissions and retest from A |

### Allow specific clients on B

Saving firewall rules in DComEasy requires Pro or Enterprise on B. If suitable rules are already in place, skip this step.

1. On B, open **Network → Local firewall → OPC clients**. Select the address on which B provides the service under **Local IP**. The target host above is for testing only.
2. Click **Add rule** and enter A’s source address in the client column. If client C also needs access, add a second row for C. Use individual rules when only two clients need access.
3. Click **Save changes** and confirm. Changes apply to the selected local IP, active network profiles and current tab. Retest from A and read the tag again.
4. To withdraw a rule, choose **Remove** on that row and **Save changes**. If access continues, check for other rules covering the same source.

The OPC rules cover TCP 135 and Windows dynamic RPC ports. There is no need to save each observed port. Restrict sources to trusted clients because these rules may allow access to other RPC services. Keep the firewall enabled. See Microsoft’s guidance on [RPC inbound rules](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/configure) and [default DCOM launch permissions](https://learn.microsoft.com/en-us/windows/win32/com/defaultlaunchpermission).

**Moving settings between PCs**　A `.dc` file contains sensitive credentials. It fills the Configuration draft without transferring target addresses, network adapters or firewall rules. Review **Changes** on the destination PC before applying anything.

[Find a symptom in the FAQ](faq.en.md)

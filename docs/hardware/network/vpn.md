---
title: vpn
created: 2022-09-05T04:00:22
modified: 2026-12-23T01:21:13
tags:
  - network
  - details
  - getting-started
  - infrastructure
aliases:
  - Admin VPN
id: vpn
---

# Admin VPN

The admin VPN is set up to allow admins to access the network from outside of DCU, giving them an IP address on the VPN subnet with access to the internal network for troubleshooting, testing and integrating.

If you just want to create a new client configuration, go here: [adding a new client](#adding-a-new-client)

## Setup

We use a `WireGuard` VPN managed by udm-beasts.

## Adding a New Client

1. In the udm-beasts webui, open the Network application and go to **Settings > VPN > VPN Server**.
2. Select the **Admin VPN** server and click **Add Client**.
3. Give the client a name that identifies the admin and device.
4. Download the configuration file or scan the QR code, then click **Add**.
5. Apply the changes to the VPN server if prompted.

Create a separate client for each device. The configuration file contains a private key, so share it securely.

## Revoking a Client

1. Go to **Settings > VPN > VPN Server** and select the **Admin VPN** server.
2. Select the client and click **Remove**.
3. Apply the changes if prompted.

## Connecting to the VPN

To connect to the VPN, load the client configuration file or QR code from [adding a new client](#adding-a-new-client) onto `WireGuard`.

If you use `NetworkManager` on your machine and have `WireGuard` installed you can import the client file to `NetworkManager` with:

```bash
nmcli connection import type wireguard file /path/to/file.conf
```

The file name must end in `.conf`, and the part before it is used as the interface name, so keep it to 15 characters or fewer with no spaces (for example `rb-admin.conf`).

The connection may activate and be set to connect automatically as soon as it is imported. To stop it connecting automatically:

```bash
nmcli connection modify rb-admin connection.autoconnect no
```

Replace `rb-admin` with your file name without `.conf`. It can then be toggled on and off with `nmtui` or your desktop environment's network configuration screen.

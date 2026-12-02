# Set up sync on your computer

*By C.Du [@snail123815](https://github.com/snail123815) & Joost Willemse [@Karivtan](https://github.com/Karivtan)*

We recommend using the Nextcloud desktop client to access Research Drive files on your local
computer. This allows you to work with your data directly from your file explorer (Windows
Explorer or macOS Finder), and avoids the size limits and timeouts of
[uploading through the web interface](./ResearchDrive_transfer.md).

The **"virtual files" feature** of modern OS is supported in Nextcloud desktop sync, which allows
you to see all your files in Explorer/Finder without taking up local storage space until you open
them. You can also choose to make files available for offline access.

(first-sync-takes-time)=
::: {admonition} Before you start: allow about an hour for the first sync
:class: important
Set this up at a time when you can **leave the computer switched on and connected for around an
hour**. The first sync has to reconcile everything that has been shared with you, and it takes far
longer than later ones.

Do not shut down, sleep, or disconnect the computer part-way through. An interrupted first sync can
leave files in an inconsistent state, and in the worst case you can lose data. Wait until the
Nextcloud icon reports that syncing is complete before you close the laptop.
:::

::: {admonition} Do not add data directly to the top-level Research Drive folder
:class: warning
Unlike OneDrive, {ref}`you do not own any space in Research Drive <you-do-not-own-space>` — everything is shared with you. When you open Research Drive, the first screen you see (the **top-level folder**) only shows folders that have been shared with you:

1. The project folder that belongs to a PI
2. Any other folder shared with you

Anything you create **directly in that top-level folder** is **not part of Research Drive** and will **not be synced** — it will be lost.

```{mermaid}
graph LR
    RD["🗄️ Research Drive (top-level folder — what you see when you open Research Drive)"]
    RD --> P1["📁 ProjectA  ← shared with you ✅"]
    RD --> P2["📁 ProjectB  ← shared with you ✅"]
    RD --> BAD1["❌ 📄 my_file.txt created by yourself  ← NOT synced, will be lost!"]
    RD --> BAD2["❌ 📂 my_folder created by yourself  ← NOT synced, will be lost!"]
    RD --> GOOD1["📄 data.txt shared by others  ← synced ✅"]
    P1 --> GOOD2["📂 subfolder created by yourself inside ProjectA  ← synced ✅"]
    style BAD1 fill:#ffcccc,stroke:#cc0000
    style BAD2 fill:#ffcccc,stroke:#cc0000
    style P1 fill:#ccffcc,stroke:#009900
    style P2 fill:#ccffcc,stroke:#009900
    style GOOD1 fill:#ccffcc,stroke:#009900
    style GOOD2 fill:#ccffcc,stroke:#009900
```

:::

```{contents}
---
depth: 3
---
```

## Install Nextcloud desktop client

For University Computer, please find Nextcloud desktop client in the **Company Portal** (Windows 11) or **Managed Software Centre** (macOS). For personal computer, you can download **"Nextcloud Files"** application from the [Nextcloud website](https://nextcloud.com/install/#install-clients). There is also Linux version available.

### University Mac users

The Nextcloud client from the **Managed Software Centre** supports virtual files. If yours does not (see [how to check](#set-up-nextcloud-desktop-client-and-sync-with-research-drive) below), it is probably an outdated build — contact the ISSC helpdesk and ask for the current Nextcloud desktop client. Virtual files is important for efficient storage management and seamless access to Research Drive files on your local machine.

(select-virtual-files-version)=
### Personal Mac users

Download the standard **macOS 13+** client from the [Nextcloud website](https://nextcloud.com/install/#install-clients). Virtual files is built into it, so there is nothing extra to choose.

:::{warning}
Do **not** download the **"MacOS 11+ (legacy)"** build. It is an old version (3.13.4) that does **not** support virtual files, so every file would be downloaded to your Mac and fill up your disk.

If your Mac cannot run macOS 13 or newer, you cannot use virtual files at all. Either upgrade macOS, or work with Research Drive through the [web interface](https://universiteitleiden.data.surf.nl/) and [`rclone`](./ResearchDrive_commandLine.md) instead.
:::

```{note}
Older guides (including earlier versions of this page) told you to pick a separate "Virtual files" download such as *"macOS Virtual files 12+ (64 bit, universal)"* from a dropdown. That dropdown no longer exists — Nextcloud now ships a single macOS client with virtual files included.
```

## Set up Nextcloud desktop client and sync with Research Drive

- [Install the Nextcloud application](#install-nextcloud-desktop-client)
- Open Nextcloud once installed. In the **Log in to Nextcloud** window, enter the following
  server address (1) and click **Log in** (2)

  ```
  https://universiteitleiden.data.surf.nl
  ```

  ```{image} ../_static/images/nextcloud_login_URL.png
  :alt: Enter the server address and click Log in
  :width: 30em
  ```

- A browser page **Connect to your account** opens. Click **Log in** (1) and log in with your
  ULCN account.
- On the **Account access** page, check that it shows your own account and click **Grant access**
  (2). When you see **Account connected**, close the browser page and go back to the Nextcloud
  window.

  ```{image} ../_static/images/nextcloud_login_grantaccess.png
  :alt: Log in, grant access, and the account connected page
  :width: 36em
  ```

- Keep **Virtual files** selected (1). Under **Local sync folder**, click **Choose** (2), create a
  new folder named `RD` directly in your home directory (`C:\Users\<name>\RD` on Windows,
  `/Users/<name>/RD` on macOS), and select it. Then click **Done** (3).
  - The sync folder **must be a *new* or *empty* folder**, and it **must not be synced by
    iCloud, OneDrive, or other services**. Do not use the default suggestion if it points to such a
    location; macOS users should also avoid the "Documents" folder, which is often synced with
    iCloud. A short path directly under your home directory also
    [avoids path length problems](./ResearchDrive_troubleshooting.md#windows-long-path-compatibility-issue).
  - **MacOS users:** you do not need to choose any file or folder to sync, the virtual file system
    will create a virtual drive for you, and you can access the data via the Finder.
  - See {ref}`Virtual files and "Choose what to sync" are mutually exclusive <choose-what-to-sync-are-mutually-exclusive>`

  ```{image} ../_static/images/nextcloud_login_chooselocation.png
  :alt: Keep Virtual files, choose the RD folder as local sync folder, and click Done
  :width: 30em
  ```

- Sync should start after you click **Done**; you can see <span><img alt="windows systemtray icon" src="../_static/images/nextcloud_icon.png" width="24"></span> or <span><img alt="macos icon" src="../_static/images/nextcloud_icon_macos.jpg" width="24"></span> in your system tray located on the bottom right (Windows) or top right (macOS). Expand the system tray if needed.
  The icon changes with the sync state:

  | State | Windows | macOS |
  | ----- | :-----: | :---: |
  | Up to date | <img alt="up to date, Windows" src="../_static/images/nextcloud_state_ok_windows.svg" width="28"> | <img alt="up to date, macOS" src="../_static/images/nextcloud_state_ok_macos.svg" width="32"> |
  | Syncing | <img alt="syncing, Windows" src="../_static/images/nextcloud_state_sync_windows.svg" width="28"> | <img alt="syncing, macOS" src="../_static/images/nextcloud_state_sync_macos.svg" width="32"> |
  | Warning: sync finished, but some files were not synced | <img alt="warning, Windows" src="../_static/images/nextcloud_state_warning_windows.svg" width="28"> | <img alt="warning, macOS" src="../_static/images/nextcloud_state_warning_macos.svg" width="32"> |
  | Error: sync failed | <img alt="error, Windows" src="../_static/images/nextcloud_state_error_windows.svg" width="28"> | <img alt="error, macOS" src="../_static/images/nextcloud_state_error_macos.svg" width="32"> |

  On macOS the icon is white or black, depending on the colour of your menu bar. For a warning or
  an error, left-click the icon to see which files are affected and why; see also
  [Common issues and troubleshooting](./ResearchDrive_troubleshooting.md). Icons: Nextcloud desktop
  client.
- Check your settings:
  - Click the Nextcloud icon <span><img alt="windows systemtray icon" src="../_static/images/nextcloud_icon.png" width="24"></span> or <span><img alt="macos icon" src="../_static/images/nextcloud_icon_macos.jpg" width="24"></span> in the system tray (left-click or right-click both work), then
    click **Settings**.

    ```{image} ../_static/images/nextcloud_systemtray.png
    :alt: Settings in the left-click and right-click menus of the Nextcloud tray icon
    :width: 36em
    ```

  - Check that virtual files are **enabled**. The settings window looks the same on Windows and
    macOS.
    - Under **Classic sync**, the folder line says **Synchronizing virtual files in local
      folder** (1), and there are no tick boxes in front of the project folders.
    - Click the "..." (three dots) button on the right (2). If the menu shows **Disable virtual
      file support ...** (3), virtual files are on: **do not click it**, just close the menu.
    - If the menu shows **Enable virtual file support ...** instead, click it once.

    ```{image} ../_static/images/nextcloud_login_checkvertualfileenabled.png
    :alt: Virtual files enabled in the Nextcloud settings window
    :width: 45em
    ```

- For macOS users, if you cannot find virtual files at all, you are running an outdated client:
  uninstall it and [install the current macOS 13+ client](#select-virtual-files-version). For
  University laptop users, please contact the ISSC helpdesk to request an update instead.

- You can access the data via the file browser (Explorer on Windows, Finder on macOS). You should see the cloud icon on the project folder, that icon will change depending on whether the files are cloud-only or downloaded.

  ```{image} ../_static/images/nextcloud_locations.png
  :alt: Data access via file browser
  :width: 45em
  ```

::: {admonition} Sharing with a whole group
If you want to share a folder with all of your lab members or a specific subgroup, create a
**Team** in the **Contacts** app (in the app menu, the grid of dots at the top left) and share
with the team instead of with individual users — new team members then get access automatically. See
[Share with a group of users](./ResearchDrive_sharing.md#share-with-a-group-of-users).
:::

## Add another account

If you already use the Nextcloud desktop client for another account, for example **SURFdrive**,
you do not need a second installation. One Nextcloud client can sync several accounts at the same
time, so you can add Research Drive next to SURFdrive, or SURFdrive next to Research Drive.

- Left-click the Nextcloud icon <span><img alt="windows systemtray icon" src="../_static/images/nextcloud_icon.png" width="24"></span> or <span><img alt="macos icon" src="../_static/images/nextcloud_icon_macos.jpg" width="24"></span> in the system tray and click **Add account**.

  ```{image} ../_static/images/nextcloud_add_account.png
  :alt: Add account in the left-click menu of the Nextcloud tray icon
  :width: 18em
  ```

- The **Log in to Nextcloud** window opens. From here, follow the same steps as for a first
  login in [Set up Nextcloud desktop client and sync with Research Drive](#set-up-nextcloud-desktop-client-and-sync-with-research-drive),
  using the server address of the account you are adding:

  | Account        | Server address                            |
  | -------------- | ----------------------------------------- |
  | Research Drive | `https://universiteitleiden.data.surf.nl` |
  | SURFdrive      | `https://surfdrive.surf.nl`               |

- Give each account its **own, new, empty local sync folder**, for example `RD` for Research Drive
  and `SURFdrive` for SURFdrive, both directly in your home directory. Never put one account's
  sync folder inside another account's sync folder.

Each account then shows up as its own line in the tray menu and in the **Settings** window, where
you can [check that virtual files are enabled](#set-up-nextcloud-desktop-client-and-sync-with-research-drive)
for each of them separately.

## Next steps

- Moving a large amount of data? Start at
  [Choose how to move your data](./ResearchDrive_transfer.md).
- Sync stuck, or your disk filling up? See
  [Common issues and troubleshooting](./ResearchDrive_troubleshooting.md).

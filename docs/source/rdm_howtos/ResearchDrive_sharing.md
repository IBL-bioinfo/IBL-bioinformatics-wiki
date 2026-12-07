# Share folders with others

*By C.Du [@snail123815](https://github.com/snail123815) & Joost Willemse [@Karivtan](https://github.com/Karivtan)*

This page covers sharing a folder you already have edit access to: with one person, with a team,
how to keep restricted or licensed data limited to the people who need it, and how to name the
shared folder so the people you share it with understand what they are looking at.

You need a folder to share first. If you do not have a project folder yet, see
[Set up and run a project folder](./ResearchDrive_admin.md). The people you share with need a
Research Drive account: if they do not have one yet,
[invite them](./ResearchDrive_admin.md#invite-users).

```{contents}
---
depth: 3
---
```

## Set up share with users

The user needs to have [been invited](./ResearchDrive_admin.md#invite-users), accepted the
invitation and logged in to the Research Drive web interface at least once before you can share a
folder with them. It is recommended to follow the
[intended folder structure](./ResearchDrive.md#intended-structure) and share the folders
accordingly.

Here is how to share a folder with specific users:

- Go to the **Files** tab, locate the target folder, and click the **"Shared"** button, or click
  the "..." (three dots) button and select **"Details"** from the dropdown menu.

  ```{image} ../_static/images/nextcloud_share_1.png
  :alt: share button
  :width: 30em
  ```

  - Make sure the pop-up shows the correct folder name, click "Sharing" tab if not already selected
- In **Internal shares** section, search and add the correct users (*or team name if you already
  created one*), and set permissions to allow editing (for their own folder only).

  ```{image} ../_static/images/nextcloud_share_2.png
  :alt: sharing tab
  :width: 23em
  ```

  - Remember to click **Save Share** after adding each user.

    ```{image} ../_static/images/nextcloud_share_3.png
    :alt: save share button
    :width: 15em
    ```

  - After saving, it should show the user added.

    ```{image} ../_static/images/nextcloud_share_4.png
    :alt: saved share
    :width: 15em
    ```

### Upload only folder

For folders that are meant for users to upload files but not edit or delete files, you can set the
permission to "Create" only. This way, users can only upload files to this folder, but cannot edit
or delete any files in it.

```{image} ../_static/images/nextcloud_share_5.png
:alt: advanced sharing options
:width: 15em
```

## Share with a group of users

If you want to share a folder with a group of users — all of your lab members, or a specific
subgroup — create a **Team** in the **Contacts** app, then share the folder with that team. You
then only manage the team membership, and sharing updates automatically: when you add a new member
to the team, they immediately have access to everything shared with it.

1. Open the app menu (the grid of dots next to the logo, top left) and click **Contacts**.
2. Click **+** next to **Teams** in the left panel and give the team a name.
3. In the team page, click **Add** next to **Members** to add people.

```{image} ../_static/images/nextcloud_share_6.png
:alt: Open Contacts from the app menu, create a team, and add members
:width: 48em
```

## Cannot share with others?

**The person does not show up when you search for them.** They do not have a Research Drive
account yet, or have not accepted their invitation.
[Invite them](./ResearchDrive_admin.md#invite-users), or ask them to accept the invitation and log
in to Research Drive once. After that, they show up in the search.

**You cannot share a folder that was shared with you.** The person who shared it with you did not
give you the **Share** permission. You cannot fix this yourself: ask the owner of the folder (or
whoever shared it with you) to turn it on.

For the owner:

- Go to the **Files** tab, locate the folder, and click the **"Shared"** button to open the
  **Sharing** tab.
- Under **Internal shares**, click the "..." (three dots) next to the person or team that cannot
  share, to open the share settings.
- Click **Advanced settings**, tick **Custom permissions** (1), make sure **Share** is ticked (2),
  and click **Update share** (3).

```{image} ../_static/images/nextcloud_share_permission.png
:alt: Custom permissions with the Share permission ticked
:width: 15em
```

The line under **Custom permissions** at the top of the share settings lists what the share
currently allows (for example "Read, create, edit, share, delete"). If `share` is not in that
list, the recipient cannot share the folder further.

```{note}
With the Share permission, the recipient can pass access on to anyone they like. Only give it to
people you trust to manage access to that folder, such as a lab manager or the person responsible
for a sub-project.
```

## Restricted or licensed data

::: {admonition} Minimise access to data for required research only
:class: important
If your DMP or risk assessment lists this mitigation, this section shows how to apply it on
Research Drive:

- **Who**: only the people who need the data for that research get access.
- **What**: they get no more rights than their work needs, and only group leaders and lab
  managers get the Share permission.
- **How long**: access ends when the research, licence or agreement ends.

The [steps below](#set-up-a-restricted-folder) put this into practice.
:::

Some data may only be seen by the people who work on it. Examples are third-party material you hold
under a licence or a data transfer agreement (a publisher text corpus for text and data mining, an
export from a commercial database, a collaborator's unpublished data) and anything your DMP marks
as restricted.

Third-party copyrights in a dataset must be respected, and data must be stored and shared securely
([Leiden University Employer Copyright Regulations](https://www.organisatiegids.universiteitleiden.nl/en/regulations/general/employer-copyright-regulations),
section 9). Copies made for text and data mining must be stored with an appropriate level of
protection (Dutch Copyright Act, article 15n, inserted by
[Stb. 2020, 558](https://zoek.officielebekendmakingen.nl/stb-2020-558.html)).

::: {admonition} Be careful with the default setup
:class: warning
The [intended folder structure](./ResearchDrive.md#intended-structure) does not decide who can see
what: that depends on how you share the folders. Access to a folder always includes **all of its
subfolders**, so a restricted folder created inside a folder that is already shared, such as a
year or role folder, is visible to everyone who has that folder. Anyone added later to a
[team](#share-with-a-group-of-users) that the folder is shared with gets access too.
:::

### Set up a restricted folder

1. **Give it its own folder** where no folder above it is shared more widely, for example directly
   in the project folder rather than inside a shared year or role folder. Everyone who has the
   whole project folder can still open it. If that is more people than the licence or agreement
   allows, request a separate project folder (see
   [Apply for a project folder](./ResearchDrive_admin.md#apply-for-a-project-folder)). Name the
   folder so it says what it holds and that it is restricted, for example
   `2026_PublisherX_TDM-corpus_RESTRICTED`.
2. **Share it with named people only**: the individual users who work on this research. Do not share
   it with a team.
3. **Give each person the rights their work needs.** People who add or change the data get
   **Allow editing**. People who only use the data, for example a licensed corpus they analyse, get
   **View only**.
4. **Analyse read-only data on IBL servers, not laptops.** View only does not stop people from
   downloading or syncing the files. Ask people with View only to copy the data to an IBL server
   with [`rclone`](./ResearchDrive_commandLine.md) and analyse it there instead of syncing it to
   their own computer. If someone only needs to look at the data and not keep a copy, you can also
   prohibit downloading: in the share's **Advanced settings**, untick **Allow download and sync**.
5. **Consider the Share permission.** Give it only to group leaders and lab managers, who manage
   access to the folder. For everyone else, check that `share` is not in the list under
   **Custom permissions** (see [Cannot share with others?](#cannot-share-with-others)).
6. **No public links.** Do not use **Create public link** under **External shares**: anyone with the
   link gets in, without a Research Drive account.
7. **External collaborators only if the agreement allows it.** Check the licence or agreement
   before sharing with an external (eduID) account.
8. **Set an end date.** When you add each person, open **Advanced settings**, tick
   **Set expiration date** and choose the end date of the licence or the project.
9. **Record and review who has access.** List the people in the DMP, review the list at project
   milestones and when someone leaves, and remove shares that are no longer needed. At the end of the
   project, delete or archive the data as the licence or agreement requires.

```{tip}
Shares on a folder above this one also give access. To see everyone who can reach the folder, open
its **Sharing** tab: people and teams listed under **Internal shares** have a share on the folder
itself, and clicking **Others with access** lists those who reach it through a folder above it.
Only the owner and people with the Share permission see this list.
```

### When folder permissions are not enough

Folder permissions control who can open the data, not what happens to copies afterwards. If the
data are confidential, for example because of strict contract terms or because they contain
personal data, Leiden University's
[Research Drive guidance](https://pubappslu.atlassian.net/wiki/spaces/RD/pages/97222720/How+to+handle+sensitive+data)
may require extra measures such as encrypting files before upload. Ask the faculty Data Steward or
<ibl.rdm@biology.leidenuniv.nl> before uploading.

## Name shared folders clearly

Nextcloud does not show a recipient the path above a folder you share with them. They see only the
folder's own name in their **Files** list — nothing that tells them which project, which raw data,
or which analysis it belongs to.

For example, say you share a folder called `analysis` that actually lives at
`projectA/rawdata_2024-03-15/proteomics/analysis`. You know exactly which analysis that is because
you can see the full path above it. Your collaborator only sees a folder named `analysis`. If they
work with more than one lab, or receive more than one share from you over time, they will soon have
several folders all called `analysis` with nothing to tell them apart.

::: {admonition} Rename the folder before you share it
Renaming in the **Files** tab is the fix, and doing it *before* sharing benefits everyone the
folder is shared with, now and later. If a folder was already shared under a generic name,
recipients can typically rename their own copy after accepting without changing yours — the same
kind of local, non-propagating rename that lets a
[project folder's name differ between Dashboard and Files](./ResearchDrive_admin.md#apply-for-a-project-folder) —
but that only fixes it for the one person who remembers to do it.
:::

### What to include in the name

Include enough identifiers that the folder is self-explanatory and distinguishable from every other
folder anyone else has shared with the same recipient:

- **Project or PI**: project name/code, or PI/lab initials if you share across labs.
- **Date or batch**: raw data date or batch ID, especially if you will share more analyses from the
  same project later.
- **Data type**: `proteomics`, `rnaseq`, `genomics`, etc., if the project spans more than one.
- **Content**: what the folder actually holds — `analysis`, `raw`, `results`, `QC`.

For the example above, `analysis` could become `ProjectA_2024-03-15_proteomics_analysis`, or
`2024-03-15_ProjectA_proteomics_analysis` if you want shares to sort chronologically in the
recipient's file list.

Keep it to the identifiers that actually disambiguate. This folder becomes a new sync root that
your recipient will nest further subfolders under, so an overly long name works against
[keeping paths short](./ResearchDrive_troubleshooting.md#how-to-reduce-the-risk).

### If you cannot rename the folder

Pipelines and scripts sometimes hardcode a folder name like `analysis` in relative paths, so
renaming it would break them. Share the parent folder instead (`proteomics` rather than
`proteomics/analysis`) — the recipient at least sees the data type and can browse in from there.

```{warning}
If the folder is already synced by you or your recipient through the Nextcloud desktop client,
renaming it server-side renames the local synced copy too. Settle on a name before sharing where
possible, and update any local scripts that reference the old path if you rename later.
```

## Leave a share

If a folder or file was shared with you and you no longer need it in your **Files** list, remove it
using **"Leave this share"** in the \[**&middot;&middot;&middot;**\] (three dots) menu.

![leave this share button](../_static/images/nextcloud_leave_share.png)

This removes only *your* shortcut to it. The data itself is untouched — the owner (which may be
ISSC, for a project folder) and anyone else it is shared with keep their access, and nothing is
deleted from the cloud.

::: {admonition} The only way back is asking the owner again
:class: warning
Leaving a share is **not reversible from your side**. The only way to regain access is to ask
whoever shared it with you to share it again.

Do not rely on **Shares → Deleted shares** in the left panel to find it afterwards — a share you
left does **not** appear there.
:::

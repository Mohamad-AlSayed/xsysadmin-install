# xSysAdmin agent installer

The official way to add a server to xSysAdmin. The install code comes from **xSysAdmin → Add server**.

**Linux** (as root):

    curl -fsSL https://raw.githubusercontent.com/Mohamad-AlSayed/xsysadmin-install/main/install.sh | sudo bash -s -- <install-code>

**Windows** (PowerShell as Administrator):

    & ([scriptblock]::Create((iwr -UseBasicParsing https://raw.githubusercontent.com/Mohamad-AlSayed/xsysadmin-install/main/install.ps1).Content)) <install-code>

## Why it lives here

The agent is downloaded from the xSysAdmin platform, but the installer runs it **only if its SHA-256 is listed in
[`agents.sha256`](agents.sha256)**. That list is kept here, apart from the platform, and gets a line only for
agents signed with the xSysAdmin offline signing key. A tampered download, or a compromised platform, can't
install anything. Once installed, the agent checks every update against the same signing key itself.

`agents.sha256`: `<sha256>  <file> <version>`, one line per signed release.

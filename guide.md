# Join RHEL and apply the three admin tiers

The domain controller and the RHEL host are already running. On the domain controller, create the three security groups and their users. Then join the RHEL host and apply the sudo rules.

| Role | Name | Address |
|---|---|---|
| Domain controller | `dc01.ad.dragon.internal` | `192.168.1.30` |
| RHEL member | `rh01.ad.dragon.internal` | `192.168.1.31` |

`rh01` already uses `192.168.1.30` for DNS, and its hostname is `rh01.ad.dragon.internal`. The local login is `lcladmin`. The Active Directory domain is `ad.dragon.internal`.

## 1. Create the groups on the domain controller

Sign in to `dc01` as the domain administrator. Open **Server Manager → Tools → Active Directory Users and Computers**.

The host record for the RHEL member has to exist before the join. Open **Server Manager → Tools → DNS**, then **Forward Lookup Zones → ad.dragon.internal**. Right-click the zone → **New Host (A or AAAA)**. Name `rh01`, address `192.168.1.31`, tick **Create associated pointer (PTR) record**, then **Add Host**.

Back in **Active Directory Users and Computers**:

1. Right-click `ad.dragon.internal` → **New → Organizational Unit**. Name it `Lab`.
2. Right-click `Lab` → **New → Organizational Unit**. Name it `RHEL`.
3. Inside `RHEL`, create two more organizational units: `Users` and `Groups`.

In `Groups`, right-click → **New → Group** for each row below. Set **Group scope** to **Global** and **Group type** to **Security**. The pre-Windows 2000 name stays the same as the group name.

| Group name | Who it is for |
|---|---|
| `SG-RHEL-L1` | `systemctl start`, `stop`, `restart`, `reload`, and `status` |
| `SG-RHEL-L2` | Everything in L1, plus `dnf install`, `remove`, `update`, `check-update`, and `firewall-cmd` |
| `SG-RHEL-L3` | Everything in L1 and L2, plus SELinux: `semanage`, `setsebool`, `restorecon`, `getsebool`, and `sestatus` |

In `Users`, right-click → **New → User** once for each group. Set the **User logon name**, set a password, and clear **User must change password at next logon**. On this domain the accounts are `jmatthers`, `jbloggs`, and `lbirch`.

Put one user in one group. Right-click the user → **Add to a group**. `jmatthers` is in `SG-RHEL-L1`, `jbloggs` is in `SG-RHEL-L2`, and `lbirch` is in `SG-RHEL-L3`.

The finished groups in the `Users` container:

![SG-RHEL-L1, SG-RHEL-L2, and SG-RHEL-L3 in the Users container](images/aduc-users-and-groups.png)

Membership on each group:

![jmatthers in SG-RHEL-L1, jbloggs in SG-RHEL-L2, lbirch in SG-RHEL-L3](images/sg-rhel-members.png)

Leave those three users out of Domain Admins, Enterprise Admins, Administrators, and Schema Admins. The domain Administrator account stays the break-glass account for Windows. It does not go in these groups.

## 2. Join the domain

On `rh01`:

```bash
sudo dnf install -y realmd sssd sssd-tools adcli oddjob oddjob-mkhomedir \
  samba-common-tools krb5-workstation chrony
printf 'server 192.168.1.30 iburst\n' | sudo tee /etc/chrony.d/dc.conf
sudo systemctl enable --now chronyd
sudo chronyc makestep
```

If `dnf` reports no enabled repositories, mount the RHEL DVD that is still attached:

```bash
sudo mkdir -p /mnt/rhel
sudo mount /dev/sr0 /mnt/rhel
sudo tee /etc/yum.repos.d/rhel-dvd.repo >/dev/null <<'EOF'
[BaseOS]
name=RHEL BaseOS
baseurl=file:///mnt/rhel/BaseOS
enabled=1
gpgcheck=0

[AppStream]
name=RHEL AppStream
baseurl=file:///mnt/rhel/AppStream
enabled=1
gpgcheck=0
EOF
sudo dnf clean all
```

Run the `dnf install` again, then check the directory before you join:

```bash
dig @192.168.1.30 dc01.ad.dragon.internal
dig @192.168.1.30 rh01.ad.dragon.internal
dig @192.168.1.30 _ldap._tcp.dc._msdcs.ad.dragon.internal SRV
dig @192.168.1.30 _kerberos._tcp.ad.dragon.internal SRV
sudo realm discover ad.dragon.internal
```

The first command returns `192.168.1.30`. Both SRV queries return `dc01.ad.dragon.internal`. `realm discover` shows realm `AD.DRAGON.INTERNAL` and type `kerberos`. The clock from `chronyc tracking` wants to be within a couple of seconds of the domain controller.

```bash
sudo realm join ad.dragon.internal -U Administrator --membership-software=adcli
realm list
id 'Administrator@ad.dragon.internal'
```

Use the domain Administrator password. `realm list` shows `configured: kerberos-member` and `login-formats: %U@ad.dragon.internal`. `id` shows a uid and `domain admins@ad.dragon.internal`. In **Active Directory Users and Computers**, the computer is `RH01` under **Computers**.

## 3. Allow those groups to log in

On `rh01`:

```bash
sudo sss_cache -E
getent group 'sg-rhel-l1@ad.dragon.internal' \
  'sg-rhel-l2@ad.dragon.internal' \
  'sg-rhel-l3@ad.dragon.internal'
sudo realm permit --groups \
  'sg-rhel-l1@ad.dragon.internal' \
  'sg-rhel-l2@ad.dragon.internal' \
  'sg-rhel-l3@ad.dragon.internal'
```

`getent` has to print all three groups before `realm permit`. After that, `realm list` shows `login-policy: allow-permitted-logins`. Domain Administrator can no longer SSH here. `lcladmin` still can.

If `getent` prints a different group string, use that exact string in the sudo file and in `realm permit`.

## 4. Command rules

```bash
sudo visudo -f /etc/sudoers.d/ad-tiers
```

```text
Defaults logfile=/var/log/sudo.log

# Level 1: Service lifecycle management
# NOEXEC prevents shell escapes through pagers (systemctl status -> less -> !bash)
Cmnd_Alias LVL1_CMDS = \
    /usr/bin/systemctl start *, \
    /usr/bin/systemctl stop *, \
    /usr/bin/systemctl restart *, \
    /usr/bin/systemctl reload *, \
    NOEXEC: /usr/bin/systemctl status *

# Level 2: Software packages and host firewall
Cmnd_Alias LVL2_CMDS = \
    /usr/bin/dnf install *, \
    /usr/bin/dnf remove *, \
    /usr/bin/dnf update *, \
    /usr/bin/dnf check-update, \
    /usr/bin/firewall-cmd *

# Level 3: SELinux management
Cmnd_Alias LVL3_CMDS = \
    /usr/sbin/semanage *, \
    /usr/sbin/setsebool *, \
    /usr/sbin/restorecon *, \
    /usr/sbin/getsebool *, \
    /usr/sbin/sestatus

# SSSD lowercases SG-RHEL-L1 to sg-rhel-l1@ad.dragon.internal
%sg-rhel-l1@ad.dragon.internal ALL=(root) LVL1_CMDS
%sg-rhel-l2@ad.dragon.internal ALL=(root) LVL1_CMDS, LVL2_CMDS
%sg-rhel-l3@ad.dragon.internal ALL=(root) LVL1_CMDS, LVL2_CMDS, LVL3_CMDS
```

`visudo` checks the file before it saves. Use the group string `getent` printed. SSSD lowercases `SG-RHEL-L1` to `sg-rhel-l1@ad.dragon.internal`.

L1 can start, stop, restart, reload, and query units. `NOEXEC` on `systemctl status` blocks the pager escape into a shell. L2 can also install, remove, and update packages, and can run `firewall-cmd`. L3 can also change SELinux booleans, ports, and file contexts. None of the three groups gets `sudo -i`.

Package scriptlets from `dnf install` and `dnf update` run as root, so an L2 login can change the installed system.

## 5. SSH to the RHEL virtual machine

From a laptop, use the address. `rh01.ad.dragon.internal` resolves on the domain controller, and it does not resolve through the Beryl or IdM. The old DHCP address `192.168.1.101` is gone. Turn Kerberos login off so the client asks for a password:

```bash
ssh -o GSSAPIAuthentication=no lcladmin@192.168.1.31
```

That password is the local install password.

A domain login has an `@` in the name, so pass it with `-l`. `jmatthers` is L1, `jbloggs` is L2, and `lbirch` is L3:

```bash
ssh -o GSSAPIAuthentication=no -l 'jmatthers@ad.dragon.internal' 192.168.1.31
```

That password is the Active Directory password. Accept the host-key prompt with `yes`.

If a domain password is correct and SSH still says `Permission denied`, the account is missing from the group `realm permit` allows. Log in as `lcladmin` and run `getent group` again. Use a new SSH session after you change group membership.

## 6. Prove each level

Run these as the user in that group. `sudo -l` is the summary.

| Group | Account | This succeeds | This is refused |
|---|---|---|---|
| `SG-RHEL-L1` | `jmatthers` | `sudo systemctl status sshd` and `sudo systemctl restart sshd` | `sudo dnf check-update`, `sudo firewall-cmd --list-all`, `sudo sestatus`, `sudo -i` |
| `SG-RHEL-L2` | `jbloggs` | `sudo dnf check-update` and `sudo firewall-cmd --list-all` | `sudo sestatus`, `sudo semanage port -l`, `sudo -i` |
| `SG-RHEL-L3` | `lbirch` | `sudo sestatus` and `sudo getsebool -a` | `sudo -i`, `sudo visudo`, `sudo bash` |

Other commands an L1 login cannot run with sudo: `sudo journalctl`, `sudo reboot`, `sudo systemctl edit sshd`, `sudo systemctl daemon-reload`.

Other commands an L2 login cannot run with sudo: `sudo useradd appuser`, `sudo passwd root`, `sudo visudo`, `sudo vi /etc/ssh/sshd_config`, `sudo cat /etc/shadow`, `sudo reboot`.

A refused command ends with `is not allowed to execute`. The same command without `sudo` fails for a different reason: the login is not root.

# RHEL admin tiers from Active Directory

The domain controller is already running. [guide.md](./guide.md) creates `SG-RHEL-L1`, `SG-RHEL-L2`, and `SG-RHEL-L3` on that forest, joins a RHEL host that is already running, and applies the sudo rules.

The domain controller is a new forest, `ad.dragon.internal`. IdM keeps `dragon.internal`. These two virtual machines use the domain controller for DNS. The rest of the lab stays on IdM.

| Group | What that person can run with sudo |
|---|---|
| `SG-RHEL-L1` | `systemctl start`, `stop`, `restart`, `reload`, and `status` |
| `SG-RHEL-L2` | Everything in L1, plus `dnf install`, `remove`, `update`, `check-update`, and `firewall-cmd` |
| `SG-RHEL-L3` | Everything in L1 and L2, plus `semanage`, `setsebool`, `restorecon`, `getsebool`, and `sestatus` |

SSSD shows those groups as `sg-rhel-l1@ad.dragon.internal`, `sg-rhel-l2@ad.dragon.internal`, and `sg-rhel-l3@ad.dragon.internal`. The sudo rules have to use that form.

Put one person in one group. Leave all three out of Domain Admins, Enterprise Admins, Administrators, and Schema Admins. Keep a local user on the RHEL virtual machine so you can still log in if the domain is down.

Do not put passwords in git.

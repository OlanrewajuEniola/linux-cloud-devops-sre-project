
# Linux Permissions, Ownership and User Management

## Objective

Configure and troubleshoot secure file access in a multi-user Linux environment while applying the principle of least privilege.

## Lab Environment

- Ubuntu 24.04
- Docker Desktop
- VS Code
- Bash shell
- Git and GitHub

An isolated Ubuntu container was used to practise native Linux permissions without affecting the Windows host filesystem.

## 1. File Permissions

Created a practice directory and log file:

```bash
mkdir /permissions-lab
cd /permissions-lab
touch server.log
echo "ERROR: Database connection failed" > server.log
ls -la
```

Changed the file permissions from 644 to 600:

```bash
chmod 600 server.log
```

This restricted read and write access to the file owner.

## 2. User Management

Created a standard Linux user and tested file access:

```bash
useradd -m devops
su devops
whoami
cat /permissions-lab/server.log
```

The user received a Permission denied error because the file was owned by root and its permissions were set to 600.

## 3. Troubleshooting and Ownership

Investigated the issue using:

```bash
whoami
pwd
ls -la
```

Returned to the root account and changed file ownership:

```bash
chown devops server.log
```

Verified that the devops user could read and append content without changing the existing permissions.

## 4. Group Management

Created a shared group and another user:

```bash
groupadd engineers
useradd engineer2
```

Added both users to the supplementary group:

```bash
usermod -aG engineers devops
usermod -aG engineers engineer2
```

Verified group membership:

```bash
grep engineers /etc/group
```

Changed the file's group ownership and permissions:

```bash
chown :engineers server.log
chmod 660 server.log
```

## 5. Security Verification

Tested read and write access using three different user accounts.

| User | Role | Read | Write |
|------|------|------|-------|
| devops | File owner | Allowed | Allowed |
| engineer2 | Group member | Allowed | Allowed |
| tester | Unauthorised user | Denied | Denied |

Final file permissions:

```text
-rw-rw---- devops engineers server.log
```

Confirmed that the tester account was denied access to the file using its absolute path.

## 6. Troubleshooting Lessons

- Verify the current user before investigating permissions.
- Check the working directory and filename.
- Understand the difference between absolute and relative paths.
- Distinguish Permission denied from No such file or directory.
- Use chown to change ownership and chmod to change permissions.
- Use usermod -aG to preserve existing supplementary group memberships.
- Avoid unnecessary permission changes.
- Verify both authorised and unauthorised access.

## Conclusion

Successfully configured and tested secure file access using Linux permissions, ownership and group management.

This practical lab strengthened my Linux administration, troubleshooting, access control and security skills relevant to DevOps and cloud engineering.


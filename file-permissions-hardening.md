# Linux File Permissions Hardening

## Objective
Review and modify Linux file and directory permissions to ensure proper authorization and reduce security risks.

## Environment
- Operating System: Linux
- Focus Area: File and directory permissions
- Security Principle: Least privilege

## Step 1: Review Existing Permissions
The following command was used to inspect current file and directory permissions:

```bash
ls -la projects/
```

This command lists all files, directories, and hidden files along with their permission strings.

## Understanding Permission Strings
The 10-character permission string represents:

- File type (file or directory)
- User permissions (read, write, execute)
- Group permissions (read, write, execute)
- Other permissions (read, write, execute)

### Example
```txt
-rw-rw-r--
```

This indicates:
- Regular file
- Read/write access for user and group
- Read-only access for others

## Step 2: Removing Write Access from Others
To prevent unauthorized modification, write permissions were removed from other users:

```bash
chmod o-w project_k.txt
```

Permissions were verified using:
```bash
ls -la
```

## Step 3: Securing Hidden Files
For archived files, write permissions were removed while maintaining read access for authorized users:

```bash
chmod u-w,g-w,g+r .project_x.txt
```

## Step 4: Restricting Directory Access
To restrict directory access to authorized users only:

```bash
chmod g-x drafts/
```

This removed execute permissions from the group, preventing unauthorized directory access.

## Security Impact
- Reduced risk of unauthorized file modification
- Enforced least-privilege access
- Improved system security posture

## Conclusion
Regularly auditing and modifying Linux file permissions is critical for protecting system resources and preventing misuse.

# What is SFTP, how does it differ from FTP, and how do you secure file transfers?

## Interview-ready answer

SSH File Transfer Protocol (SFTP) transfers files over an encrypted Secure Shell (SSH) connection and can verify the server's identity. Plain File Transfer Protocol (FTP) does not protect credentials or files in transit. For a vendor's nightly payroll export, I'd use a dedicated SFTP identity with access only to its drop folder, verify the server's host key, and restrict access to the stored file after download. Encryption in transit helps during transfer, but it doesn't protect copies after they land. SFTP also adds key and account maintenance.

## Detailed explanation

Suppose a pipeline expects one payroll file each morning:

1. **Verify the server.** Get the server's host key or fingerprint through a trusted channel and configure the client to reject an unexpected change. That check helps ensure the client is connecting to the agreed server before it sends credentials or accepts files.
2. **Authenticate the pipeline.** Use a dedicated account and keep its private key or password in an approved secrets store. Grant only the actions and directories the job needs. Rotate credentials, and never log them or put them in command-line arguments.
3. **Confirm the file is ready.** Agree on a completion signal, such as the vendor renaming a temporary file after the upload finishes. Validate the delivered file and compare it against the expected delivery list before publishing the day's data.
4. **Protect stored copies.** Encrypt staging and archive storage, restrict who can read it, and delete files according to the retention policy. If files must stay unreadable to intermediate systems, consider separate file-level encryption under an approved key-management process.

FTP over Transport Layer Security (FTPS) is FTP secured with TLS, not SFTP. The two use different protocols, so confirm what both parties support. A valid encrypted connection also doesn't prove that a file is complete or contains the expected records.

**Key takeaway:** SFTP protects the trip. Verify both ends, then protect the file wherever it lands.

## Further reading

- [OpenBSD: `sftp` manual](https://man.openbsd.org/sftp) — describes file transfer over SSH and client options.
- [Managing secrets](../automation/secrets-management.md) — explains how automation can obtain credentials at runtime.

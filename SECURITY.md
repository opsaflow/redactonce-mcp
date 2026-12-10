# Security

Thank you for helping keep RedactOnce and its users safe.

## Reporting a vulnerability

Email **support@redactonce.com** with "Security" in the subject. Please include:

- what you found and where: the release version and platform, or the page or
  API endpoint;
- the steps to reproduce it, and what an attacker could do with it;
- how to reach you, and whether you would like to be credited.

Please don't open a public GitHub issue for a security problem, and don't
include real personal data or customer documents in your report: use made-up
files. Give us a reasonable chance to fix the problem before you disclose it.

We will acknowledge your report within 7 days and keep you informed while we
work on it.

## Scope

- The RedactOnce MCP server release files in this repository.
- The sign-in and billing endpoints it uses on redactonce.com.

Only test against your own account and your own files. Don't access other
people's data, disrupt the service, or run automated scans that put load on
it.

## What the MCP server is designed to protect

The server reads and redacts PDFs on your own computer. Its tool results
contain only file paths you supplied, categories, counts, page numbers, random
IDs, list names and counts, check results and fixed error codes, never
document text or list values. Lists are encrypted on disk with a key in the
system keychain. Only sign-in, page and file counts and a random retry key are
sent to RedactOnce. A report showing any of this to be untrue is in scope.

The server can't stop other tools your agent has from reading your files, and
anything typed into the chat goes to your AI provider. Those are documented
limits, not vulnerabilities in the server.

# Security policy

Content releases are treated as untrusted input until their package manifests,
member hashes, schema identity, provenance, and signatures have been validated.

Do not place executable helpers, PowerShell scripts, shell commands, private
keys, credentials, or host-specific scan output in this repository. A content
package must not cause the RI or editor to execute anything merely because it is
present in the archive.

Report suspected tampering, malicious content, credential exposure, or archive
traversal issues privately to the repository owner before public disclosure.

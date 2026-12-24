# Security

ClipVault stores clipboard history locally in
`~/Library/Application Support/ClipVault/` and makes no network
requests. The only outbound action is the "Check for updates" button
in Settings, which opens the GitHub Releases page in your browser.

Items marked concealed, transient or auto-generated
(`org.nspasteboard.*` types, set by password managers) are never
recorded. You can also pause recording (⌘⇧P), exclude specific apps,
or clear the history at any time. Deleting the folder above removes
everything.

Accessibility permission is optional and is used only to send ⌘V to
the previously active app after you pick an item.

To report a security issue, please use GitHub's private vulnerability
reporting for this repository rather than a public issue.

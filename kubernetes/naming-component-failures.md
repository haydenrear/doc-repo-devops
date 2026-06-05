# Kubernetes naming reminder

When creating Kubernetes components, keep component names at or below **63 characters**.

Kubernetes name constraints can block a rollout before anything is created, depending on the resource type.

Some resources use longer DNS-subdomain rules, while others (notably Service and other RFC 1123/RFC 1035 label-style fields) are limited to 63 characters.

Because names are often assembled through Helm/Operators/templates, enforce **63 characters globally** to avoid create-time API errors.

Use this rule as part of all naming reviews:

- Prefer concise, explicit names.
- Include only information needed for uniqueness and discoverability.
- If a generated name exceeds 63 characters, shorten it by using abbreviations and dropping low-value segments.
- Treat this as a hard requirement in code reviews and PR checklists.

Enforcement note: validate component name lengths before merge whenever possible.

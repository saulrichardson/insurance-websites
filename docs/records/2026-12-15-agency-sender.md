# Agency email sender

The [October domain migration](2026-10-18-website-brand-domain-migration.md)
left transactional email on the former insurance domain. Use one agency name
and sender for producer setup and internal lead notifications.

- Send through the existing Resend account as `Tracy's Insurance <hello@tracysinsurance.com>`.
  Preserve each lead's reply address and the configured internal recipients.
- Google Workspace receives replies to the agency mailbox. Root MX, Google
  DKIM, SPF and DMARC remain in place. The additional Resend records are
  confined to `resend._domainkey`, `send` and `rsend`. Receiving through Resend,
  click tracking and open tracking remain disabled.
- Keep the old domain and its redirects for existing links. The Vercel project
  still uses its original internal name. The configured production sender
  lives in `LEADS_FROM_EMAIL`.

Resend verified the sending domain and reported delivery of an authorized
setup message. The website notification builders were checked with a mock
transport. No live lead submission was needed. For a sender change, verify the
domain first, update the production variable and redeploy the current source.
Check the canonical and local sites, contact links and legacy redirects.

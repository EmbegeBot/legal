# Privacy Policy for Embege

**Last Updated:** November 27, 2026

This Privacy Policy explains how **Embege** ("we", "our", or "the Bot") handles, processes, and protects your information when added to a Discord server or interacted with by users.

By inviting or using Embege, you agree to the collection and handling of data as described in this policy, in full accordance with the [Discord Developer Policy](https://discord.com/developers/docs/policies-and-agreements/developer-policy) and [Discord Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service).

---

## 1. Information We Collect

Embege collects only the minimal data required to execute its core operations:

### A. Guild & User Configuration Data (Stored Data)
- **Guild IDs:** To persist server-level settings (e.g., custom prefix, 24/7 mode toggle, dedicated setup channel IDs).
- **User IDs:** To manage user playlist favorites, command permissions, and Top.gg voting streak / perk tiers.
- **Channel & Role IDs:** To identify configured logging channels, dedicated request channels, and authorized DJ roles.

### B. Transient / Gateway Data (In-Memory Only, Not Stored)
- **Voice State Information:** Ephemeral voice channel memberships (channel IDs, mute/deafen states) to facilitate audio playback and ensure users are connected to the correct voice channels. This data resides strictly in volatile memory and is never written to disk or databases.
- **Message Content:** Message text is inspected strictly and exclusively within designated setup controller channels (e.g., `#embege-request`) to parse requested song titles or URLs. Once parsed, the user's message is immediately deleted from Discord, and the query is discarded from memory upon queuing. **Message contents are never logged, never persisted to databases or disks, and never transmitted to external third parties.**
- **Guild Member Events:** Real-time member join and leave events are monitored ephemerally to update active server population statistics.

---

## 2. Information We Never Collect

- We do **NOT** monitor, read, or process message content outside of explicitly configured setup channels.
- We do **NOT** record, process, intercept, or store any voice audio streams transmitted in voice channels.
- We do **NOT** collect personal identifiers such as real names, email addresses (except when voluntarily provided for support inquiries), phone numbers, IP addresses, or financial/payment credentials.
- We do **NOT** use any message content or user data to train machine learning or artificial intelligence models.

---

## 3. How We Use Collected Data

Collected data is used solely to:
1. Provide uninterrupted high-fidelity audio playback and playlist management.
2. Maintain guild-specific settings across bot restarts.
3. Track Top.gg vote streaks and award corresponding utility perks.
4. Prevent abuse, spam, or denial-of-service attempts against the bot.

We never sell, rent, lease, or monetize user data to advertisers, data brokers, or third parties.

---

## 4. Data Storage and Security

- **Database Storage:** Persistent guild configurations and user statistics are securely stored in an encrypted cloud database (Turso / LibSQL).
- **Security at Rest & Transit:** All database interactions and Discord Gateway communications are encrypted using standard TLS/HTTPS protocols.
- **Retention Period:** Configuration data is retained only for as long as the bot remains in the respective server or while a user maintains active playlists. If the bot is removed from a guild, server configuration entries may be purged upon routine database cleanup.

---

## 5. User Rights & Data Deletion

You retain full ownership and control over your data:

- **Opt-Out:** Server administrators may disable the dedicated setup channel or remove the bot at any time to halt all data interaction.
- **Data Deletion Requests:** Users can request the immediate and complete deletion of their stored data (playlists, voter streaks, guild configurations) by:
  - Contacting the developer directly on Discord: `@jcvy`
  - Sending an email to: `kydohoister@gmail.com`
  - Joining our official community/support server accessible via the `/info` command.

All verified data deletion requests are processed and purged within 14 business days.

---

## 6. Updates to This Policy

We reserve the right to revise this Privacy Policy to reflect technical updates or Discord policy changes. Material changes will be published directly to this document with an updated revision date.

---

## 7. Contact Us

If you have questions, concerns, or requests regarding this Privacy Policy:
- **Developer:** Kydo Hoister
- **Email:** `kydohoister@gmail.com`
- **Support & Community:** https://discord.gg/EvG7zP43MF
- **GitHub:** [https://github.com/EmbegeBot](https://github.com/EmbegeBot)

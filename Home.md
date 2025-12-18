This wiki is used to follow various MailBox developments.

  * When you are looking for extended documentation, the visit the [MailBox Overview](https://metacpan.org/dist/Mail-Box/view/lib/Mail/Box-Overview.pod) pages.
  * Browsing the documentation can best be done via the [Online Documentation](https://perl.overmeer.net/mailbox/).

# Version 3 --> version 4

Some parts of the "2025 mid-life upgrade" (see section below) are backwards compatibility breaking. For this, the major numbers of the involved modules will change from 3 to 4. There will still be some maintenance releases for the '3' version of the interface, but new developments will happen in 4.

**Involved distributions:** HTML-FromMail, Mail-Box, Mail-Box-IMAP4, Mail-Box-POP3, Mail-Box-Parser-C, Mail-Message, Mail-Transport, Object-Realize-Later, and User-Identity; all of these get a dual life on git branch `maint3` (major 3 releases) and `master` (for 4+).

The following compatibility breaking changes were made to these modules:
  * [[Change error handling|LR4]] to use Log::Report: clean exception framework.  **Read this page**
  * Cleanup of all errors, warnings, etc texts to be more consistent
  * Removal of SpamAssassin coupling: did not support SA 4 and newer anyway 

# 2025 mid-life upgrade

2025 MailBox mid-life upgrade, supported by [the NLnet Foundation](https://nlnet.nl) and [Simplelists.com](https://simplelists.com)

  * Milestone 1: [[Verify implementation|NLnet-M1-Progress]] with current RFCs (completed)
  * Milestone 2: Change Logging Infrastructure (see section above)
  * Milestone 3: [[Code modernization|NLnet-M3-progress]]
  * Milestone 4: [[Benchmarking|NLnet-M4-progress]]
  * Milestone 5: [[Documentation Website|NLnet-M4-docs]]
  * Milestone 6: Security Audit (expected February 2026)

[[TODO]]
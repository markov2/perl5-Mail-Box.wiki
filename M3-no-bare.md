# Remove support for barefile-handles

Since Perl 5.36.7, core Perl commands do not support bare file-handles anymore by default.  Backwards compatibility can only be restored via
```perl
use feature 'bareword_filehandles';
```

Bareword file-handles have an extremely good alternative in file handle objects (like C<IO::File> and C<IO::Dir>) since the beginning of this century, so it's time to ditch them for good in MailBox.  Removed are
  1. own internal use of bareword file-handles
  2. own internal use of bareword directory handles (opendir)
  3. remove support for library users passing GLOBs
  4. meanwhile, check that a 3-arg open is used everywhere

Remove use and support for bareword filehandles (changes for 1, 3, and 4):
  * [[patch Mail-Box-IMAP4|https://github.com/markov2/perl5-Mail-Box-IMAP4/commit/07705a700103edd7f9e0c3c40c5e41f99038ad20]]
  * [[patch Mail-Box-IMAP4|https://github.com/markov2/perl5-Mail-Box-IMAP4/commit/985feff1c1483258c556b6639395c70616c12a1f]] (2)
  * [[patch Mail-Box|https://github.com/markov2/perl5-Mail-Box/commit/488ff976ec4b0c882e53c84239f2dcc7a636b28b]]
  * [[patch Mail-Message|https://github.com/markov2/perl5-Mail-Message/commit/6b1ceb46593796137258fcf9d44e9efe8f7fe9a4]]
  * [[patch Mail-Message|https://github.com/markov2/perl5-Mail-Message/commit/4a31f72aa2b8ecf2f7bf1141e78b4175097980eb]] (2)
  * [[patch Mail-Transport|https://github.com/markov2/perl5-Mail-Transport/commit/9e651db564690df368803a177ee9103c6b1338bb]]

Remove the use of bareword directory handles (changes for 2)
  * [[patch Mail-Box|https://github.com/markov2/perl5-Mail-Box/commit/748a9d0fff498c76a74eebf99f04a7f24efd502f]]
  * [[patch Mail-Box|https://github.com/markov2/perl5-Mail-Box/commit/7748721d9fbe854b7afd11cf717f8c0a580f8fcc]] (2)

# Documentation website

This project triggered major generic changes, which will improve the output of all of the manuals produced with [OODoc framework](https://metacpan.org/dist/OODoc), which are at least [all MARKOV's modules listed on CPAN](https://metacpan.org/author/MARKOV) and [Open Console](https://github.com/Skrodon/); MailBox is not his only large project.

Documentation has improved in many ways:
1. the MailBox documentation has been reread/reworked on many places, to remove legacy constructs and outdated information.
2. the OODoc syntax has improved: less work for manual authors, better consistency checks
3. the whole release process of Perl modules, which does manual page generation, has been changed.  OODoc (especially its command
`oodist`) plays an important role in this.  Compare an example of the [old module release configuration](https://github.com/markov2/perl5-Mail-Message/blob/v3.013/Makefile.PL) with the [new configuration](https://github.com/markov2/perl5-Mail-Message/blob/master/Makefile.PL)
4. the documentation tree (all texts extracted from the code) can now be exported as such (as a JSON structure) [structure](https://metacpan.org/pod/OODoc::Export#the-Tree)
5. a brand new client-side implementation of documentation was built on the new export tree. It can be found [on github](https://github.com/TuT597/Perl-Docs)

Compare the various transformations of the written documentation.  Example `$msg->clone`
* [example source](https://github.com/markov2/perl5-Mail-Message/blob/v4.01/lib/Mail/Message.pm#L175)
* the HTML version of the POD (Perl's simple documentation system) as [produced by metacpan](https://metacpan.org/pod/Mail::Message#Constructors)
* the HTML produced by the [old OODoc templates](https://perl.overmeer.net/mailbox/html/Mail_Message/); click on "methods grouped" on the right, click on "Constructors/clone".
* the HTML produced by the [new OODoc client](https://perl.overmeer.net/mail-box/html4/); scroll+click to Mail::Message on the left, then "clone" on the right (work in progress)

## OODoc

All MARKOV's Perl modules are released and documented using OODoc.  About one man-month was spend to modernize the production process. The whole configuration system and central script `oodist` has been restructured.

Git reports the following size of changes from OODoc v2.01 upto v3.02:
```
 88 files changed, 4573 insertions(+), 2582 deletions(-)
```

To demonstrate the usefulness of the release tool, this is the size of the sources to be created: (output of `linecount-perl`)
```
files: 35
total: 11558         lines in release
documentation: 4657  lines of POD
code: 4881           lines of Perl code
comment: 327
blank: 2915
```
And this is the size of the release:
```
files: 62
total: 17725
documentation: 10414
code: 5010
comment: 505
blank: 6160
```
Especially the documentation is inflated, because of the automatic inheritance additions.  The added texts are useful for the library user, but would require tedious manual documentation replication when not supported by OODoc.

Where the docs are inflated, the pm files are stripped from the docs, so much smaller.  Code comments stay in, user docs get out.  Using `wc`
```
# lines   bytes       (25 files)
  10278   275802      total development pm-files size
   6095   151690      total installed pm-file size
#  -40%     -45%      reduced size
```
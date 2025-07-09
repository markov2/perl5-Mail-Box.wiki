# Defined-or '//'

You shall be careful with Perl's idea about booleans.  Real bools to not exist, but every value also has a true or false attached to it.

For completeness, here the table
```
undef      false     undefined / uninitialized
""         false     empty string
0          false     zero, nothing
@x         false     when empty
"0"        false(!)  the string zero
0.0        false     float 0, dangerous wrt rounding errors
```

A common sloppiness is a sleeping bug:
```perl
$filename or die "No filename given.\n";
```
This usually works, but produces an error when the filename is "0".  So, the correct code would be
```
defined $filename or die "No filename given.\n";
```

More difficult is this case, with a common way to express fallback values:
```perl
my $pay = $action_price || $normal_price || die "No price";
```
Is a price of '0' ever acceptable?  It will not be picked-up.  So, you may need to write:
```perl
my $pay = defined $action_price ? $action_price : defined $normal_price ? $normal_price : die;
```
Perl 5.10 introduced "//", the defined-or.  In this case, only an undefined value is considered false:
```perl
my $pay = $action_price // $normal_price // die "No price";
```

## Patches
  * [[patch Mail-Message|https://github.com/markov2/perl5-Mail-Message/commit/776ee00ceab3f6390d1b17f7b9835d04801a913d]]
  * [[patch Mail-Box|https://github.com/markov2/perl5-Mail-Box/commit/067d9b74c60e1407a1c8b5a9c0632f3ea5b9b49a]]
  * [[patch Mail-Transport|https://github.com/markov2/perl5-Mail-Transport/commit/6045d6e9153d6ce7af013567b63dcde487b29e36]]
  * [[patch Mail-Box-IMAP4|https://github.com/markov2/perl5-Mail-Box-IMAP4/commit/9b5ba77a80dd8f4aff96e47b919580d7c4702749]]

## Exists

Meanwhile, 4 places where fixed where boolean parameters were not correctly processed.  The following accepts only non-undef versions of false as boolean:
```perl
my $take = defined $args{take} ? $args{take} : 1;
```
Corrected into:
```perl
my $take = exists $args{take} ? $args{take} : 1;
```
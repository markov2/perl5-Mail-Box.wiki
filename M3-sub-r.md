# Substitute attribute 'r'

The 'r' attribute to substitute got introduced in 5.12, and simplifies some code beautifully; it does not modify the left-hand value of the <tt>=~</tt> but returns the result.
```perl
my $a = func();  $a =~ s/x/y/;            my $a = func() =~ s/x/y/r;
(my $a = $b) =~ s/x/y/;                   my $a = $b =~ s/x/y/r;
```
The latter reads better: was "first copy the source then modify", becomes "modify the source, and store the result".

  * [[patch Mail-Box|https://github.com/markov2/perl5-Mail-Box/commit/313f7ab58f0f57ae3524a01515bad63c9c8d5a17]]
  * [[patch Mail-Message|https://github.com/markov2/perl5-Mail-Message/commit/fd7319daffa8d3a3dfd6b0e8d566451714a1e3d6]]
  * Mail::Transport::eol()?  benchmarken!!
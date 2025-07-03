# Code practice

Since the code was written in 1999-2005, my preferences for coding style has changed a bit.  All patches made, for any reason, may contain some generic cleanups as well.  Changes you will often see are:

  * unfolding: my old convention was strictly shorter than 80 character lines.  No-one has such a narrow screen anymore.  When it improves the readability, lines get unfolded up to 132 character wide lines.
  * my original editor did not use syntax highlighting.  To separate documentation and code better visually, I used <tt>#-------</tt> lines. Now it is felt as too much.  Only separates sections and chapters.  Also, many blank lines around documentation tags (lines with a leading <tt>=</tt>) are removed because the Perl parser does not require them anymore.
  * <tt>do_something() unless $condition</tt> will be used when the condition is nearly always false.  In most cases, however, <tt>$condition or do_something()</tt> is used.
  * <tt>do_something() foreach @list</tt> becomes <tt>do_something() for @list</tt>
  * <tt>map { simple() } @list</tt> becomes <tt>map simple(), @list</tt>
  * <tt>grep { simple() } @list</tt> becomes <tt>grep simple(), @list</tt>
  * change multi-line <tt>... ? ... : ...</tt> style.
  * for indentation, characters on the next line always start on position 4.
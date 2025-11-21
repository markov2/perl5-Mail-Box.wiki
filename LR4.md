# Convert to Log::Report in the 4.* releases

## Situation in MailBox 0 till 3 (upto 2025)

MailBox development started in 1999, when there were much fewer modules than 26 years later.  Features which were missing from the Perl language had to be solved in your own modules: there was no generic approach.  Although Perl had `die`, `warn`, `Carp`, and `eval`, that is pretty limited for larger applications and libraries.  So, MailBox had to implement some extra's.

MailBox is mainly object oriented.  All objects share the base-class `Mail::Reporter`.  One of the tasks for `Mail::Reporter` is to organizer additional error handling and logging.

## Log::Report

In 2007, I started with `Log::Report`.  That module is a very potent exception framework.  It can easily connect to many logging frameworks, and also mimic classic Perl features.  However, introducing this framework into MailBox is a serious effort: Mailbox can produce more than 500 which need to be rewritten.  This seriously breaks backwards compatibility.

Log::Report offers many nice features, like better error formatting, organizing the outgoing messages, syslog-like message levels like `info` and `alert`, and the possibility of translations (not [yet] needed for MailBox)

# Changes

By far the most important change is how errors are handled.  This is typical for the old (pre-4) code:
```perl
# Your code:
my $msg = Mail::Message->read(\*FILE);
defined $msg or die "Sorry, it failed";

# Somewhere in the library, it might say:
sub read
{    ...
     $self->log(ERROR => 'the message is corrupt');
     return undef;
}
```
With Log::Report, the code becomes:
```perl
# Your code
use Log::Report;   # provides a try()
my $msg = try { Mail::Message->read(\*FILE) };
if(my $exception = $@->wasFatal) { ... }

# In the MailBox library:
sub read
{    ...
     error 'the message was corrupt';
}
```
In many real-life situations, you will not need to handle the exception.

# What do you need to do?

## 1. In the 'main' package of your application, start Log::Report

```perl
use Log::Report mode => "NORMAL";
```
This `mode NORMAL` is the default.  However, the framework will produce more info (like stack traces) when you go to mode `VERBOSE` or `DEBUG`.  It's nice to couple this to a verbose flag as command-line switch.  My scripts start like this:
```perl
use Log::Report 'my-textdomain';  # indicator to which set of code this file belongs
use Getopt::Long  qw/GetOptions :config gnu_getopt bundling/;

GetOptions
   ...your options...
   'verbose|v+' => \(my $verbose = 0),  # -v = VERBOSE, -vv = ASSERT, -vvv = DEBUG
   or error "Stopped.";

# configure dispatchers towards your own logging framework.  By default to die/warn
dispatcher mode => $verbose, 'ALL';
```

## 2. Convert your calls to MailBox modules

Where you checked the success of a call to MailBox against `undef` or some true values, you can either remove that (problems will be handled higher-up in your call stack) or you need to get `try` in.

```
# old
if(my $message = Mail::Message->read($fh)) {  ...
my $message = Mail::Message->read($fh) or die;

# becomes (See Log::Report::Dispatcher::Try, which is the class of $@)
if(my $message = try { Mail::Message->read($fh) } ) { ... }
else { ... error might be in $@ ... }

# In most cases, however, your code get simpler:
my $message = Mail::Message->read($fh);  # errors get handled upstream
```
So: your program has to rethink how to handle errors produced inside MailBox.  It's very healthy to think about that ;-)

## 3. Create a dependency

Your code (the installation instructions for your application) need to

  * add installation of Log::Report (and its dependencies), f.i. any version 1.42 or higher
  * force installation of Mail::Box (or other of the above packages) with minimal version `4.0`
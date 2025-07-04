# Performance gain 2025-07-04

Simplelists (Andy) reported slow sending of huge mails (about 4s per email of 28MB)  Investigations let to the discovery of 4 problems.  After these changes, the following measurements were taken (exactly the same situation on the dedicated development server, only new Mail::Message and Mail::Transport modules).
```
  --- NEW CODE ---------------------------------- OLD CODE ----------------
  #1 start                                      #1 start
  #2 1.46316385269165 (compile ready)           #2 1.5429060459137
  #3 1.54551887512207                           #3 1.65893197059631
  #4 2.14026498794556                           #4 2.33393907546997
  #4b 13.1575739383698                          #4b 15.0188858509064
  #5 13.1780278682709                           #5 15.0381529331207
  multipart/mixed: Large email (28192149 bytes) multipart/mixed: Large email (28192151 bytes)
     multipart/alternative (19486 bytes)           multipart/alternative (19486 bytes)
        text/plain (185 bytes)                        text/plain (185 bytes)
        multipart/related (19093 bytes)               multipart/related (19093 bytes)
           text/html (791 bytes)                         text/html (791 bytes)
           image/png (18097 bytes)                       image/png (18097 bytes)
     image/jpeg (9793254 bytes)                    image/jpeg (9793255 bytes)
     image/jpeg (9478474 bytes)                    image/jpeg (9478475 bytes)
     image/jpeg (8894982 bytes)                    image/jpeg (8894982 bytes)
  #6 13.1810669898987                           #6 15.0631840229034
      <------------- here the 10 emails are sent ------------->
  #9 30.7746469974518                           #9 58.0839869976044
```
Output of bash <tt>time</tt>
```
  real 36.294s                                 real 63.842s
  user 20.314s                                 user 47.123s
  sys   1.703s                                 sys   2.917s
  wait 14.277s (real - user - sys)             wait 13.802s
```
The calculated "wait" says: waiting for external programs and network.  This time,
let it be spread equally over all components of the script, not only
the sending phase.

So... The preparation phase (upto #6) got a bit faster:
```
     new  = 13.18 (#6) - 1.46 (#2) = 11.72s
     old  = 15.06      - 1.54      = 13.52s
     gain = 1 - (new/old) = 11%  <----
```

The sending phase (10 emails of 18MB)
```
     new  = 30.77 (#9) - 13.18 (#6) = 17.59s (1.8s/email)
     old  = 58.08      - 15.06      = 43.02s
     gain = 1 - (new/old) = 59%   elapse time <----
```
Result: throughput (elapse) gain 144% (2.4x)

Taking into account that a large part of the elapse time is spend waiting for database, network and remote daemons, the resource use reduction is much, much higher.  Let's assume the wait is evenly spread over all parts of the program (it isn't, probably most during delivery).  It is only mildly affected some code changes.
```
     new wait percentage = 14.227 / 36.294 = 39% of elapse
     old wait percentage = 13.802 / 63.842 = 22% of elapse
```
Trying to subtract wait from the elapse to come to computation time per email:
```
     new = 17.59 - 39% = 10.72s compute
     old = 43.02 - 22% = 33.56s compute
```
Result: computation effort gain 213% (3,1x)

## Optimization 2025-07-04

Using negative-look-behind to replace an optional [[in this patch|https://github.com/markov2/perl5-Mail-Transport/commit/e0578673877e4baf45105977f07327dc7aa3f5fa]] lets this process end at #9=27.56.
```
    real  32.751s
    user  18.655s
    sys    0.886s
    wait  13.810s (real - user - sys)
    wait percentage 13.810 / 32.751 = 42%
```

New calculation for the sending phase improvement:
```
     new  = 27.56 (#9) - 12.03 (#6) = 15.53s (1.6s/email)
     old  = 58.08      - 15.06      = 43.02s
     gain = 1 - (new/old) = 64%  elapse time <----
```
New result: throughput (elapse) gain 177% (2.8x)

```
     new = 15.53 - 42% =  9.01s compute
     old = 43.02 - 22% = 33.56s compute
```
New result: computation effort gain 273% (3.7x)
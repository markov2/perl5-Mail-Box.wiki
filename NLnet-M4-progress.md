# Benchmarking

## 2025-06 Simplelists big mails

Various natural reasons for benchmarking, for instance when a process takes too long.  In this case, sending messages of 28MB took more than 4 seconds.  These investigations as result:
  * [[Slowness in Net::SMTP|M4-SMTP]]
  * [[Useless auto-detection of charset for binaries|M4-charset]]
  * [[Regexp optimization in charset detection|M4-charset-regex]]
  * [[Always new object for EOL|M4-EOL]]

The result of these changes were large: **3.7x performance gain!**
  * [[Calculation of performance gain|M4-andy-1]]

## 2025-07 Mail::Box::FastScalar
  * [[Benchmark best alternative|M4-fast-scalar]]
  * [[Specific in-memory parser|M4-parse-lines]]
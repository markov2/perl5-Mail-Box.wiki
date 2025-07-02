# Useless auto-detection of charset

https://github.com/markov2/perl5-Mail-Message/issues/21

This bug was found during benchmarking: charset detection was also triggered on binary attachments.  Binary attachments are often pretty large,so this consumed serious time.  In the example setup, (pre-sending) message preparation time for a 28MB message went down from 1.7 to 0.016 seconds (!)
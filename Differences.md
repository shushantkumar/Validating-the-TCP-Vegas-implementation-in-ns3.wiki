### Here are the differences we found by observing the ns-3 and linux code for TCP Vegas:
1. Vegas actually increases cwnd on every other-RTT,but to avoid the performance penalty imposed by increasing cwnd
   on every-other RTT during slow start, in linux stack they increase cwnd during every RTT,just like Reno.

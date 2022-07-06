## warp put --host=192.168.0.37:7480 --access-key=intel2022 --secret-key=intel2022 --obj.size 1MB --concurrent 120 --duration 10m --analyze.skip 1m  --noclear
### Bandwidth
> Operation: PUT
> * Average: 2003.67 MiB/s, 2101.00 obj/s
> Throughput, split into 107 x 5s:
>  * Fastest: 2039.7MiB/s, 2138.80 obj/s
>  * 50% Median: 2005.8MiB/s, 2103.22 obj/s
>  * Slowest: 1947.2MiB/s, 2041.75 obj/s
--------
> Operation: PUT
> * Average: 1942.71 MiB/s, 2037.08 obj/s
> Throughput, split into 107 x 5s:
>  * Fastest: 2037.4MiB/s, 2136.40 obj/s
>  * 50% Median: 1993.1MiB/s, 2089.89 obj/s
>  * Slowest: 1661.0MiB/s, 1741.67 obj/s
------------
> Operation: PUT
> * Average: 1998.66 MiB/s, 2095.74 obj/s
> Throughput, split into 107 x 5s:
>  * Fastest: 2036.9MiB/s, 2135.89 obj/s
>  * 50% Median: 2006.3MiB/s, 2103.74 obj/s
>  * Slowest: 1926.6MiB/s, 2020.19 obj/s
### mpstat
<pre>04:00:26 PM  CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
04:00:31 PM<font color="#859900">  all</font><font color="#268BD2"><b>    8.64</b></font><font color="#268BD2">    0.00</font><font color="#DC322F"><b>   81.96</b></font><font color="#268BD2">    0.00    0.00</font><font color="#268BD2"><b>    0.82</b></font><font color="#268BD2">    0.00    0.00    0.00</font><font color="#268BD2"><b>    8.58</b></font>
04:00:36 PM<font color="#859900">  all</font><font color="#268BD2"><b>    8.52</b></font><font color="#268BD2">    0.00</font><font color="#DC322F"><b>   79.50</b></font><font color="#268BD2">    0.00    0.00</font><font color="#268BD2"><b>    0.84</b></font><font color="#268BD2">    0.00    0.00    0.00</font><font color="#268BD2"><b>   11.13</b></font>
04:00:41 PM<font color="#859900">  all</font><font color="#268BD2"><b>    8.74</b></font><font color="#268BD2">    0.00</font><font color="#DC322F"><b>   81.35</b></font><font color="#268BD2">    0.00    0.00</font><font color="#268BD2"><b>    0.87</b></font><font color="#268BD2">    0.00    0.00    0.00</font><font color="#268BD2"><b>    9.03</b></font>
04:00:46 PM<font color="#859900">  all</font><font color="#268BD2"><b>    8.53</b></font><font color="#268BD2">    0.00</font><font color="#DC322F"><b>   80.25</b></font><font color="#268BD2">    0.00    0.00</font><font color="#268BD2"><b>    0.85</b></font><font color="#268BD2">    0.00    0.00    0.00</font><font color="#268BD2"><b>   10.38</b></font>
04:00:51 PM<font color="#859900">  all</font><font color="#268BD2"><b>    8.70</b></font><font color="#268BD2">    0.00</font><font color="#DC322F"><b>   79.22</b></font><font color="#268BD2">    0.00    0.00</font><font color="#268BD2"><b>    0.81</b></font><font color="#268BD2">    0.00    0.00    0.00</font><font color="#268BD2"><b>   11.26</b></font>
</pre>

## numactl --cpunodebind=0 radosgw -n client.radosgw.icelake-client-2-1
### Bandwidth
> Operation: PUT
> * Average: 2849.85 MiB/s, 2988.29 obj/s
> Throughput, split into 107 x 5s:
> * Fastest: 2954.3MiB/s, 3097.81 obj/s
> * 50% Median: 2842.5MiB/s, 2980.53 obj/s
> * Slowest: 2755.2MiB/s, 2889.02 obj/s
----------------------------------------
> Operation: PUT
> * Average: 2870.81 MiB/s, 3010.26 obj/s
> Throughput, split into 107 x 5s:
> * Fastest: 2920.9MiB/s, 3062.82 obj/s
> * 50% Median: 2866.6MiB/s, 3005.80 obj/s
> * Slowest: 2801.2MiB/s, 2937.29 obj/s
----------------------------------------
> Operation: PUT
> * Average: 2855.84 MiB/s, 2994.57 obj/s
>  Throughput, split into 107 x 5s:
> * Fastest: 2909.9MiB/s, 3051.21 obj/s
> * 50% Median: 2850.6MiB/s, 2989.07 obj/s
> * Slowest: 2799.7MiB/s, 2935.73 obj/s
### mpstat
07:08:53 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:08:58 PM    0   22.11    0.00   61.14    0.00    0.00    2.24    0.00    0.00    0.00   14.51

07:08:58 PM    1    0.46    0.00    0.29    0.00    0.00    0.68    0.00    0.00    0.00   98.57

07:08:58 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:03 PM    0   21.55    0.00   62.09    0.00    0.00    2.28    0.00    0.00    0.00   14.08

07:09:03 PM    1    0.16    0.00    0.10    0.00    0.00    0.58    0.00    0.00    0.00   99.16

07:09:03 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:08 PM    0   22.18    0.00   61.30    0.00    0.00    2.37    0.00    0.00    0.00   14.15

07:09:08 PM    1    0.17    0.00    0.14    0.00    0.00    0.76    0.00    0.00    0.00   98.94

 
07:09:08 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:13 PM    0   21.58    0.00   62.21    0.00    0.00    2.35    0.00    0.00    0.00   13.85

07:09:13 PM    1    0.29    0.00    0.17    0.00    0.00    0.75    0.00    0.00    0.00   98.79
 

07:09:13 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:18 PM    0   21.24    0.00   63.17    0.00    0.00    2.34    0.00    0.00    0.00   13.26

07:09:18 PM    1    0.15    0.00    0.07    0.00    0.00    0.87    0.00    0.00    0.00   98.90

 
07:09:18 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:23 PM    0   21.58    0.00   62.88    0.00    0.00    2.29    0.00    0.00    0.00   13.25

07:09:23 PM    1    0.18    0.00    0.09    0.00    0.00    0.69    0.00    0.00    0.00   99.04
 
07:09:23 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:09:28 PM    0   21.94    0.00   61.71    0.00    0.00    2.27    0.00    0.00    0.00   14.08

07:09:28 PM    1    0.29    0.00    0.18    0.00    0.00    0.77    0.00    0.00    0.00   98.76

Average:    NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

Average:       0   22.19    0.00   60.58    0.00    0.00    2.30    0.00    0.00    0.00   14.92

Average:       1    0.22    0.00    0.14    0.00    0.00    0.63    0.00    0.00    0.00   99.01

## numactl --cpunodebind=1 radosgw -n client.radosgw.icelake-client-2-1
### mpstat
07:58:59 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:04 PM    0    0.22    0.00    0.13    0.00    0.00    1.60    0.00    0.00    0.00   98.06

07:59:04 PM    1   24.53    0.00   46.58    0.00    0.00    0.00    0.00    0.00    0.00   28.89

07:59:04 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:09 PM    0    0.18    0.00    0.11    0.00    0.00    1.71    0.00    0.00    0.00   98.01

07:59:09 PM    1   24.41    0.00   45.12    0.00    0.00    0.00    0.00    0.00    0.00   30.47

07:59:09 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:14 PM    0    0.44    0.00    0.17    0.00    0.00    1.79    0.00    0.00    0.00   97.60

07:59:14 PM    1   24.76    0.00   46.47    0.00    0.00    0.00    0.00    0.00    0.00   28.77

07:59:14 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:19 PM    0    0.20    0.00    0.07    0.00    0.00    1.63    0.00    0.00    0.00   98.09

07:59:19 PM    1   24.43    0.00   46.09    0.00    0.00    0.00    0.00    0.00    0.00   29.47

07:59:19 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:24 PM    0    0.17    0.00    0.09    0.00    0.00    1.65    0.00    0.00    0.00   98.09

07:59:24 PM    1   25.04    0.00   48.02    0.00    0.00    0.00    0.00    0.00    0.00   26.95

07:59:24 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:29 PM    0    0.40    0.00    0.18    0.00    0.00    1.69    0.00    0.00    0.00   97.73

07:59:29 PM    1   24.54    0.00   47.37    0.00    0.00    0.00    0.00    0.00    0.00   28.09

07:59:29 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:34 PM    0    0.21    0.00    0.08    0.00    0.00    1.65    0.00    0.00    0.00   98.07

07:59:34 PM    1   24.37    0.00   47.37    0.00    0.00    0.00    0.00    0.00    0.00   28.25

07:59:34 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:39 PM    0    0.18    0.00    0.11    0.00    0.00    1.58    0.00    0.00    0.00   98.13

07:59:39 PM    1   24.48    0.00   47.25    0.00    0.00    0.00    0.00    0.00    0.00   28.27

07:59:39 PM NODE    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle

07:59:44 PM    0    0.42    0.00    0.13    0.00    0.00    1.69    0.00    0.00    0.00   97.76

07:59:44 PM    1   24.61    0.00   45.90    0.00    0.00    0.00    0.00    0.00    0.00   29.50
### Bandwidth
> Operation: PUT
> * Average: 3221.79 MiB/s, 3378.30 obj/s
> Throughput, split into 107 x 5s:
>  * Fastest: 3380.8MiB/s, 3545.07 obj/s
>  * 50% Median: 3218.9MiB/s, 3375.26 obj/s
>  * Slowest: 3062.6MiB/s, 3211.42 obj/s
----------------------------------------
> Operation: PUT
> * Average: 3212.97 MiB/s, 3369.05 obj/s
> Throughput, split into 107 x 5s:
>  * Fastest: 3442.9MiB/s, 3610.16 obj/s
>  * 50% Median: 3213.1MiB/s, 3369.21 obj/s
>  * Slowest: 3006.5MiB/s, 3152.59 obj/s
--------------------------------
> Operation: PUT
> * Average: 3250.09 MiB/s, 3407.97 obj/s
> Throughput, split into 107 x 5s:
> * Fastest: 3437.6MiB/s, 3604.61 obj/s
> * 50% Median: 3249.7MiB/s, 3407.60 obj/s
> * Slowest: 3140.0MiB/s, 3292.48 obj/s
[[Back to home|Home]]

# Table of contents
* [Implementations to compare](#implementations-to-compare)
* [Environment](#environment)
* [Memory consumption](#memory-consumption)
* [Performance](#performance)

# Implementations to compare
* ***ui_signal*** - the most lightweight wigwag::signal version. No threading, no populators, no handler life control. Great for UI components.
* ***signal*** - a default wigwag signal configuration. Suits most developers.
* ***sigc++*** - sigc++ signals. Quite fast, but cannot be used from different threads.
* ***boost*** - signals from boost::signals2 library. Both [[tracking|Rationale#common-solution-1]] and non-tracking slot versions are used in handler comparison.
* ***qt5*** - Qt5 signals. The creation/destruction time of a signal is actually that one for an empty QObject with a single signal.

# Environment
**Operating systems:** Ubuntu 15.10, Windows 10  
**CPU:** Intel Core i7-3517U @ 1.90GHz

# Memory consumption
**Benchmarking method:**
* Created 3000000 signals, measured resident set size.
* Connected 3000000 handlers to a single signal, measured resident set size.

## Ubuntu 15.10
|                           | ui_signal | signal | sigc++ | boost | boost, tracking | qt5 |
| ------------------------- | --------: | -----: | -----: | ----: | --------------: | --: |
| memory per signal, bytes  |        58 |    218 |     18 |   410 |                 | 146 |
| memory per handler, bytes |        90 |    106 |    290 |   306 |             338 | 226 |

## Windows 10
|                           | ui_signal | signal | boost | boost, tracking |
| ------------------------- | --------: | -----: | ----: | --------------: |
| memory per signal, bytes  |        37 |    222 |   340 |                 |
| memory per handler, bytes |        70 |     86 |   243 |             267 |

# Performance
**Benchmarking method:**
* Created 3000000 signals, measured constructor/destructor time.
* Connected 100000 handlers, invoked signal 300 times, measured connection/disconnection/invokation time.

## Ubuntu 15.10
|                          | ui_signal | signal | boost | boost, tracking |
| ------------------------ | --------: | -----: | ----: | --------------: |
| creating signal, ns      |        49 |     97 |   306 |                 |
| destroying signal, ns    |        35 |     96 |   235 |                 |
| connecting, ns           |       123 |    262 |   883 |            1064 |
| disconnecting, ns        |       100 |    165 |   163 |              49 |
| invoking, ns per handler |         6 |     33 |    39 |              70 |

## Windows 10
|                          | ui_signal | signal | boost | boost, tracking |
| ------------------------ | --------: | -----: | ----: | --------------: |
| creating signal, ns      |        63 |    184 |   995 |                 |
| destroying signal, ns    |        47 |    172 |   632 |                 |
| connecting, ns           |       130 |    196 |   950 |            1193 |
| disconnecting, ns        |        62 |     78 |   264 |             328 |
| invoking, ns per handler |        11 |     43 |    87 |             222 |
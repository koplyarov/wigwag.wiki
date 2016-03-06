[[Back to home|Home]]

# Table of contents
* [Implementations to compare](#implementations-to-compare)
* [Environment](#environment)
* [Memory consumption](#memory consumption)
  * [Signals](#)
  * [Signal handlers](#)
* [Performance](#performance)
  * [Signals](#)
  * [Signal handlers](#)

# Implementations to compare
* ***ui_signal*** - the most lightweight wigwag::signal version. No threading, no populators, no handler life control. Great for UI components.
* ***signal*** - a default wigwag signal configuration. Suits most developers.
* ***boost*** - signals from boost::signals2 library. Both tracking and non-tracking slot versions are used in handler comparison.

# Environment
**Operating systems:** Ubuntu 15.10, Windows 10  
**CPU:** Intel Core i7-3517U @ 1.90GHz

# Memory consumption
**Benchmarking method:**
* Created 3000000 objects, measured resident set size.

## Ubuntu 15.10
|                           | ui_signal | signal | boost | boost, tracking |
| ------------------------- | --------: | -----: | ----: | --------------: |
| memory per signal, bytes  |        57 |    217 |   409 |                 |
| memory per handler, bytes |        89 |    105 |   305 |             337 |

## Windows 10
|                           | ui_signal | signal | boost | boost, tracking |
| ------------------------- | --------: | -----: | ----: | --------------: |
| memory per signal, bytes  |         0 |      0 |     0 |                 |
| memory per handler, bytes |         0 |      0 |     0 |               0 |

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

### Windows 10
|                          | ui_signal | signal | boost | boost, tracking |
| ------------------------ | --------: | -----: | ----: | --------------: |
| creating signal, ns      |         0 |      0 |     0 |                 |
| destroying signal, ns    |         0 |      0 |     0 |                 |
| connecting, ns           |         0 |      0 |     0 |               0 |
| disconnecting, ns        |         0 |      0 |     0 |               0 |
| invoking, ns per handler |         0 |      0 |     0 |               0 |
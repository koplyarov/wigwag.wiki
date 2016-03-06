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
* *ui_signal* - the most lightweight wigwag::signal version. No threading, no populators, no handler life control. Great for UI components.
* *signal* - A default wigwag signal configuration. Suits most developers.
* *boost* - Signals from boost::signals2 library. Both tracking and non-tracking slot versions are used in handler comparison.

# Environment
**Operating systems:** Ubuntu 15.10, Windows 10  
**CPU:** Intel Core i7-3517U @ 1.90GHz

# Memory consumption
## Ubuntu 15.10
|                           | ui_signal | signal | boost | boost, tracking |
| ------------------------- | --------: | -----: | ----: | --------------: |
| memory per signal, bytes  |         0 |      0 |     0 |                 |
| memory per handler, bytes |         0 |      0 |     0 |               0 |

## Windows 10
|                           | ui_signal | signal | boost | boost, tracking |
| ------------------------- | --------: | -----: | ----: | --------------: |
| memory per signal, bytes  |         0 |      0 |     0 |                 |
| memory per handler, bytes |         0 |      0 |     0 |               0 |

# Performance
## Ubuntu 15.10
|                          | ui_signal | signal | boost | boost, tracking |
| ------------------------ | --------: | -----: | ----: | --------------: |
| creating signal, ns      |         0 |      0 |     0 |                 |
| destroying signal, ns    |         0 |      0 |     0 |                 |
| connecting, ns           |         0 |      0 |     0 |               0 |
| disconnecting, ns        |         0 |      0 |     0 |               0 |
| invoking, ns per handler |         0 |      0 |     0 |               0 |

### Windows 10
|                          | ui_signal | signal | boost | boost, tracking |
| ------------------------ | --------: | -----: | ----: | --------------: |
| creating signal, ns      |         0 |      0 |     0 |                 |
| destroying signal, ns    |         0 |      0 |     0 |                 |
| connecting, ns           |         0 |      0 |     0 |               0 |
| disconnecting, ns        |         0 |      0 |     0 |               0 |
| invoking, ns per handler |         0 |      0 |     0 |               0 |
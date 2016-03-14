[[Back to home|Home]]

# Table of contents
* [Implementations to compare](#implementations-to-compare)
* [Environment](#environment)
* [Memory consumption](#memory-consumption)
* [Invokation performance](#invokation-performance)
* [Other performance](#other-performance)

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
|                 | bytes per signal | bytes per handler |
| --------------- | ---------------: | ----------------: |
| ui_signal       |               58 |                90 |
| signal          |              218 |               106 |
| sigc++          |               18 |               290 |
| boost           |              410 |               306 |
| boost, tracking |              410 |               338 |
| qt5             |              146 |               226 |

## Windows 10
|                 | bytes per signal | bytes per handler |
| --------------- | ---------------: | ----------------: |
| ui_signal       |               37 |                70 |
| signal          |              222 |                86 |
| sigc++          |                  |                   |
| boost           |              340 |               243 |
| boost, tracking |              340 |               267 |
| qt5             |                  |                   |

# Invokation performance
**Benchmarking method:**
* Connected different amount of handlers, invoked signal multiple times, measured invokation time.

## Ubuntu 15.10
### Invoking handlers
|                 |    1 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |      |      |      |      |       |        |         |
| signal          |      |      |      |      |       |        |         |
| sigc++          |      |      |      |      |       |        |         |
| boost           |      |      |      |      |       |        |         |
| boost, tracking |      |      |      |      |       |        |         |
| qt5             |      |      |      |      |       |        |         |

### Disconnecting handlers
|                 |    1 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |      |      |      |      |       |        |         |
| signal          |      |      |      |      |       |        |         |
| sigc++          |      |      |      |      |       |        |         |
| boost           |      |      |      |      |       |        |         |
| boost, tracking |      |      |      |      |       |        |         |
| qt5             |      |      |      |      |       |        |         |

## Windows 10
### Invoking handlers
|                 |    1 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |      |      |      |      |       |        |         |
| signal          |      |      |      |      |       |        |         |
| sigc++          |      |      |      |      |       |        |         |
| boost           |      |      |      |      |       |        |         |
| boost, tracking |      |      |      |      |       |        |         |
| qt5             |      |      |      |      |       |        |         |

### Disconnecting handlers
|                 |    1 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |      |      |      |      |       |        |         |
| signal          |      |      |      |      |       |        |         |
| sigc++          |      |      |      |      |       |        |         |
| boost           |      |      |      |      |       |        |         |
| boost, tracking |      |      |      |      |       |        |         |
| qt5             |      |      |      |      |       |        |         |

# Other performance
**Benchmarking method:**
* Created 3000000 signals, measured constructor/destructor time.
* Connected 100000 handlers, invoked signal 300 times, measured connection/disconnection/invokation time.

## Ubuntu 15.10
### Signals
|                 | creating signal, ns | destroying signal, ns |
| --------------- | ------------------: | --------------------: |
| ui_signal       |                  49 |                    35 |
| signal          |                  97 |                    96 |
| sigc++          |                     |                       |
| boost           |                 306 |                   235 |
| qt5             |                     |                       |

### Signal handlers
|                 | connecting, ns | disconnecting, ns | invoking, ns per slot|
| --------------- | -------------: | ----------------: | -------------------: | 
| ui_signal       |            123 |               100 |                    6 |
| signal          |            262 |               165 |                   33 |
| sigc++          |                |                   |                      |
| boost           |            883 |               163 |                   39 |
| boost, tracking |           1064 |                49 |                   70 |
| qt5             |                |                   |                      |

## Windows 10
### Signals
|                 | creating signal, ns | destroying signal, ns |
| --------------- | ------------------: | --------------------: |
| ui_signal       |                  63 |                    47 |
| signal          |                 184 |                   172 |
| sigc++          |                     |                       |
| boost           |                 995 |                   632 |
| qt5             |                     |                       |

### Signal handlers
|                 | connecting, ns | disconnecting, ns | invoking, ns per slot|
| --------------- | -------------: | ----------------: | -------------------: | 
| ui_signal       |            130 |                62 |                   11 |
| signal          |            196 |                78 |                   43 |
| sigc++          |                |                   |                      |
| boost           |            950 |               264 |                   87 |
| boost, tracking |           1193 |               328 |                  222 |
| qt5             |                |                   |                      |
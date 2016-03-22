[[Back to home|Home]]

# Table of contents
* [Implementations to compare](#implementations-to-compare)
* [Environment](#environment)
* [Memory consumption](#memory-consumption)
* [Signals performance](#signals-performance)
* [Signal handlers performance](#signal-handlers-performance)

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
| ui_signal       |               38 |                70 |
| signal          |              223 |                86 |
| sigc++          |               10 |               179 |
| boost           |              340 |               243 |
| boost, tracking |              340 |               268 |
| qt5             |               82 |               139 |

# Signals performance
**Benchmarking method:**
* Created 3000000 signals, measured constructor/destructor time.

## Ubuntu 15.10
|                 | creating signal, ns | destroying signal, ns |
| --------------- | ------------------: | --------------------: |
| ui_signal       |                  49 |                    36 |
| signal          |                 107 |                    94 |
| sigc++          |                  12 |                    17 |
| boost           |                 324 |                   232 |
| qt5             |                  90 |                    54 |

## Windows 10
|                 | creating signal, ns | destroying signal, ns |
| --------------- | ------------------: | --------------------: |
| ui_signal       |                  54 |                    46 |
| signal          |                 180 |                   163 |
| sigc++          |                   5 |                     4 |
| boost           |                 957 |                   585 |
| qt5             |                 100 |                    76 |

# Signal handlers performance
**Benchmarking method:**
* Connected different amount of handlers, invoked signal multiple times, measured connection/disconnection/invokation time.

## Ubuntu 15.10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |    5 |    3 |    4 |    4 |    4 |     4 |      6 |       6 |
| signal          |   43 |   26 |   20 |   18 |   18 |    18 |     19 |      19 |
| sigc++          |   51 |   19 |    8 |    3 |    6 |    10 |     18 |      19 |
| boost           |  109 |   58 |   39 |   33 |   33 |    31 |     37 |      37 |
| boost, tracking |  145 |   95 |   76 |   70 |   69 |    69 |     74 |      73 |
| qt5             |   62 |   40 |   33 |   30 |   30 |    30 |     31 |      31 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |  138 |  143 |  136 |  135 |   135 |    134 |
| signal          |  142 |  173 |  167 |  163 |   163 |    163 |
| sigc++          |  419 |  404 |  382 |  379 |   383 |    378 |
| boost           |  452 |  445 |  435 |  447 |   442 |    446 |
| boost, tracking |  562 |  539 |  549 |  534 |   544 |    547 |
| qt5             |  792 |  724 |  685 |  665 |  1066 |    719 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |   52 |   50 |   52 |   48 |    50 |     49 |
| signal          |   86 |   86 |   84 |   84 |    83 |     88 |
| sigc++          |  137 |  141 |  137 |  137 |   137 |    145 |
| boost           |   93 |   95 |   87 |   91 |    89 |     89 |
| boost, tracking |   89 |   91 |   88 |   88 |    55 |     82 |
| qt5             |   92 |  103 |   71 |   62 |    62 |     59 |

## Windows 10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |    4 |    3 |    2 |    2 |    3 |     4 |     11 |      13 |
| signal          |   83 |   53 |   42 |   38 |   38 |    38 |     44 |      44 |
| sigc++          |   11 |    6 |    4 |    3 |    5 |     6 |     14 |      15 |
| boost           |  163 |   93 |   68 |   55 |   57 |    59 |     87 |      85 |
| boost, tracking |  293 |  223 |  194 |  177 |  180 |   184 |    220 |     218 |
| qt5             |   61 |   37 |   30 |   28 |   27 |    27 |     41 |      41 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |  128 |  124 |  123 |  122 |   122 |    122 |
| signal          |  221 |  194 |  181 |  177 |   177 |    178 |
| sigc++          |  672 |  600 |  583 |  570 |   561 |    558 |
| boost           |  949 |  871 |  862 |  815 |   815 |    825 |
| boost, tracking | 1229 | 1147 | 1120 | 1101 |  1105 |   1108 |
| qt5             |  628 |  512 |  470 |  456 |   438 |    435 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |   66 |   61 |   61 |   59 |    59 |     59 |
| signal          |  111 |   91 |   82 |   77 |    78 |     77 |
| sigc++          |  220 |  214 |  227 |  321 |  2454 |  32777 |
| boost           |  286 |  278 |  280 |  271 |   272 |    272 |
| boost, tracking |  356 |  342 |  341 |  341 |   338 |    339 |
| qt5             | 1271 | 1244 | 1246 | 1392 |  6691 |  64755 |
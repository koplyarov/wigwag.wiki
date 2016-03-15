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
| ui_signal       |                  37 |                    45 |
| signal          |                 107 |                    98 |
| sigc++          |                  13 |                    14 |
| boost           |                 323 |                   229 |
| qt5             |                  91 |                    64 |

## Windows 10
|                 | creating signal, ns | destroying signal, ns |
| --------------- | ------------------: | --------------------: |
| ui_signal       |                  68 |                    51 |
| signal          |                 258 |                   220 |
| sigc++          |                   9 |                     5 |
| boost           |                1150 |                   693 |
| qt5             |                 118 |                    81 |

# Signal handlers performance
**Benchmarking method:**
* Connected different amount of handlers, invoked signal multiple times, measured connection/disconnection/invokation time.

## Ubuntu 15.10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |    5 |      |    4 |    3 |    4 |     5 |      6 |       8 |
| signal          |   53 |      |   35 |   33 |   32 |    33 |     33 |      34 |
| sigc++          |   54 |      |   10 |    5 |    6 |    11 |     19 |      21 |
| boost           |  108 |      |   40 |   33 |   33 |    32 |     37 |      39 |
| boost, tracking |  142 |      |   76 |   72 |   72 |    72 |     73 |      81 |
| qt5             |   62 |   45 |   33 |   30 |   30 |    28 |     30 |      32 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |   78 |  122 |  112 |  132 |   136 |    139 |
| signal          |  103 |  126 |  149 |  160 |   160 |    160 |
| sigc++          |  402 |  394 |  412 |  399 |   380 |    373 |
| boost           |  431 |  420 |  422 |  448 |   435 |    473 |
| boost, tracking |  520 |  513 |  509 |  566 |   570 |    522 |
| qt5             |  821 | 1219 | 1136 | 1061 |  2157 |   2529 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |   28 |   26 |   26 |   26 |    25 |     25 |
| signal          |   51 |   48 |   44 |   44 |    43 |     43 |
| sigc++          |   96 |  104 |   98 |   97 |    96 |     97 |
| boost           |   52 |   50 |   50 |   48 |    48 |     48 |
| boost, tracking |   51 |   50 |   47 |   46 |    50 |     50 |
| qt5             |  943 |  954 |  955 | 1101 | 10445 |  50364 |

## Windows 10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 | 1000000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: | ------: |
| ui_signal       |    4 |      |    2 |    2 |    3 |     4 |     12 |      14 |
| signal          |   84 |      |   42 |   38 |   39 |    39 |     44 |      44 |
| sigc++          |   11 |      |    4 |    3 |    5 |     6 |     15 |      15 |
| boost           |  166 |      |   68 |   56 |   58 |    59 |     88 |      86 |
| boost, tracking |  305 |      |  194 |  181 |  189 |   190 |    224 |     272 |
| qt5             |   67 |   39 |   30 |   28 |   27 |    28 |     42 |      42 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |  129 |  125 |  142 |  126 |   123 |    123 |
| signal          |  235 |  236 |  228 |  207 |   197 |    178 |
| sigc++          |  699 |  623 |  587 |  570 |   580 |    596 |
| boost           |  992 |  878 |  876 |  828 |   840 |    829 |
| boost, tracking | 1306 | 1209 | 1138 | 1224 |  1229 |   2092 |
| qt5             | 1300 | 1023 |  932 |  926 |   896 |    880 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       |   68 |   64 |   62 |   60 |    60 |     60 |
| signal          |  111 |  104 |   93 |   83 |    85 |     77 |
| sigc++          |  226 |  221 |  228 |  321 |  2539 |  33999 |
| boost           |  291 |  280 |  283 |  277 |   274 |    276 |
| boost, tracking |  368 |  355 |  350 |  400 |   374 |    686 |
| qt5             | 2520 | 2414 | 2483 | 2777 |  8798 |  74024 |
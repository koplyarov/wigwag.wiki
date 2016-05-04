[[Back to home|Home]]

# Table of contents
* [Implementations to compare](#implementations-to-compare)
* [Environment](#environment)
* [Memory consumption](#memory-consumption)
* [Signals performance](#signals-performance)
* [Signal handlers performance](#signal-handlers-performance)

# Implementations to compare
* ***ui_signal*** - the most lightweight wigwag::signal version. Lazy creation, no threading, no populators, no handler life control. Great for UI components.
* ***signal*** - a default wigwag signal configuration. Suits most developers.
* ***sigc++*** - sigc++ signals. Quite fast, but cannot be used from different threads.
* ***qt5*** - Qt5 signals. The creation/destruction time of a signal is actually that one for an empty QObject with a single signal.
* ***boost*** - signals from boost::signals2 library. Both [[tracking|Rationale#common-solution-1]] and non-tracking slot versions are used in handler comparison.

# Environment
**Operating systems:** Ubuntu 15.10, Windows 10  
**CPU:** Intel Core i7-3517U @ 1.90GHz

# Memory consumption
## Ubuntu 15.10
|                 | bytes per empty signal | bytes per signal | bytes per handler |
| --------------- | ---------------------: | ---------------: | ----------------: |
| ui_signal       | 8 | 56 | 88 |
| signal          | 216 | 216 | 104 |
| sigc++          | 16 | 64 | 280 |
| qt5             | 144 | 400 | 88 |
| boost           | 408 | 408 | 304 |
| boost, tracking | 408 | 408 | 336 |

## Windows 10
|                 | bytes per empty signal | bytes per signal | bytes per handler |
| --------------- | ---------------------: | ---------------: | ----------------: |
| ui_signal       | 4 | 36 | 68 |
| signal          | 220 | 220 | 84 |
| sigc++          | 8 | 56 | 173 |
| qt5             | 80 | 241 | 60 |
| boost           | 338 | 338 | 241 |
| boost, tracking | 338 | 338 | 265 |

# Signals performance
Here I was measuring the default constructor time, and also destructor time for both empty signals and signals with their lazy parts created.

Unfortunately, it's very hard to measure the creation time of a lazy part, but you can estimate it by subtracting the per-handler time of connecting 10 handlers from the time of connecting 1 handler. You can find the numbers in the [Signal handlers performance](#connecting-handlers-ns-per-handler) section.

## Ubuntu 15.10
|                 | creating empty, ns | destroying empty, ns | destroying, ns |
| --------------- | ------------------------: | --------------------: | --------------------------: |
| ui_signal       | 1.2 | 2.7 | 19 |
| signal          | 87 | 72 | 73 |
| sigc++          | 5 | 6.1 | 31 |
| qt5             | 69 | 39 | 121 |
| boost           | 318 | 214 | 210 |
| boost, tracking | 317 | 210 | 211 |

## Windows 10
|                 | creating empty, ns | destroying empty, ns | destroying, ns |
| --------------- | ------------------------: | --------------------: | --------------------------: |
| ui_signal       | 2 | 1.7 | 45 |
| signal          | 180 | 162 | 163 |
| sigc++          | 6.1 | 4.5 | 81 |
| qt5             | 103 | 75 | 253 |
| boost           | 976 | 595 | 593 |
| boost, tracking | 975 | 593 | 592 |

# Signal handlers performance
## Ubuntu 15.10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 4.7 | 3.1 | 2.6 | 2.4 | 4 | 4.2 | 6 |
| signal          | 44 | 26 | 20 | 17 | 18 | 18 | 18 |
| sigc++          | 53 | 20 | 8.1 | 3.6 | 6 | 9.6 | 19 |
| qt5             | 60 | 39 | 31 | 28 | 28 | 28 | 28 |
| boost           | 102 | 54 | 37 | 31 | 29 | 32 | 38 |
| boost, tracking | 140 | 92 | 74 | 67 | 68 | 68 | 72 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 92 | 68 | 60 | 56 | 55 | 55 |
| signal          | 107 | 104 | 103 | 101 | 100 | 100 |
| sigc++          | 364 | 338 | 326 | 320 | 319 | 320 |
| qt5             | 755 | 681 | 642 | 629 | 623 | 625 |
| boost           | 432 | 413 | 406 | 397 | 403 | 404 |
| boost, tracking | 525 | 514 | 506 | 501 | 501 | 498 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 23 | 23 | 23 | 23 | 23 | 23 |
| signal          | 48 | 45 | 43 | 42 | 42 | 42 |
| sigc++          | 95 | 96 | 96 | 96 | 96 | 96 |
| qt5             | 61 | 55 | 52 | 51 | 51 | 51 |
| boost           | 52 | 50 | 50 | 50 | 52 | 52 |
| boost, tracking | 56 | 55 | 53 | 53 | 52 | 52 |

## Windows 10
### Invoking handlers, ns per handler
|                 |    1 |    3 |   10 |  100 | 1000 | 10000 | 100000 |
| --------------- | ---: | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 5 | 3.7 | 3.2 | 3.1 | 3.2 | 4.2 | 11 |
| signal          | 65 | 36 | 27 | 23 | 23 | 23 | 31 |
| sigc++          | 12 | 6.1 | 4.2 | 3.8 | 5 | 6.6 | 15 |
| qt5             | 60 | 38 | 30 | 27 | 27 | 27 | 30 |
| boost           | 167 | 89 | 63 | 55 | 55 | 57 | 83 |
| boost, tracking | 287 | 213 | 186 | 178 | 179 | 181 | 219 |

### Connecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 172 | 135 | 119 | 114 | 112 | 113 |
| signal          | 225 | 200 | 186 | 182 | 183 | 183 |
| sigc++          | 675 | 610 | 577 | 559 | 556 | 553 |
| qt5             | 650 | 513 | 467 | 446 | 443 | 442 |
| boost           | 968 | 881 | 856 | 819 | 824 | 835 |
| boost, tracking | 1291 | 1201 | 1161 | 1141 | 1147 | 1144 |

### Disconnecting handlers, ns per handler
|                 |    1 |    3 |   10 |  100 |  1000 |  10000 |
| --------------- | ---: | ---: | ---: | ---: | ----: | -----: |
| ui_signal       | 64 | 60 | 59 | 58 | 58 | 58 |
| signal          | 110 | 89 | 81 | 78 | 78 | 78 |
| sigc++          | 220 | 217 | 226 | 323 | 2482 | 33426 |
| qt5             | 74 | 66 | 63 | 61 | 61 | 61 |
| boost           | 287 | 278 | 278 | 274 | 274 | 277 |
| boost, tracking | 350 | 335 | 336 | 335 | 336 | 336 |
Sascha provides a number of options that control how it behaves. The options can be set by the UCI client that you connect to Sascha.

| Option | Values | Default | Comments |
| ------ | ------ | ------- | -------- |
| Algorithm | Minimax, PMinimax, Random | Minimax | |
| SearchDepth | 0 - 100 | 4 | Anything above 4 will be slow |
| InitialMoveCount | 0 - 100 | 4 | Zero means that all legal moves are analyzed -- might be slow |
| OwnBook | true, false | false | |
| Hash | 1 - 1024 | 1 | Included because required, not currently implemented |

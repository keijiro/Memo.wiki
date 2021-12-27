# DAW

MIDI 編集には Ableton Live が最もおすすめ。 CC を完全に編集できるため。 Bitwig は .mid エクスポートにおいて CC を出力することができない。

# MIDI Specifications

`Velocity = 0` の note on は note off を意味する、等の特殊な仕様に気を付ける必要がある。

「MIDI チャンネル」は１から始まるが、データ上では０から始まる。つまり、値が０なら１チャンネルを意味する。このギャップが常に悩ましい。
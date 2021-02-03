# Technical: Castling Rights

Castling rights are owned by the Board class. They are implemented as an array of bools. The array has a fixed size of 4, where:
* Element 0: White's kingside castling rights
* Element 1: White's queenside castling rights
* Element 2: Black's kingside castling rights
* Element 3: Black's queenside castling rights

In order not to create a lot of little bugs when accessing this data, it should always be accessed by the getter and setter I've created for it in the Board class. The getter and setter take enums as parameters -- Color and CastlingSide -- so that there will not be any confusion over which element of the array represents what. All access to the array is encapsulated in the getter and setter to avoid annoying little bugs.
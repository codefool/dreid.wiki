`/*
64-bits pops
16-bytes (32 nibbles) in-order

128 2-64 bits

1111 1111 1111 1111 0000 0000 0000 0000 1111 1111 1111 1111
0102 0304 0503 0201 0606 0606 0606 0606
0e0e 0e0e 0e0e 0e0e 090a 0b0c 0d0b 0a09
*/
struct PositionPacked {
	uint64_t	pos;
	uint64_t	lo;
	uint64_t	hi;
};

// pack/unpack lo and hi into/from 32-byte array

struct Position {
	PiecePointer b[8][8];
};



bit cnt number is index into for piece type

int setcnt(0);		// the number of bits set

for(int cnt(0); b64 && cnt < 64; ++cnt) {		// until we run out of bits
	if(b64 & (1<<cnt)) {
		++setcnt;
	}
	b64 >>= 1;
}
`Welcome to the chessgen wiki!

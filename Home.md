```cpp
/*
64-bits pops
16-bytes (32 nibbles) in-order

128 2-64 bits

2^64-1 = 18.45 million trillion
9,224,000,000,000,000   <== theoretical impossible upper bound

theoretical highest possible value (but still impossible under the Rules)
1111 1111 1111 1111 1111 1111 1111 1111 0000 0000 0000 0000 0000 0000 0000 0000 
18,446,744,069,414,584,320

9,223,372,036,854,775,808
0x8000000000000000

1111 1111 1111 1111 0000 0000 0000 0000 0000 0000 0000 0000 1111 1111 1111 1111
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
	PiecePtr[64]; // use linear indexing for efficiency
};



//bit cnt number is index into for piece type

int setcnt(0);		// the number of bits set

for(int cnt(0); b64 && cnt < 64; ++cnt) {		// until we run out of bits
	if(b64 & (1<<cnt)) {
		++setcnt;
	}
	b64 >>= 1;
}
```

1. There exists a set _P{p<sub>0</sub>, p<sub>1</sub>, ..., p<sub>i</sub>}_ that contains all legal chessboard positions.
2. For each _p<sub>i</sub>_ there exists a set _M{m<sub>0</sub>, m<sub>1</sub>, ..., m<sub>j</sub>}_ of legal moves
3. Applying m<sub>j</sub> to p<sub>i</sub> yields p<sub>k</sub>, noted as p<sub>i</sub>[m<sub>j</sub>] => p<sub>k</sub>



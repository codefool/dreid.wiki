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
4. The set of resulting positions for any given P is P'


Any position P can contain at most 32 pieces. As a game progresses, at most one piece can be removed from the position. Hence, any transition result
<i>p<sub>k</sub></i> will either have the same number of pieces as <i>p<sub>i</sub></i> or one less. We define a function C() that represents the number of pieces active in a given position. The first position is C(32), and the last possible position is C(2). As we start moving pieces around according to the Rules many other C(32) positions are generated, but captures result in C(31). The interesting property here is that C(n) can only result in another C(n) or a C(n-1). As all possible positions are represented in a directed cyclical graph, once all C(n) positions are resolved, they need to be considered anymore, as a C(n-1) cannot refer to any C(n) position. 

We therefore can employ a strategy where we can exhaust consideration of all positions at a given C(), and then archive those since they can never be useful again. This allows us to archive results once all positions of a given C() are considered, and hence do not need to be accessible. This frees the necessity to have sufficient resources to contain all possible results during the run, and allows us to handle each position atomically.

While it would be cool to spawn an army of workers to generate all possible C(), unfortunately C(n) <i>necessarily</i> generates C(n-1), hence each must be done sequentially. But, as each level of C() is exhausted, its results can be archived. It's tempting to setup a general work queue to process each position as it's generated without consideration of C(), but doing so would result in data bloat.

1. Generate all <i>p<sub>k</sub></i> of C(n).
2. Archive C(n) results to offline storage.
3. Decrement n and go to step 1.

Since the initial position P(0) is static, and white always plays first, we know that there are exactly 20 possible moves for white. This generates 20 unique positions for P(0), resulting in P'(P(0)). Additionally, for black, regardless of white's move, there are exactly 20 possible responses. This generates 20 unique positions for each of P'(P(0)). Hence, after one move for each side - there exists exactly 400 unique positions. On the next move, however, there become some situations where




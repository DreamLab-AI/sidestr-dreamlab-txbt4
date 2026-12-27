# sidestr:dreamlab-txbt4 mirror

GitHub Pages mirror of the sidestr sidechain beside the BLAKE2b testnet4 fork (txbt4): chain.json, blocks.dat, blocks.json, copied by the mirror service. Read-only; open CORS.

## Read a block

1. Read [chain.json](chain.json) and match the chain identifier to `network` in [blocks.json](blocks.json).
2. Find the height in the index. Keep its hash, offset and size with the same revision of [blocks.dat](blocks.dat).
3. Compare the block with the chain rules using a verifier such as [sidestr-rs](https://github.com/DreamLab-AI/sidestr-rs). The mirror copies sealed blocks. Its latest indexed height can lag a tip announcement.

The [other DreamLab test chain](https://github.com/DreamLab-AI/sidestr-dreamlab) has a separate parent and block history. Equal heights do not identify the same block.

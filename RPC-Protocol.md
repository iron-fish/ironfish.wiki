The Iron Fish RPC protocol is a JSON protocol used to communicate with the node over TCP, or IPC. It follows a request response model similar to HTTP, except that it also allows a third type of message which are streaming responses.

If you want to see what the format of the messages are, it's best to inspect our TCP RPC adapter. https://github.com/iron-fish/ironfish/blob/staging/ironfish/src/rpc/adapters/tcpAdapter.ts

## node/getStatus

### Request to Node
```json
{
    "type": "message",
    "data": {
        "mid": 1,
        "type": "node/getStatus"
    }
}
```

### Response from Node
```json
{
    "type": "message",
    "data": {
        "id": 1,
        "status": 200,
        "data": {
            "node": {
                "status": "started",
                "version": "0.1.29",
                "git": "src"
            },
            ...
        }
    }
}
```

## miner/blockTemplateStream

### Request to Node
```json
{
    "type": "message",
    "data": {
        "mid": 1,
        "type": "miner/blockTemplateStream"
    }
}
```

### Response from Node
```json
{
    "type": "stream",
    "data": {
        "id": 1,
        "data": {
            "header": {
                "sequence": 226458,
                "previousBlockHash": "000000000009855fa0fb068e81662e02f4e72b8dd37bbce24162ad00009145bf",
                "noteCommitment": {
                    "commitment": "30d10cff9cdedd9515239534ca20c8d1ca5f7202e1b6f5b4adc98cdcde97852c",
                    "size": 320999
                },
                "nullifierCommitment": {
                    "commitment": "493c80dccb83f652f953a729111dbeabd83ef7132748ee3421356d7aa975943c",
                    "size": 75643
                },
                "target": "00000000004a9af85c1fd77699a2774a616193d9b49eaf274d1fd2dd190e7982",
                "randomness": 0,
                "timestamp": 1651677505798,
                "minersFee": "0000000077359400",
                "graffiti": "4a41534f4ef09f92aaf09f928ef09f9a80000000000000000000000000000000"
            },
            "transactions": [
                "00000000000000000100000000000000006cca88ffffffff00000000a7d210d1fe0878f783600931a5a9388c6ad7237360f5b4b9e5c9aab31d165bde853bc9c22fdccbea189d16c6d087646296681c607e4dc4b9881b8e521479037fd860829b62063fc29d01fccc01bb315ff80e3c8a227fa110661994b9a853320a048ad99e5ddb516f1629379c4645fff423c4e73d5d9bda72f62654162ac43437bb4fe322352ce8e275433563a32afdde96defa15954dd7889420a0698c2bb59e3a0e528382400888cc5c80079c726f674727487a034cf0361d2e339af9b105994b6499e13badf519667d58f2aaba330b1a1d8875d2e7a3e827f367bc4def714aba4bb94aaa35d5a0fbf26caa0b1fce9a63297218c4a8b530314e2a47d52fae3ec36e0c96c939314072001ada2b449ca3bc569f69b1337fdd3cf1c59cf2bc037376a9096ca3cce655eadbbca7efcc6fbd40249f0a286846c6ae6b3b8baae0e5d31da86fe6078422ba672c7214f065c32260766375b9192065ffb126d2bf1c40c59550e2567b4b1cd6e0d7469ea649fff8780ba14568a340dfa34baf5b5753b59b1cbb744265616e7374616c6b206e6f746520656e6372797074696f6e206d696e6572206b6579303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030313f8931cfbaacdff42a14ab618bf53f211c30a0fdf902856f8cc7c8221d708665035a1184be73b56ab9bc60dc89a19547b6005da2f7948c43ce1f6611ee4e0d"
            ],
            "previousBlockInfo": {
                "target": "00000000004a505d63c3e9df73a9cfacd2e0f683a94715f0fa23623efabb9b07",
                "timestamp": 1651677366281
            }
        }
    }
}
```
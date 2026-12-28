# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，46689 字节，SHA-256 `c049c6a7e93fe2ee5f8c47e3a3b65711f659f2a7315f01af2aeb66d9ff24e041`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 62252 个字符的 base64 串；`base64.b64decode(...)` 后应为 46689 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `2dee4730c594c68d2c785cdb53b2cce06dd508292a925a12365cbbce0d9446a9` | 6000 | `73fa87abf079de2e5add1d8b265354fdd202e7985a25992d93e87fd9c0bea957` |
| `part02.txt` | 8000 | `bdfc72f51a2c695594a313f8c6a0f31d7d077f3c80d54e3c70502df4434f9e56` | 6000 | `bad84e6c7799301b76e7d8b8390253464d8458161e4c8b2bb5fecb6029e415aa` |
| `part03.txt` | 8000 | `7fc16fd2ae6765a99ced9fa43d1c3350e202505eac09ed94dddc455784075dc1` | 6000 | `2206d53ed57fef220d5b5235d0b22250b225646b13e2428568c5439789e46e3c` |
| `part04.txt` | 8000 | `48f1de3ef614dfebc4c24ebe8b8e6f0dc98f1d3a2efc282952deabf11bb28134` | 6000 | `c521f821b8989a63d3c694cf37a9c7069c2b3fbf2e21ca91d2d608489556a55e` |
| `part05.txt` | 8000 | `c46055c132df26bef4838f0490202c7c0be1b041cc7b6ad8008d22c8d5cf0952` | 6000 | `a0807e5e5cf1882e215baeae2bda59805cc9092b46ff86f6146283018be36997` |
| `part06.txt` | 8000 | `12758dc8f09e2d56c3096978d4a74be7910879486c8fd955c3075d29afd47a2b` | 6000 | `caed68e567427f61b51ee738929ad2377c126266598f2a9f9281e0a7a8141be0` |
| `part07.txt` | 8000 | `8e1f3e0253bf70d162c0370ef470021bc6fa433b1821399350031bbb425dbe8f` | 6000 | `7f56f9ba9fccaf47f77219b1f6e2b54e82f2d39cd034b5a4bc8299e6513cdb91` |
| `part08.txt` | 6252 | `050ddca6ce87681326febcece819887745a1a07f47b385e8769d570a130f60ca` | 4689 | `f7e5ae442472dcdc7e09e573d13df1bf500db0ed09db904e71100aa79ad59f8d` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "2dee4730c594c68d2c785cdb53b2cce06dd508292a925a12365cbbce0d9446a9", "decoded_bytes": 6000, "decoded_sha256": "73fa87abf079de2e5add1d8b265354fdd202e7985a25992d93e87fd9c0bea957"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "bdfc72f51a2c695594a313f8c6a0f31d7d077f3c80d54e3c70502df4434f9e56", "decoded_bytes": 6000, "decoded_sha256": "bad84e6c7799301b76e7d8b8390253464d8458161e4c8b2bb5fecb6029e415aa"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "7fc16fd2ae6765a99ced9fa43d1c3350e202505eac09ed94dddc455784075dc1", "decoded_bytes": 6000, "decoded_sha256": "2206d53ed57fef220d5b5235d0b22250b225646b13e2428568c5439789e46e3c"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "48f1de3ef614dfebc4c24ebe8b8e6f0dc98f1d3a2efc282952deabf11bb28134", "decoded_bytes": 6000, "decoded_sha256": "c521f821b8989a63d3c694cf37a9c7069c2b3fbf2e21ca91d2d608489556a55e"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "c46055c132df26bef4838f0490202c7c0be1b041cc7b6ad8008d22c8d5cf0952", "decoded_bytes": 6000, "decoded_sha256": "a0807e5e5cf1882e215baeae2bda59805cc9092b46ff86f6146283018be36997"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "12758dc8f09e2d56c3096978d4a74be7910879486c8fd955c3075d29afd47a2b", "decoded_bytes": 6000, "decoded_sha256": "caed68e567427f61b51ee738929ad2377c126266598f2a9f9281e0a7a8141be0"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "8e1f3e0253bf70d162c0370ef470021bc6fa433b1821399350031bbb425dbe8f", "decoded_bytes": 6000, "decoded_sha256": "7f56f9ba9fccaf47f77219b1f6e2b54e82f2d39cd034b5a4bc8299e6513cdb91"}, {"part": "part08.txt", "chars": 6252, "text_sha256": "050ddca6ce87681326febcece819887745a1a07f47b385e8769d570a130f60ca", "decoded_bytes": 4689, "decoded_sha256": "f7e5ae442472dcdc7e09e573d13df1bf500db0ed09db904e71100aa79ad59f8d"}]
```


# wang-protobuf

[English](README.md) | 简体中文

纯 Wang 实现的 Protocol Buffers proto3 线格式编解码器（十六进制字节窗口）。

- Writer/Reader：varint、zigzag（`sint32`/`sint64`）、fixed32/fixed64、长度分隔 string/bytes/message、packed repeated varint、未知字段跳过。
- 字段辅助函数省略 proto3 默认值（`0`、`false`、`""`、空 bytes）。
- 负 int32/int64 编码为 10 字节符号扩展 varint。
- 不包含 schema/descriptor 生成和 float/double 位转换。

## 受检线协议 API

`NewReader(hex)` 校验十六进制输入；读取失败后锁存 `Reader.Error`，
游标保留在失败字段起点。使用零值或空值之前必须检查 `ReaderOk(reader)`；
`BytesAtEnd` 同时在出错时结束循环。Varint 最长十字节，并校验长度、字段编号、
线类型及定长窗口。不支持废弃 group（线类型 3、4），可接受非最短但可表示的
Varint；此版本不承诺严格 UTF-8 验证。

`WriteUnsignedVarint(writer, value: uint64)` 与
`ReadUnsignedVarint(reader) → uint64` 支持完整无符号 64 位。
原有有符号 API 保留补码位模式；`WriteSint64` 和 `ReadSint64` 使用无符号
ZigZag 处理两个有符号边界。Fixed64 有符号位模式往返一致，ReadFixed32
返回无符号位模式。

`ReadPackedVarintsChecked(hex)` 返回 `Ok`、`Error`、`Values`；
畸形输入不返回部分值。旧版仅列表 API `ReadPackedVarints` 失败返回空列表，
外部输入优先使用受检接口。Writer 字段编号验证、描述符生成、严格 UTF-8
及 float/double 位转换仍是独立任务。

Wang 1.0.9（macOS arm64）定向 VM 与 Native 均通过 9/9，包括完整位宽 golden
bytes 和畸形/截断输入；不宣称跨语言生成代码生产验收。


2026-12-29：迁移到 `const`，wang-bytes 依赖锁定为 44e15f7；当前 Mac arm64 严格 VM/native 各 9/9。

## Canonical owner-safe source

Code-visible aliases `Protobuf` and `ByteCodec`; Git distribution identity and historical tags unchanged. Exact ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce, canonical v3 lock SHA-256 94fe4c30a81dac6bc4d8e22e3858f6cc3855a55abf1149d4724d519a9eeb36c3. Reader/Writer mutation occurs in owning methods; existing free APIs delegate and preserve cursor/first-error/bit-pattern semantics. Protobuf decoder intentionally retains prior permissive zero-extended varint acceptance (8000), not the separate shortest-only Varint contract. CWANG=0 strict retirement compiler19f2689 ownership clean, original nine local wire cases plus independent state/first-error/overlong test actual. No descriptor/production or new native claim.

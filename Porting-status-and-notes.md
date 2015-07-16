* Byte Buffers
* EventExecutors and EventLoops
* Channels
* Codecs
 * `ByteToMessageDecoder` and `MessageToMessageEncoder` provide the same functionality as their counterparts in netty
 * `ReplayingDecoder` is a variation of netty's version. Instead of using Signal, it only provides an explicit way to request a replay.
 * `DotNetty.Codecs.Mqtt` contains port of MQTT codec with a few tweaks
* SSL/TLS
 * `TlsHandler` uses `SslStream` (SChannel) to provide functionality similar to `SslHandler` in netty
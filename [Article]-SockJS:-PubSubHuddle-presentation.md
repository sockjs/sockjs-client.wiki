PubSubHuddle SockJS presentation
================================

I was asked to do a short presentation during the
[PubSubHuddle meetup](http://www.pubsubhuddle.com/). The talk was
about current development of WebSockets, its issues and building web
applications using them.

<center>
![Sock](huddle4.png)
</center>

I present the evolution of simple shared-nothing architecture and I
try to explain why, in order to use web messaging, the website
architecture should be truly asynchronous on every stage.

All that is an attempt to express a rationale for the
[SockJS project](https://github.com/sockjs/sockjs-client).  Actually,
the full story behind SockJS is much deeper, but probably nobody cares
about every detail, I guess.

The presentation is available here:

 * [PubSubHuddle - Realtime Web](pubsubhuddle-realtime-web.pdf) (5MiB)
 * [PubSubHuddle - Realtime Web - Scribd](http://www.scribd.com/doc/66379391)

The slides are rather brief, in order to understand them you might
want to listen to the talk:

 * [Skills Matter recording](http://skillsmatter.com/podcast/nosql/marek-majkowski-talk)


For more details about the reasons behind SockJS, read on:

 * [Web messaging ain't easy](https://github.com/sockjs/sockjs-client/wiki/%5BArticle%5D-SockJS:-web-messaging-ain%E2%80%99t-easy)
 * [WebSocket emulation](https://github.com/sockjs/sockjs-client/wiki/%5BArticle%5D-SockJS:-WebSocket-emulation-done-right)


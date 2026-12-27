# gRPC and Inter service communication


**gRPC is a framework for calling a function that lives on another machine as if it were a local function in your own process**

It is (1) a **contract-first RPC framework**: you describe your API in a `.proto` file and code is generated from it; (2) it serializes data with **Protocol Buffers**, a compact binary format, instead of text like JSON; and (3) it transports those bytes over **HTTP/2**, which gives it multiplexing and real bidirectional streaming. Everything else in this manual is a consequence of those three facts.

> used in distributed systems to make it feel like one program 

gRPC = **typed remote method calls**, defined by a **Protobuf contract**, serialized as **compact binary**, carried over **HTTP/2 streams**: so a client in any language can call a server in any other language as if it were local

# Why it exists

![[Pasted image 20261226192650.png]]**gRPC is the internal nervous system; REST is the public front door.**

# The RPC mental model



# Protobuf for E2?

The E2 interface is defined as ASN.1 encoded SCTP (add reference).
From OpenSource point of view the handling of ASN.1 is problematic. There is less tooling support and binary data is defined in our days in protobuf format.

So an idea could be to modify the O-RAN Specification to allow the encoding schema ProtocolBuffers. 
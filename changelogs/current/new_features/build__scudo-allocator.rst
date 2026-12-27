Added an opt-in ``--config=scudo`` Bazel configuration for building Envoy with the Scudo hardened
allocator on Linux x86-64 with Clang. In this configuration, allocator-specific heap statistics
and fixed-heap resource pressure report zero.

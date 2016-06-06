# BACS project structure

## 3rd party dependencies
- http://www.boost.org main C++ library
- https://github.com/google/protobuf main serialization library
- http://www.grpc.io main RPC library
- http://xmlrpc-c.sourceforge.net/ additional RPC library for compatibility

## External dependencies
- https://github.com/bunsanorg/pm package manager
- https://github.com/bunsanorg/broker load distribution
- https://github.com/bunsanorg/yandex_contest_invoker sandboxing library

## Internal services
- https://github.com/bacsorg/archive problem archive service
- https://github.com/bacsorg/statement_provider statement service

## Internal libraries
- https://github.com/bacsorg/common common API classes and helpers
- https://github.com/bacsorg/problem basic problem API
- https://github.com/bacsorg/system basic system utilities
- https://github.com/bacsorg/problem_single **bacs/problem/single** API extension
- https://github.com/bacsorg/system_single **bacs/problem/single** implementation
- https://github.com/bacsorg/problems projects that pulls all extensions together to be used as dependency proxy
- https://github.com/bacsorg/repository repository basic packages

## API
- https://github.com/bacsorg/external gRPC-based API

## Utilities
- https://github.com/bacsorg/benchmark load tester for frontend
Spring Data GemFire 1.3.0 introduces annotation support to simplify working with [GemFire Function Execution](http://pubs.vmware.com/vfabricNoSuite/topic/com.vmware.vfabric.gemfire.7.0/developing/function_exec/chapter_overview.html). GemFire provides classes to implement and register Functions deployed to cache servers that may be invoked remotely by member applications, typically cache clients. Functions may execute in parallel, distributed among multiple servers, combining results in a map-reduce pattern, or may be targeted to a single server. A Function execution may be also be targeted to a specific region. 

GemFire's native function execution framework provides APIs to support remote execution within various defined scopes (region, member groups, servers, etc.), the ability to aggregate results, along with runtime options. The implementation and execution of remote functions, as with any RPC protocol, requires some boilerplate code. Spring Data GemFire, true to Spring's core value proposition, aims to hide the mechanics of remote function execution and allow developers to focus on POJO programming and business logic. To this end, Spring Data GemFire introduces annotations to declaratively register methods as functions, and invoke them remotely via annotated interfaces.

## Implementation vs Execution

There are two primary concerns to address. First is the function implementation (server) which must interact with the [FunctionContext](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/FunctionContext.html) to obtain the invocation arguments, the [ResultsSender](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/ResultSender.html) and so on. The function typically accesses the    Cache and or Region and is typically registered with the [FunctionService](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/FunctionService.html) under a unique Id. 

The application invoking a function (the client) does not depend on the implementation. To invoke a function remotely, the application instantiates an [Execution](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/Execution.html) providing the function ID, invocation arguments, the function target or scope (region, server, servers, member, members). If the function produces a result, the invoker uses a [ResultCollector](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/ResultCollector.html) to aggregate and acquire the execution results. In certain scenarios, a custom ResultCollector implementation is required and may be registered with the Execution. 

*NOTE: 'Client' and 'Server' are used here in the context of function execution which may have a different meaning then client and server in a client-server cache topology. While it is common for a member with a Client Cache to invoke a function on one or more Cache Server members it is also possible to execute functions in a peer-to-peer configuration*

## Server Side Requirements

GemFire provides a [Function](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/Function.html) interface to implement a function which is executed via

       void execute(FunctionContext functionContext)  


The [FunctionContext](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/FunctionContext.html) provides runtime context including the client's calling arguments and a ResultSender interface to send results back to the client. Additionally, if the function is executed on a Region, the FunctionContext is an instance of [RegionFunctionContext](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/execute/RegionFunctionContext.html) which provides additional context such as the target Region and any Filter (set of specific keys) associated with the Execution. If the Region is a Partition Region, the function should use the [PartitonRegionHelper](http://www.vmware.com/support/developer/vfabric-gemfire/700-api/com/gemstone/gemfire/cache/partition/PartitionRegionHelper.html) to extract only the local data. 

In keeping with Spring's core values, it should be possible for a developer to write a simple POJO and have the Spring container bind one or more of it's methods to a Function. The signature for a POJO method targeted for a function must generally conform to the the client's execution arguments. However, in the case of a region execution, the region data must also be provided (presumably to be the local data if the region is a partition region). Additionally the method may require the filter that was applied, if any.

This suggests that the client and server may share a contract for the calling parameters but that the method signature may contain additional information provided by the FunctionContext. One possibility is that the client and server share a common interface, but this is not required. The only constraint is that the method signature includes the same sequence of calling arguments once the additional parameters are resolved. For example, suppose the client provides a String and int as the calling arguments:

      Object[] args = new Object[]{"hello", 123}

Then the Spring container should be able to bind to any method signature similar to the following. Let's ignore the return type for the moment:
 
        public Object method1(String s1, int i2) {...}
        public Object method2(Map<?,?> data, String s1, int i2) {...}
        public Object method3(String s1, Map<?,?>data, int i2) {...}
        public Object method4(String s1, Map<?,?> data, Set<?> filter, int i2) {...}
        public void method4(String s1, Set<?> filter, int i2, Region<?,?> data) {...}

The general rule is that once any additional arguments, i.e., region data and filter, are resolved the remaining arguments must correspond exactly to the expected calling parameters. 

The method's return type must be void or a type that may be serialized (either java.io.Serializable, DataSerializable, or using PDX). The latter is also true of the calling arguments. The Region data should  normally specified as a Map but may also be of type Region if necessary. 

## Server Side Annotations

A POJO targeted for functions uses annotations as illustrated by the following example:

     public class MyFunctions {

            @GemfireFunction
            public String function1(String s1, @RegionData Map<?,?> data, int i2) {
                 ...
            }

            @GemfireFunction("myFunction", HA=true, optimizedForWrite=true)
            public void function2(String s1, @RegionData Map<?,?> data, int i2, @Filter Set<?> keys) {
                ...
            }

            @GemfireFunction
            public List<String> functionWithContext(FunctionContext functionContext) {
                ...
            }
     } 




 

  
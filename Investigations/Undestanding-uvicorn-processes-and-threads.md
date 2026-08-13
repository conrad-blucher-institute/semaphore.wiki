There is a lot going on with processes and threads with Python, uvicorn, and FastAPI and it is important for us to understand how this works to make good decisions regarding our code and how we configure these things.

# Uvicorn and FastAPI

First things first, here are the things that get into play in our current setup:

1. uvicorn:  this is the python library that we invoke and that implements a web server.  this is the code that knows how to accept incoming network connections and parse the request into an  HTTP request object.  uvicorn hands down the actual processing of the request to FastAPI.
2. FastAPI: identifies the python function (endpoint) to invoke based on the routes specified in our API.  It invokes that function then sends the response back to unicorn and uvicorn translated the response back into HTTP bytes and sends them back on the original connection.
3. Our code: these are the functions we defined as endpoints.  In our current code, they are defined as `async def`, which is actually a bad thing (more on this below).

# How threads and processes are created and blocked when an API request comes in

Below is a high level view of how uvicorn decide where requests are processed.

```mermaid
flowchart TD
    U[Uvicorn] --> EL[Event loop<br/>single dedicated thread]
    EL -->|def route: offload| TP[Thread pool<br/>runs all def endpoints]
    EL -->|async def route: runs inline| SL[endpoint runs on event loop thread]
```
So basically, if the endpoints are not defined as async, the event loop is never used and all execution happens on threads from the thread pool.  Note that this happens *per process*. So when we tell uvicorn to use 8 workers, we actually start 8 independent processes that all look like above.

A couple of really important points:

1. All python bytecode is only ever run a single thread inside a python process.  This is done using a mutex called the Global Interpreter Lock (GIL).  So even in a process is running multiple threads, python code can only be processed sequentially on the GIL and each thread must wait for the GIL before it can execute python code. This is true of any python code running on any thread. For example, all python code is executing in the thread pool competes for the GIL and competes with the event loop thread for the GIL.
2. The GIL is smart enough that, when code is blocking because of I/O (e.g., database calls) it releases the GIL from the code executing the blocking code and allows code from another thread to acquire it and start exeucting.

Now let's look at an example of what happens when we get concurrent requests coming into our API under various scenarios. First, a couple of steps that happen regardless of the scenario:

1. uvicorn main:app is run -->  this starts a python process. uvicorn executes on one thread in this process and starts an event loop on that thread. Let's call it the ELT (for event loop thread). The event loop is what allows uvicorn to give the impression that it is processing multiple requests concurrently.
2. Since we use FastAPI, uvicorn invokes FastAPI.  FastAPI creates a thread pool to process concurrent requests in parallel. These are worker threads inside the python process. This means that any python code on any of these threads must acquire the GIL before it can execute.

## If the endpoints are defined as `def` not `async def`

In this case :

3. A request R1 comes in.  Since the route is defining as `def` in this scenario, uvicorn does not use the ELT to process that request. Instead it hands it to FastAPI which schedules the call on the thread pool and the ELT is free again to accept more requests. 
4. Another request R2 comes in.  Same thing happens, the call is handed to the thread pool.

At this point ELT is free and is just waiting for FastAPI to provide it with responses to send back.  Now the thread pool is going to pick up the handoffs from uvicorn:

1. one thread T1 picks up request R1, acquires the GIL on the process and starts running the endpoint function.
2. Another thread T2 picks up R2 but it has to wait on the GIL to start executing the endpoint function.
3. T1 either hits a blocking I/O call (our call to the DB) or has run long enough that the interpreter forces it to pause and hands off the GIL to T2.
4. T2 then hits a blocking I/O call and the interpreter hands back the GIL to T1 to let it finish.

Note that during all this time uvicorn and the event loop are also competing for the GIL

5. Finally both T2 and T1 are done.

Key takeaway: all requests are executed by the thread pool and the blocking calls are handled fairly graciously by the python interpreter which lets other python code execute while the calls are blocking.

## If the endpoints are defined as `async def` but the code is not async all the way down

In this case:

3. A request R1 comes in.  Since the route is defining as `async def`, uvicorn runs that process on the ELT. However, the endpoint never awaits anything, so the the code runs all the way on the event loop thread never relinquishing it even when blocking
4. At this point, the entire event loop is frozen:  it cannot accept any new connection or process any other code from any other request.

Key takeaway: this is  worse than the first scenario because the requests never have the chance to get any parallelism execution.

## If the endpoints are defined as `async def` and the code is async all the way down

3. A request R1 comes in.  Since the route is defining as `async def`, uvicorn runs that process on the ELT. 
4. Another request R2 comes in. The connection is accepted, but the ELT is busy so request B has to wait.
5. R1's processing hits a blocking call (await call). The ELT is freed up and picks up request B.
6. Request B hits a blocking call.  The ELT is freed up and A can finish.
7. B can finish.

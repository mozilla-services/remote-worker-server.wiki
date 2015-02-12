*Remote worker server* is a service that enable you to run Gecko worker remotely on a gecko headless sandbox in the cloud and communicate with it through a websocket.

.. contents:: :depth: 2

Authentication
==============

Use the OAuth token with this header:

::

    Authorization: Bearer <oauth_token>

:note:
    This approach is straightforward, but implies the *remote worker server* API to
    check the token on the FxA server at each request. However the FxA team told us
    it is the way to go as they handle caching on their side.


**Obtain the token**

* Navigate the client to ``/v1/fxa-oauth/login?redirect=<callback_url>``. There the client will be redirected to a login form on the FxA content server
* After submitting the credentials on the login page, the client will be redirected
  to ``<callback_url><oauth-token>``. The app can then use this token.

**remote worker server scope**

The *remote worker server* API will eventually have to handle a dedicated OAuth scope (e.g.
``remote-worker-server``).

So far the FxA server only handles the ``profile`` scope.

API
===

GET /
-----

The returned value is a JSON mapping containing:

- ``hello``: the name of the service (``"remote-worker-server"``)
- ``version``: complete version (``"X.Y.Z"``)
- ``url``: absolute URI (without a trailing slash) of the API (*can be used by client to build URIs*)
- ``eos``: date of end of support in ISO 8601 format (``"yyyy-mm-dd"``, undefined if unknown)
- ``documentation``: Service Documentation URL.


GET /__heartbeat__
------------------

Return the status of each service the *remote-worker-server* depends on. The returned value is a JSON mapping containing:

- ``pubsub`` true if operational
- ``gecko-cluster`` true if operational

Return ``200`` if the connection with each service is working properly and ``503`` if something doesn't work.


POST /workers
-------------

**Requires an FxA OAuth authentication**

This is the endpoint to create a new remote worker.

Request body
::::::::::::

The POST body is a JSON mapping containing:

- ``source``: worker js source file URL

Response body
:::::::::::::

The POST response body give you all the information about your new worker.
A success response is ``202 Accepted`` with the following JSON mapping:

- ``id``: The worker identifier
- ``endpoint``: The location of the worker messaging websocket channel endpoint.

Example
:::::::

.. code-block:: bash

    http POST http://localhost:6000/v1/workers \
        source=http://localhost:6000/static/demo-worker.js
        Authorization: Bearer <oauth_token>

    POST /v1/workers HTTP/1.1
    Accept: application/json
    Accept-Encoding: gzip, deflate
    Content-Length: 27
    Content-Type: application/json; charset=utf-8
    Host: localhost
    User-Agent: HTTPie/0.8.0

    {
        "source": "http://localhost:6000/static/demo-worker.js"
    }

    HTTP/1.1 202 Accepted
    Connection: keep-alive
    Content-Length: 614
    Content-Type: application/json; charset=utf-8
    Date: Thu, 12 Feb 2015 11:42:39 GMT

    {
        "id": "'2257ce8e78a74cbabac6721e2fb9ef16'",
        "endpoint": "ws://localhost:6000/v1/websocket"
    }


Websocket protocol
------------------

At some point the client and the worker eventually connects the communication channel.

Here is the defined handshake protocol that let both the worker and the client knows they are ready to talk together.

Handshake
:::::::::

When the client connects the websocket it sends the::

    {
        "messageType": "hello",
        "workerId": "''<worker_id>''",
        "action": "client-hello"
    }


When the gecko worker connects the worker channel, it sends the::

    {
        "messageType": "hello",
        "workerId": "''<worker_id>''"
        "action": "worker-hello"
    }

Progress
::::::::

The state of the communication channel change from:

 - ''init'': When nobody is connected
 - ''connecting'': When one of the party (worker or client) is connected
 - ''connected'': When both parties are connected

Each time the state change, parties receive the following stanza::

    {
        "messageType": "progress",
        "workerId": "''<worker_id>''",
        "status": "init|connecting|connected"
    }

Data channel
::::::::::::

When the state is "connected" the communication channel starts to work with this stanza::

    {
        "messageType": "data",
        "workerId": "''<worker_id>''",
        "data": "abcd"
    }

Any messages from the client is send to the worker and any messages from the worker is send to the client.

Termination and errors
::::::::::::::::::::::

I case an error occured, the following stanza is sent::

    {
        "messageType": "terminated",
        "workerId": "''<worker_id>''",
        "reason": "closed"
    }

Termination reasons
:::::::::::::::::::

==================   ======    ======    ==============================================
    Reason           Client    Worker                    Note
==================   ======    ======    ========================================
client-timeout       √                   The handshake has timed out (The
                                         client has exceeded the supervisory timer)
worker-timeout                 √         The handshake has timed out (The
                                         worker has exceeded the supervisory timer)
timeout              √         √         The handshake has timed out (Both client and
                                         worker have exceeded the supervisory timer)
client-cancel        √                   The client has cancelled a pending 
                                         handshake.
client-closed        √                   The client WSS connection closed unexpectedly.
worker-closed                  √         The worker connection closed unexpectedly.
worker-unknown                 √         The indicated worker id does not exist.
==================   ======    ======    ==============================================

After a termination standza the worker is killed and the websocket is closed.


Timer supervision
:::::::::::::::::

Supervisory Timer
~~~~~~~~~~~~~~~~~

After a ``POST /workers`` is made the server starts a 10 seconds supervisory timer

* If the client does not connect and send a "hello" in this time period,
  the server considers the handshake to be failed. The worker, if connected,
  will receive a "progress"/"terminated" message with a reason of "timeout".
* If the worker does not connect and send a "hello" in this time period,
  the server considers the handshake to be failed. The client, if connected,
  will receive a "progress"/"terminated" message with a reason of "timeout".

This page describes work-in-progress. The functionality described here has
not been merged into the master branch yet. A preview is
[available](https://github.com/daniel-pittman/razor-server/tree/santa-gives-you-basic-rbac-with-shiro)

***

Architecturally, the Razor server is a fairly standard web service,
consisting of the web server itself (embedded in Torquebox) and the
PostgreSQL database; as such, access to these components can be secured by
the usual means of operating system security.

Over the network, Razor exposes a RESTful API via HTTP; the API actually
consists of two parts: one, mapped underneath `/api` meant to control the
provisioning process to which administrators connect to create policies,
view node information, etc. the other, mapped underneath `/svc` for
communication between nodes and the server. By its very nature, the latter
can only be secured by restricting access to the `/svc` URL space on the
server at the network level.

The management API underneath `/api` is secured with
[basic HTTP authentication](http://en.wikipedia.org/wiki/Basic_access_authentication).

Since the username and password are sent in the clear in HTTP headers, it
is crucially important that access to `/api` only happens via HTTPS. The
[Torquebox documentation](http://torquebox.org/documentation/3.0.1/production-setup.html#ssl-configuration)
has details on how to configure that.

Authentication information is configured in `shiro.ini` in the server's
root directory. The configuration format is described in the
[Shiro documentation](http://shiro.apache.org/configuration.html).

You can also find some example shiro configuration files for interfacing to external data sources such as Active Directory or a JDBC supported database in the distribution.

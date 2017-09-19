Normally you use the `wr` sub-commands on the command line or status web interface to interact with wr's job queue.
Alternatively you could write your own clients in go, using the jobqueue API directly. This would give you the maximum performance and the full feature set.

For clients written in other languages, however, you can use wr's REST API, sending and receiving JSON over HTTP. The REST API is quite limited at the moment. If you find you need more functionality, please submit an issue.

# Quick Start

Add a job to the queue:

``` console
$ wr manager start
info: wr manager started on vr-2-2-02:46407, pid 9046
info: wr's web interface can be reached at http://localhost:46408
$ curl -H "Content-Type: application/json" -X POST -d '[{"cmd":"sleep 5 && echo mymsg && false","rep_grp":"myid"}]' http://localhost:46408/rest/v1/jobs/?cwd=/tmp

```

[ 5 seconds later... ]

Get the status of a particular job:

``` console
$ curl http://localhost:46408/rest/v1/jobs/myid?std=true

```

-or-

``` console
$ curl http://localhost:46408/rest/v1/jobs/?std=true

```
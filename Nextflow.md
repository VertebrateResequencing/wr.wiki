https://www.nextflow.io is a workflow runner like wr. You might want to use it because of it's easy to write and powerful DSL which can describe workflows in a sharable format. wr, on the other hand, has no native workflow description language; instead you figure out what commands you want to run as part of your workflow yourself, and add them to wr.

While nextflow has comprehensive support for a wide variety of platforms on which to execute your workflows, there is room for improvement in 2 areas:

1. When using an LSF cluster, Nextflow does not create job arrays, nor does it re-use job slots. This means on a contended cluster, there may be efficiency issues, and your jobs may take time to get scheduled. Each time one of the processes in your workflow completes, you may have to wait again before the next one is scheduled.
2. Native OpenStack support has not been implemented. The Kubernetes support can be used instead, but this does not support S3, and so you must also set up shared storage for Nextflow state. Furthermore, there are no satisfactory solutions for easily deploying a kubernetes cluster in OpenStack that can auto scale up and down, meaning resources may be wasted while your workflow does little or when it has completed.

wr has excellent LSF and OpenStack support, solving the above issues.

Thus, it is desirable to have Nextflow use wr as an execution backend to run your Nextflow workflows in an LSF cluster or in an OpenStack environment where there is also an S3-compatible object store available.

Support for wr in Nextflow is still being developed and not yet in a release version of Nextflow. However the work is functional and feature complete. You can use it right now by building Nextflow from [this repository](https://github.com/sb10/nextflow/tree/nf-wr). Just clone it, checkout the `nf-wr` branch, and run `make compile && make pack && make install`. The usable executable will be inside `build/releases/` and be named `nextflow-[...]-all`, where [...] is variable.

## Getting Started

## Using it with LSF

## Using it with OpenStack
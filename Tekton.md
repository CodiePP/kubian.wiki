Tekton [homepage](https://tekton.dev/)

from their [documentation](https://tekton.dev/docs/installation/pipelines/) these steps are minimally required:

* install [metrics server](https://github.com/kubernetes-sigs/metrics-server)
* install Tekton pipelines: `kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml`
* prepare a demo _task_ and run it using a _taskrun_

additional setup is necessary for running [triggers](https://tekton.dev/docs/installation/triggers/).
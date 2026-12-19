# Findings — Part 4 debug lab
 
Status: 5 defects fixed, 1 (reporter) unresolved. Where I did not capture the
original symptom, I say so instead of reconstructing output.
 
Recording: `part4-session.log`.
 
---
 
## Defect 1 — Every container: CreateContainerConfigError (runAsNonRoot with a named user)
 
**Symptom:**
 
```
$ kubectl -n debug-lab get pods,job
pod/backend-7948fd6b4b-48ghg    0/1   CreateContainerConfigError   0   55s
pod/gateway-76cf777d58-ff5mn    0/1   CreateContainerConfigError   0   55s
pod/metrics-57db566f75-8mtt7    0/1   CreateContainerConfigError   0   55s
pod/migrate-dldbn               0/1   CreateContainerConfigError   0   54s
pod/reporter-6f8bff6b8d-xznzz   0/1   CreateContainerConfigError   0   55s
pod/worker-5fcd6b9b6b-pgdgj     0/1   CreateContainerConfigError   0   55s
 
$ kubectl -n debug-lab get events --sort-by=.lastTimestamp | tail -30
Warning  Failed  pod/metrics-57db566f75-8mtt7  Error: container has runAsNonRoot and image has non-numeric user (nonroot), cannot verify user is non-root (...)
```
 
`kubectl logs` returned only "waiting to start: CreateContainerConfigError".
 
**Cause:** The templates set `runAsNonRoot: true`, but the image declares its user
by name (`nonroot`). The kubelet cannot prove a named user is not UID 0, so it
refuses to create the container.
 
**Fix:** Added `common.runAsUser: 65532` in `values.yaml` and
`runAsUser: {{ .Values.common.runAsUser }}` to the container securityContext of
all six templates (backend, gateway, metrics, worker, reporter, migrate-job).
I kept `runAsNonRoot: true`; removing it would hide the symptom and weaken the
security posture.
 
**How I found it:** `get pods,job` showed the same status on every pod, so the
cause was shared. `kubectl describe pod` showed no events for it, so I read
`get events --sort-by=.lastTimestamp`, which printed the exact kubelet message.
Reset and reinstall were needed afterwards because a Job pod template is immutable.
 
---
 
## Defect 2 — Port mismatch: app listens on 8081, chart assumed 8080
 
**Symptom:** After Defect 1, pods were `Running` but `0/1` Ready:
 
```
pod/backend-794c558bfb-jvn7l    0/1   Running   0   73s
pod/gateway-7d4f69bfb-p8ccm     0/1   Running   0   73s
pod/metrics-59b65d565-dwsv4     0/1   Running   0   73s
pod/reporter-689754d5bb-tmdh5   0/1   Running   0   73s
 
$ kubectl -n debug-lab logs pod/backend-794c558bfb-jvn7l
... starting: mode=api pod=backend-794c558bfb-jvn7l listening on :8081 (image default is 8081; set PORT to override)
```
 
**Cause:** `common.port` was 8080, which feeds `containerPort`, the readiness
probes and the Service `targetPort`. The process listens on 8081, so probes and
Services hit a closed port.
 
**Fix:** `common.port: 8081` in `values.yaml`. Everything else follows that value.
Service ports (backend 8080, gateway 80, reporter 8080) are unchanged because the
gateway `BACKEND_URL` and `verify` use them. The alternative was setting
`PORT=8080` on every workload; changing one value is simpler.
 
**How I found it:** Pods were Running but not Ready, so the process was alive and
the probe was failing. I read the startup log line, which states the listen port.
 
---
 
## Defect 3 — Worker CrashLoopBackOff: read-only root filesystem
 
**Symptom:**
 
```
pod/worker-85c774d568-c6j2s   0/1   CrashLoopBackOff   3 (30s ago)   73s
 
$ kubectl -n debug-lab logs -l app=worker --previous --tail=30
FATAL: worker could not initialise its cache: mkdir /var/cache/app: read-only file system — the process needs a writable directory at /var/cache/app (mount a volume there, or set CACHE_DIR)
 
$ kubectl -n debug-lab describe pod -l app=worker | grep -A8 "Last State"
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
```
 
**Cause:** Every container has `readOnlyRootFilesystem: true`, but the worker needs
to create `/var/cache/app`.
 
**Fix:** In `templates/worker.yaml`, added an `emptyDir` volume `cache` and a
`volumeMounts` entry at `/var/cache/app` on the worker container. I kept the
read-only root filesystem. `CACHE_DIR` would still need a writable path.
 
**How I found it:** `logs --previous` by label (pod names change per rollout).
My first edit added the volume but not the mount. I caught that with:
 
```
$ kubectl -n debug-lab get deploy worker -o jsonpath='{.spec.template.spec.volumes}{"\n"}{.spec.template.spec.containers[0].volumeMounts}{"\n"}'
[{"emptyDir":{},"name":"cache"}]
<blank>
```
 
After adding the mount the output was
`[{"mountPath":"/var/cache/app","name":"cache"}]` and the worker went `1/1 Running`.
 
---
 
## Defect 4 — Migration Job: invalid restartPolicy
 
**Symptom:** **Not captured.** I fixed this from reading the YAML before running
`./scenario.sh up` the first time, so I never saw the helm error.
 
**Cause:** `templates/migrate-job.yaml` sets `restartPolicy: Always`. A Job only
allows `Never` or `OnFailure`, so the API server rejects the Job and the install
is partial.
 
**Fix:** `restartPolicy: OnFailure`. Afterwards the Job completed:
 
```
job.batch/migrate   Complete   1/1   6s
$ kubectl -n debug-lab logs job/migrate
... migration starting (app=migrate, 2s of very important work)
migration complete
```
 
**How I found it:** Reading the chart. This is the weakest entry here, because I
have no failing output.
 
---
 
## Defect 5 — Reporter never Ready (PARTLY FIXED, ROOT CAUSE NOT FOUND)
 
**Symptom:**
 
```
./scenario.sh verify
  FAIL  deployment reporter: 0/1 ready
  FAIL  reporter /report does not return a pod count
 
reporter log, repeating every ~10s:
pod list failed: parse pod list: unexpected end of JSON input
GET /healthz -> 503
Readiness probe failed: HTTP probe failed with statuscode: 503
```
 
**Cause:** One cause found, one not.
 
Found: the RoleBinding `reporter-read` bound ServiceAccount `default`, but the
reporter pod runs as `reporter`. Not captured as a symptom (fixed from reading
the YAML). Afterwards
`kubectl auth can-i list pods --as=system:serviceaccount:debug-lab:reporter`
returned `yes` and `verify` passes the ServiceAccount check.
 
Not found: why the reporter still fails with `unexpected end of JSON input`.
 
**Fix:** RoleBinding subject changed to `reporter` in `templates/rbac.yaml`.
That does not turn the reporter Ready, so this defect is not resolved.
 
**How I found it, and what I ruled out (all with commands I ran):**
 
- **Missing `watch` verb (false lead, reverted).** `can-i watch` was `no`, and an
  in-cluster curl with the reporter's token returned `list=200 watch=403`. I added
  `watch`; `can-i watch` became `yes`, but the reporter logs were identical.
  `strings` on the binary shows it requests
  `/api/v1/namespaces/%s/pods?limit=100` with no watch, so it is not needed.
  I reverted it to `get, list`.
- **Network/DNS/TLS.** strace of PID 1 from an ephemeral debug container showed
  resolution of `kubernetes.default.svc`, a connect to `10.96.0.1:443`, and TLS
  data exchanged. strace cannot see inside TLS, so I do not know what body came back.
- **Filesystem writes.** 20s strace of openat/mkdirat/write: 43 lines,
  0 EROFS/EACCES/EPERM.
- **Environment.** `NAMESPACE=debug-lab` present, token projected, no
  NetworkPolicy or ResourceQuota (`kubectl get networkpolicy,resourcequota,limitrange`
  listed only the LimitRange).
- **Pod list size** from the reporter's identity: 44,256 bytes. The namespace was
  polluted with stale ReplicaSet pods and debug leftovers. I did not prove this
  matters.
- Some tests I ran were flawed. BusyBox `wget` failed TLS (alert 47) and my debug
  shell got "Permission denied" on the token because it ran as a different user.
  I do not treat either as evidence.
 
**What I would do next:**
 
1. Reset and reinstall cleanly (about 6 pods), then compare the pod-list byte
   count and the reporter result, to test whether the app mishandles a large or
   cut-off body.
2. Run with `GODEBUG=http2debug=2` and read the response status and DATA frame
   sizes from the reporter's own logs.
3. Check token readability for UID 65532. Start a debug container with
   `runAsUser: 65532`, and try `fsGroup: 65532` on the reporter pod.
4. Compare the response from `kubectl proxy` to isolate cluster-side from app-side.
 
---
 
## Defect 6 — Config fixes made from reading values.yaml (symptoms not captured)
 
**Symptom:** **Not captured** for either item below. I changed them before seeing
the failure.
 
**Cause and fix:**
 
- **Gateway `BACKEND_URL`** pointed at `http://backend.default.svc:8080`, but the
  backend runs in `debug-lab`. Changed to `http://backend.debug-lab.svc:8080`.
  Evidence the fix works: `verify` shows `PASS gateway /status reports backend=ok`.
- **Metrics CPU** was `requests: 2`, `limits: 4`, but
  `cluster-state/limits.yaml` caps each container at `cpu: "1"`. Changed to
  `50m` / `200m` like the other workloads. I never saw the rejection because my
  LimitRange was missing at the time (see below), so I cannot show the error.
 
**How I found it:** Reading `values.yaml` against `cluster-state/limits.yaml`.
 
---
 
If you ran out of time on any defect, say so here and describe what you would
have tried next — that section is read carefully and counts in your favour.
 
**Where I ran out of time:** the reporter (Defect 5). I spent most of the session
on it and did not find the root cause. See "What I would do next" above.
 
**Count caveat:** I touched more than six changes (restartPolicy, runAsNonRoot,
port, worker mount, RBAC subject, BACKEND_URL, metrics CPU). I do not know which
the lab counts as separate defects, so I list one entry per root cause I found.
 
**Lab quirk worth knowing:** after `./scenario.sh reset`, the first `up` fails on
`cluster-state/limits.yaml` ("namespaces debug-lab not found"), because
`kubectl apply -f cluster-state/` processes files alphabetically and applies the
LimitRange before the namespace. I did not modify `cluster-state/`; a second
`up` applies it.
 
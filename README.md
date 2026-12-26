# NGINX releases with Argo CD, Argo Rollouts and Istio

- **Argo CD** copies the `nginx/` folder from Git to the cluster.
- **Argo Rollouts** releases a new version in steps and sets the traffic weights.
- **Istio** splits the traffic and encrypts it (STRICT mTLS).
- **Prometheus** collects the error numbers. **Kiali** draws them as a map.

`steps/` holds ready-made files for the migration and practice releases. Argo CD does not read it.

## Release a new version
1. Add `nginx/configmap-<version>.yaml` with a new name. Keep the old ones: rollback needs them.
2. In `nginx/rollout.yaml`, change the three lines marked `RELEASE`.
3. Commit and push. Do not edit the weights in `virtualservice.yaml`.

## Commands (on the AWS server)
| Task | Command |
|---|---|
| Watch | `kubectl argo rollouts get rollout nginx -n nginx-demo --watch` |
| Approve | `kubectl argo rollouts promote nginx -n nginx-demo` |
| Abort | `kubectl argo rollouts abort nginx -n nginx-demo` |
| See error checks | `kubectl get analysisrun -n nginx-demo` |

## Roll back
An abort, by you or by the error check, sends all traffic to the old version.
Git still asks for the bad version, so also run `git revert <commit>` and push.

## The automatic check
After `steps/part4` is applied, a release fails if 5% or more of the new version's requests
return a 5xx error. It needs traffic: with none, the release pauses and waits for you.

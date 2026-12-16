# ArgoCD Custom Health Checks & Three Sync Policies Following Kubernetes-Native GitOps Practices 

Challenge covering a custom Lua health check in ArgoCD, plus automatic sync, self-heal and auto-prune. 
## 1. Create the application

| Field | Value |
|-------|-------|
| Application Name | `health-check-app` |
| Project | `default` |
| Sync Policy | Manual |
| Sync Options | Auto-create Namespace |
| Repository URL | `<Gitea URL>/bob/gitops-argocd.git` |
| Path | `./health-check` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `health-check` |

![App created](images/01-app-created.png)

## 2. Sync the app and spot the problem

After a manual sync the app is **Healthy**.

![Synced and healthy](images/02-synced-healthy.png)

The `moving-shapes-colors` ConfigMap defines 5 shapes, but the UI only shows 4.

![Four shapes in UI](images/03-ui-four-shapes.png)

`TRIANGLE_COLOR` is `white`, so the triangle is invisible on the white background.

![ConfigMap](images/04-configmap-triangle-white.png)

## 3. Add a custom health check

Goal: mark the app **Degraded** with the message `Use any color other than white` when `TRIANGLE_COLOR` is white.

`patch.yaml`:

```yaml
data:
  resource.customizations.health.ConfigMap: |
    hs = {}
    hs.status = "Healthy"
    if obj.data and obj.data.TRIANGLE_COLOR == "white" then
      hs.status = "Degraded"
      hs.message = "Use any color other than white"
    end
    return hs
```

```bash
kubectl patch configmap argocd-cm -n argocd --patch-file patch.yaml
```

![Patch applied](images/05-patch-argocd-cm.png)

## 4. Refresh the app

Status is now **Degraded**, because the Lua script returns that status for a white triangle.

![Degraded](images/06-app-degraded.png)

## 5. Fix the color in Git

In `gitops-argocd`, edit `health-check/configmap.yml`, set `TRIANGLE_COLOR` to `red` and commit.

![Edit in Gitea](images/07-gitea-edit-configmap.png)

Sync from the UI with **Prune** and **Force** enabled. The app is **Healthy** again.

![Sync with prune and force](images/08-sync-prune-force.png)

The sync policy is still manual at this point.

## 6. Enable auto-sync

UI: **App Details → Sync Policy → Enable Auto-Sync**, or CLI:

```bash
argocd app set health-check-app --sync-policy=auto
```



## 7. Test auto-sync

Before: 1 pod.

![Before](images/10-before-one-pod.png)

Change `replicas` in `health-check/deployment.yml` from `1` to `2` and commit.

![Replicas edit](images/11-deployment-replicas-edit.png)

ArgoCD syncs automatically and the new pods appear.

<img width="1652" height="726" alt="Screenshot 2026-12-16 144810" src="https://github.com/user-attachments/assets/dc3df0b6-57a8-4146-b6d9-54bedeaa479b" />


## 8. Enable self-heal

UI: **App Details → Sync Policy → Self Heal → Enable**, or CLI:

```bash
argocd app set health-check-app --self-heal
```

![Self-heal enabled](images/13-self-heal-enabled.png)

## 9. Test self-heal

```bash
kubectl -n health-check delete svc --all
```

ArgoCD recreates the deleted service.
<img width="1877" height="946" alt="Screenshot 2026-12-16 144745" src="https://github.com/user-attachments/assets/30a4b2a2-4ff9-47ff-896a-50e0524853fb" />
 Observe that the service was automatically created back few seconds ago


## 10. Enable auto-prune and test it

Enable **Prune Resources** in the Sync Policy (or `argocd app set health-check-app --auto-prune`), then delete `health-check/service.yaml` from the Git repo.

![service.yaml deleted in Git](images/15-service-yaml-deleted-in-git.png)

After a few minutes ArgoCD removes the service from the cluster too.
<img width="1645" height="591" alt="Screenshot 2026-12-16 145149" src="https://github.com/user-attachments/assets/2cb181c3-886b-486b-995d-d0d34518bebb" />



## Summary

| Feature | What it does | Test |
|---------|--------------|------|
| Custom health check | Marks the app Degraded when `TRIANGLE_COLOR` is white | Patch `argocd-cm` |
| Auto-sync | Applies Git changes automatically | Change replicas in Git |
| Self-heal | Reverts manual changes in the cluster | `kubectl delete svc` |
| Auto-prune | Deletes cluster resources removed from Git | Delete `service.yaml` in Git |

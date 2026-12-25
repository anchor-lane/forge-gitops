# forge-gitops

What Argo CD deploys for services created from [Anchorlane](https://github.com/anchor-lane/anchorlane)
golden-path templates ([ADR 0007](https://github.com/anchor-lane/anchorlane/blob/main/docs/adr/0007-service-delivery-gitops-repo.md)).

```
<env>/<name>/config.yaml   # name, team, repoURL, chartPath, targetRevision
<env>/<name>/values.yaml   # Helm values (service contract); CI updates image.tag
```

The `services` ApplicationSet turns each folder into the Argo CD Application `<name>-<env>`
in namespace `<team>-<env>`, restricted by the `services` AppProject.

- **Add a service:** a template run opens a PR here (`add-<name>-dev`).
- **Deploy a new version:** the service's CI sets `image.tag` in `dev/<name>/values.yaml`.
- **Promote:** copy `dev/<name>/` to `prod/<name>/` in a PR.
- **Remove:** delete the folder; Argo CD prunes the Application.

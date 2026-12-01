# gitops-demo
gitops-demo repo for argocd labs

Desired state for the GitOps with ArgoCD, ArgoCD deploys from this repo

apps dir - Plain kubernetes manifests
helm - helm charts
kustomize - kustomize layers for base and overlays for dev,prod
Rule - change this repo to change the cluster


```
.
├── applications
│   └── nginx
├── helm
│   └── nginx-chart
│       └── .gitkeep
├── kustomize
│   ├── base
│   │   └── .gitkeep
│   └── overlays
│       ├── dev
│       │   └── .gitkeep
│       └── prod
│           └── .gitkeep
└── README.md
```


9 directories, 5 files

# openhands-gitops
#Deploying OpenHands on OpenShift via ArgoCD/GitOps
##**Step 1: Create the Git Repository Structure
Full Structure Reference

openhands-gitops/
├── base/
│   ├── namespace.yaml
│   ├── pvc.yaml
│   ├── configmap.yaml
│   ├── sealed-secret.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── route.yaml
│   └── kustomization.yaml
└── overlays/
    └── dev/
        ├── kustomization.yaml
        └── patches/
            └── configmap-patch.yaml

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 1: Clone Your Repo & Create Directories

# Clone your new GitHub repo
git clone https://github.com/<your-username>/openhands-gitops.git
cd openhands-gitops

# Create the directory structure
mkdir -p base
mkdir -p overlays/dev/patches

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 2: Create the Base Files

2a. base/namespace.yaml

cat > base/namespace.yaml << 'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: openhands
EOF

2b. base/pvc.yaml

cat > base/pvc.yaml << 'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: openhands-pvc
  namespace: openhands
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
EOF

2c. base/configmap.yaml

cat > base/configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: openhands-config
  namespace: openhands
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
EOF

2d. base/sealed-secret.yaml

cat > base/sealed-secret.yaml << 'EOF'
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: openhands-secret
  namespace: openhands
spec:
  encryptedData:
    # Replace with your actual sealed/encrypted values
    API_KEY: "<sealed-value>"
    DB_PASSWORD: "<sealed-value>"
EOF

2e. base/deployment.yaml

cat > base/deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openhands
  namespace: openhands
  labels:
    app: openhands
spec:
  replicas: 1
  selector:
    matchLabels:
      app: openhands
  template:
    metadata:
      labels:
        app: openhands
    spec:
      containers:
        - name: openhands
          image: ghcr.io/all-hands-ai/openhands:latest
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: openhands-config
            - secretRef:
                name: openhands-secret
          volumeMounts:
            - name: openhands-storage
              mountPath: /data
      volumes:
        - name: openhands-storage
          persistentVolumeClaim:
            claimName: openhands-pvc
EOF

2f. base/service.yaml

cat > base/service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: openhands-service
  namespace: openhands
spec:
  selector:
    app: openhands
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: ClusterIP
EOF

2g. base/route.yaml

cat > base/route.yaml << 'EOF'
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: openhands-route
  namespace: openhands
spec:
  to:
    kind: Service
    name: openhands-service
  port:
    targetPort: 3000
  tls:
    termination: edge
EOF

2h. base/kustomization.yaml

cat > base/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: openhands

resources:
  - namespace.yaml
  - pvc.yaml
  - configmap.yaml
  - sealed-secret.yaml
  - deployment.yaml
  - service.yaml
  - route.yaml
EOF

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 3: Create the Overlay Files

3a. overlays/dev/kustomization.yaml

cat > overlays/dev/kustomization.yaml << 'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: openhands-dev

resources:
  - ../../base

patches:
  - path: patches/configmap-patch.yaml
EOF

3b. overlays/dev/patches/configmap-patch.yaml

cat > overlays/dev/patches/configmap-patch.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: openhands-config
data:
  APP_ENV: "development"
  LOG_LEVEL: "debug"
EOF

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 4: Verify the Structure

# Verify everything looks correct
find . -not -path './.git/*' -not -path './.git' | sort

Expected output:

.
./base
./base/configmap.yaml
./base/deployment.yaml
./base/kustomization.yaml
./base/namespace.yaml
./base/pvc.yaml
./base/route.yaml
./base/sealed-secret.yaml
./base/service.yaml
./overlays
./overlays/dev
./overlays/dev/kustomization.yaml
./overlays/dev/patches
./overlays/dev/patches/configmap-patch.yaml

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 5: Commit & Push to GitHub

git add .
git commit -m "Initial GitOps structure with base and dev overlay"
git push origin main

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Step 6 (Optional): Validate with Kustomize

# Validate base renders correctly
kubectl kustomize base/

# Validate dev overlay renders correctly
kubectl kustomize overlays/dev/

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Quick Summary

Layer          Purpose
base/          Common K8s manifests shared across all environments
overlays/dev/  Dev-specific overrides (e.g. debug logging, dev namespace)
patches/       Kustomize strategic merge patches to modify base resources

To add more environments later (e.g. staging, prod), simply create new folders under overlays/ following the same pattern as dev/.

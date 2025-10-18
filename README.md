# Verification
## steps to reproduce
create cluster using the below command

`kind create cluster --name secops-rbac`

run the below command to apply the configurations to the cluster

`kubectl apply -f submission/namespaces.yaml`

`kubectl apply -f submission/serviceaccounts.yaml`

`kubectl apply -f submission/rbac/clusterrole-platformadmin.yaml`

`kubectl apply -f submission/rbac/clusterrolebinding-platformadmin.yaml`

`kubectl apply -f submission/rbac/role-appdev-team-a.yaml`

`kubectl apply -f submission/rbac/rolebinding-appdev-team-a.yaml`

`kubectl apply -f submission/rbac/clusterrole-auditor.yaml`

`kubectl apply -f submission/rbac/clusterrolebinding-auditor.yaml`

`kubectl apply -f submission/apps/nginx.yaml`

Note: The objective of this assignment is to create a secure RBAC Policies that alligns with the principle of least privillage. I have kept this in mind while writing role definitions for different user roles. 

Please find the screenshot of previllage checks on each roles below.

## 1. PlatformAdmin

Check namespace creation (should be allowed):

Command: `kubectl auth can-i create ns --as=system:serviceaccount:kube-system:sa-platformadmin`

Output: Yes

![alt text](./screenshots/platform-admin/platformadmin-create-namespace.png)

Check secrets access (should NOT be allowed):

Command: `kubectl auth can-i get secret --as=system:serviceaccount:kube-system:sa-platformadmin -n team-a`

Output: No

![alt text](./screenshots/platform-admin/platformadmin-get-secrets.png)

## 2. AppDev (team-a)

Check Deployment modification (should be allowed):

Command: `kubectl auth can-i update deployment --as=system:serviceaccount:team-a:sa-appdev -n team-a`

Output: Yes

![alt text](./screenshots/appdev/appdev-update-deployment-teama.png)

Check secret access (should NOT be allowed):

Command: `kubectl auth can-i get secret --as=system:serviceaccount:team-a:sa-appdev -n team-a`

Output: No

![alt text](./screenshots/appdev/appdev-get-secrets.png)

Check access outside namespace (should NOT be allowed):

Command: `kubectl auth can-i get pods --as=system:serviceaccount:team-a:sa-appdev -n team-b`

Output: No

![alt text](./screenshots/appdev/appdev-access-resource-outside-teama.png)

## 3. Auditor (cluster-wide)

Check listing pods (should be allowed):

Command: `kubectl auth can-i list pods --all-namespaces --as=system:serviceaccount:default:sa-auditor`

Output: Yes

![alt text](./screenshots/auditor/auditor-list-pods-from-all-namespaces.png)

Check creating resources (should NOT be allowed):

Command: `kubectl auth can-i create ns --as=system:serviceaccount:default:sa-auditor`

Output: No

![alt text](./screenshots/auditor/auditor-creating-resouce.png)

Check exec and logs (should NOT be allowed):

Command: `kubectl auth can-i create pods/exec --as=system:serviceaccount:default:sa-auditor -A`

Output: No

Command: `kubectl auth can-i create pods/log --as=system:serviceaccount:default:sa-auditor -A`

Output: No

![alt text](./screenshots/auditor/auditor-restrict-exec-and-logs.png)

## Thank You.
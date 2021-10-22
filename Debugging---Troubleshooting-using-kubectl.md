1. Login to IBM Cloud account
2. Select Code-engine project<br/>
- Command:
```
ibmcloud ce project select -n ocelot-ira-test
```
- Sample output:
```bash
❯ ibmcloud ce project select -n ocelot-ira-test
Selecting project 'ocelot-ira-test'...
OK
```
3. Get current project details<br/>
Commnad:
```bash
ibmcloud ce project current
```
Sample output:
```bash
❯ ibmcloud ce project current
Getting the current project context...
OK

Name:       ocelot-ira-test  
ID:         8d9fbed7-a7a7-4f11-9c55-00000000  
Subdomain:  c87fptli0uc  
Domain:     jp-tok.codeengine.appdomain.cloud  
Region:     jp-tok  

Kubernetes Config:    
Context:               c87fptli0uc  
Environment Variable:  export KUBECONFIG="/Users/isaias/.bluemix/plugins/code-engine/ocelot-ira-test-8d9fbed7-a7a7-4f11-9c55-00000000.yaml"  
❯ export KUBECONFIG="/Users/isaias/.bluemix/plugins/code-engine/ocelot-ira-test-8d9fbed7-a7a7-4f11-9c55-00000000.yaml"
```

4. Connect kubectl to Code-engine cluster<br/>
Command:
```bash
export KUBECONFIG="/Users/isaias/.bluemix/plugins/code-engine/ocelot-ira-test-8d9fbed7-a7a7-4f11-9c55-00000000.yaml"
```
* To check if connected get existing pods in cluster<br/>
Command:
```
kubectl get pods
```
Sample output
```
❯ kubectl get pods
NAME                                                           READY   STATUS             RESTARTS   AGE
account-management-service-00012-deployment-65bd7688c4-lb84m   1/3     ImagePullBackOff   992        7d8h
account-management-service-00013-deployment-5cfb4b7569-2hl8c   1/3     ImagePullBackOff   1009       7d11h
account-management-service-00013-deployment-c9b89bccf-v928f    1/3     ImagePullBackOff   1003       7d10h
app-ce-ocelot-00001-deployment-56c486d8f6-kw7jd                3/3     Running            0          7d8h
icos-00004-deployment-6f54b87b8b-xjwk2                         3/3     Running            0          7d8h
ocelot-api-gateway-00020-deployment-7c56467b7b-q4ll9           3/3     Running            0          6d22h
```
* Restart a pod<br/> (ensure image is available in repository before deleting the pod)
Command:
```
kubectl delete pod <name of pod>
```

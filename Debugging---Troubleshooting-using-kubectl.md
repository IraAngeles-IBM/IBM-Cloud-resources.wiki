* Login to IBM Cloud account
* Select Code-engine project

Command:
```
ibmcloud ce project select -n ocelot-ira-test
```
Sample output:
```
❯ ic ce project select -n ocelot-ira-test
Selecting project 'ocelot-ira-test'...
OK
```
* Get current project details
Commnad:
```
ibmcloud ce project current
```
Sample output:
```
❯ ic ce project current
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


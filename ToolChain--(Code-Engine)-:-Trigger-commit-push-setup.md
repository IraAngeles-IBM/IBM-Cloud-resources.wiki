## 1. Click on the **Add tool +** and add GitHub tool<br/>
![add tool](https://raw.githubusercontent.com/IraAngeles-IBM/code-engine-wiki/main/add-tool.png)
## 2. Set the following in the **Configure GitHub** and click on the **Create Integration** button when completed<br/>
a. Resource type : Existing<br/>
b. Repository URL<br/><br/>
Sample display:<br/>
![Configure GitHub](https://github.com/IraAngeles-IBM/code-engine-wiki/blob/main/configure-github.png)
## 3. In the ci-pipeline Configuration, set the following parameters in the **Triggers** section:<br/>
a. Repository<br/>
b. Branch<br/>
c. EventListener to github-commit <br/>
d. Enable the commit-push trigger and **Save** <br/><br/>
Sample display:<br/>
![ci-pipeline configuration](https://raw.githubusercontent.com/IraAngeles-IBM/code-engine-wiki/main/trigger-commit-push.png)


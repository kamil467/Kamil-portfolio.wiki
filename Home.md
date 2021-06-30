# Welcome to the Kamil's portfolio wiki!

* A portfolio website created using **Ionic 5+ and Angular**.

* The application has been hosted on Google firebase with GitHub CI/CD action workflow enabled.

* The workflow will be triggered whenever push PR merge happened to master branch of the repository.
* Firebase hosted .yml file could be found inside .github/workflows directory.

# Firebase CLI Tools:
The firebase provided cli tools will help in setting up the firebase based action workflow to be setup in GitHub.
Following steps has to be executed in CLI in order to enable the action workflow.
1. Command `firebase init hosting:github`
2. Above command create a service account with the admin permission of firebase hosting.
3. Created service account JSON will be stored in GitHub as secret.(Later referred in firebase-hosting.yml)
4. workflow files will be generated and stored in local git.(pull request .yml and firebase-hosting.yml)
5. Now we have to just the push the workflows into project root in remote repository.
6. Any changes/merges in the master branch will result in triggering the workflow and build and deploy the javascript application on Firebase.

# StackBlitz Integeration

similarly this project can be directly deployed from StackBlitz online code editor via Firebase integration.


Screenshot:



 





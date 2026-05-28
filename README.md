REFLECTION:

1. The “Why”: The single most important business reason for a software team to adopt a CI/CD pipeline is to reduce the risk by allowing the team to frequently and reliably build, test and deploy code. 

2. The “How”: Continuous Integration (CI) and Continuous Deployment (CD) are two different phases in an automated pipeline. Continuous Integration starts first in the automated pipeline. After developers made changes to code and pushed them to the repository, Continuous Integration merges and tests these changes. Its process ends once the code is verified and safe. 
After Continuous Integration ends, Continuous Deployment starts. It then automatically pushes those verified changes into live production environments (Dev, QA/Test, Prod) without manual approval by any developers or tools. 

3. Tool Comparison: I would recommend GitHub Actions for a small, budget-conscious startup that already uses GitHub for its code for the following reasons:
    1. Seamless native integration
    2. Low and managed maintenance costs
As opposed to Jenkins, GitHub Actions set up is simple and less time consuming. Additionally, it offers a free tier for private repo to start with and try.

4. Flexibility vs. Simplicity: The flexibility of Jenkins would be a significant advantage over GitHub Actions in the case of large corporations with legacy systems or complex and regulated environments. Flexibility matters in such an environment. 

5. Personal Connection: The Task Management project we worked on previously could be a good example to apply CI/CD process. As I first built this app using JavaScript in an SBA and later as a project using TypeScript. While making incremental changes to the codes (for instance after completion of a feature), I could then push changes to the repo on Github with GitHub Actions (suited well for such a small project). The CI process would start after pushing code changes to the repo. When CI ends, CD would start. Thus the entire process would be completely automated by CI/CD pipeline. 


# 🌩️ CI/CD Pipeline: Static Website on AWS S3
This homework demonstrates a 2 stage CI/CD pipeline using **GitHub** and **AWS CodePipeline** to deploy a **static website on Amazon S3**.  
The website is a simple HTML page that displays my name.  


## 🚀 Homework Overview

- **Source Control:** GitHub  
- **CI/CD Orchestration:** AWS CodePipeline  
- **Deployment Target:** Amazon S3 (Static Website Hosting)  
- **Website Content:** index.html 


## 📝 Steps Followed

### 1. Create GitHub Repository
- Created a new repo: `ci-cd-pipeline`  
- Cloned repo locally using:  
  ```bash
  git clone (https://github.com/anzy-anzy/ci-cd-pipeline.git)
### 2. create an index.html file 
- Create an index.html file that carries what you will display on the static website
- Created this file on my local repo and push it to github
### 3. Create an Amazon S3 bucket 
- Setting up my S3 bucket
  <img width="1920" height="947" alt="Screenshot (389)" src="https://github.com/user-attachments/assets/59110b17-0cc4-4171-b377-065023750484" />
- enabling static website hosting with the endpoint:
   <img width="1920" height="978" alt="Screenshot (391)" src="https://github.com/user-attachments/assets/40f669cd-d5d8-47b7-ad16-9f334fefb111" />
    http://my-ci-cd-buckett.s3-website-us-east-1.amazonaws.com
- S3 bucket policy to enable internet access Json format
   <img width="1920" height="965" alt="Screenshot (390)" src="https://github.com/user-attachments/assets/40a24e12-5608-4217-bfc5-5101405bd9e8" />
### 4. Creating a 2 stage pipeline
   <img width="1920" height="978" alt="Screenshot (392)" src="https://github.com/user-attachments/assets/699eb51e-2024-4c78-b26b-9b82d3fbfde2" />
   
### 5. the index.html file from the source will be automated and stored in my s3 bucket
   <img width="1920" height="982" alt="Screenshot (393)" src="https://github.com/user-attachments/assets/b3f6baf7-596d-4945-97e9-d2e20dd25c0a" />
   
### 6.copy the bucket endpoint and lookup the static website
   <img width="1920" height="946" alt="Screenshot (394)" src="https://github.com/user-attachments/assets/f97edb3c-4d3f-4dc8-8d19-057d17c15ff8" />
   
## Conclusion
This homework demonstrated how to:
- Create and configure an S3 bucket for static website hosting.
- Connect GitHub as the source in AWS CodePipeline.
- Automate deployment of an index.html file to the S3 bucket.
- Successfully access the deployed static website via the S3 endpoint.

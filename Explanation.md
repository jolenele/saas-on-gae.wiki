# How the code works

### For client side
User opens index.html and selects a file. The form posts the file in a multipart/form-data POST to /analyze.

### For the server (Express + Multer)
multer middleware parses the multipart body and provides req.file with file metadata and buffer because we used memoryStorage(). multer is the standard middleware for file uploads on [Express]((https://expressjs.com/en/resources/middleware/multer.html?utm_source=chatgpt.com)) 

### Cloud Vision API call
The server creates an ImageAnnotatorClient from @google-cloud/vision and calls labelDetection with { image: { content: <Buffer> } }. The Vision client sends the image bytes to Google Cloud Vision API and returns label annotations (description + confidence score).  

### Response
The server formats the label annotations into a simple HTML table and returns it to the browser as the response of the form submission.

# GAE Deployment

### 1. Install and configure Google Cloud SDK:

_gcloud init_

_gcloud config set project CS651Project-Jolene_

### 2. Enable APIs:

_gcloud services enable vision.googleapis.com appengine.googleapis.com_

### 3. Create an App Engine app:

_gcloud app create --region=us-central_

<img width="825" height="181" alt="Screenshot 2025-11-10 at 7 42 34 PM" src="https://github.com/user-attachments/assets/1feb403f-63ab-49c5-9838-4747f3f368eb" />

### 4. Deploy:

_gcloud app deploy_

<img width="1185" height="858" alt="Screenshot 2025-11-10 at 7 13 16 PM" src="https://github.com/user-attachments/assets/ed6bc5af-8ad1-41f0-a33b-3612e2defb38" />

<img width="1165" height="595" alt="Screenshot 2025-11-10 at 7 42 14 PM" src="https://github.com/user-attachments/assets/7706ff4d-c425-482b-a38b-87d7df0884ea" />

### 5. Visit the deployed app:

_gcloud app browse_

https://cs651project-jolene-474417.uc.r.appspot.com
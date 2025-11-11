# How the code works

### For client side
User opens index.html and selects a file. The form posts the file in a multipart/form-data POST to /analyze.

### For the server (Express + Multer)
multer middleware parses the multipart body and provides req.file with file metadata and buffer because we used memoryStorage(). multer is the standard middleware for file uploads on [Express]((https://expressjs.com/en/resources/middleware/multer.html?utm_source=chatgpt.com)) 

### Cloud Vision API call
The server creates an ImageAnnotatorClient from @google-cloud/vision and calls labelDetection with { image: { content: <Buffer> } }. The Vision client sends the image bytes to Google Cloud Vision API and returns label annotations (description + confidence score).  

### Response
The server formats the label annotations into a simple HTML table and returns it to the browser as the response of the form submission.
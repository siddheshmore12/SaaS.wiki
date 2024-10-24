# GROUP9
Members: Siddhesh Kisan More(su4822)
         Atharva Ashok Jadhav(hz6667)
         Vedashree Vilas Bhat(dl4176)
# APP : 
[https://single-arcana-439602-n4.wn.r.appspot.com/](https://single-arcana-439602-n4.wn.r.appspot.com/)
URL for the working application.

# Demonstration : 

URL:

![](https://github.com/siddheshmore12/SaaS/blob/main/Upload.png)

Output:

![](https://github.com/siddheshmore12/SaaS/blob/main/Output.png)

Image taken for upload:

![](https://github.com/siddheshmore12/SaaS/blob/main/1200px-Sunflower_from_Silesia2.jpg)

# Explanation:
### Documentation: Deploying an Image Upload and Label Detection Web App on Google App Engine

#### **Introduction**
This web application enables users to upload an image via an HTML form, which is then processed using the Google Cloud Vision API for label detection. The image is temporarily stored locally before being uploaded to Google Cloud Storage (GCS). Afterward, the Google Cloud Vision API is used to detect labels within the image, and the results are displayed on the webpage.

### **Technologies Used:**
- **Node.js** with **Express** framework
- **Multer** for handling file uploads
- **Google Cloud Vision API** for image analysis
- **Google Cloud Storage** (GCS) for storing uploaded images
- **Google App Engine** (GAE) for deployment
- **HTML** for the frontend

---

### **Step-by-Step Guide**

#### **1. Google Cloud Setup**
- **Google Cloud Project:** 
  First, create a project on [Google Cloud Console](https://console.cloud.google.com/).
  
- **Enable APIs:**
  Go to the "API & Services" section and enable the **Google Cloud Vision API** and **Google Cloud Storage API**.

- **Create Service Account and Key:**
  - Go to **IAM & Admin** → **Service Accounts**.
  - Create a new service account with the **Cloud Vision API** and **Cloud Storage** permissions.
  - Download the **JSON key** for this service account. Store it securely; this file will be used in the application.

- **Create a Cloud Storage Bucket:**
  - In **Storage** → **Browser**, create a new bucket to store uploaded images.

#### **2. Local Development**

**a. Project Structure**
```
/project-directory
    |-- index.html
    |-- server.js
    |-- app.yaml
    |-- single-arcana-439602-n4-f3603f4aa9d6.json
```

**b. HTML Frontend**
```html
<h1>Upload an Image</h1>
<form action="/upload" method="POST" enctype="multipart/form-data">
    <input type="file" name="pic" accept="image/*" required>
    <input type="submit" value="Upload Image">
</form>
```
- This simple HTML form allows users to upload an image. The form submits to the `/upload` endpoint on the server via a `POST` request.

**c. Node.js Server (server.js)**
```javascript
const express = require('express');
const multer = require('multer');
const vision = require('@google-cloud/vision');
const path = require('path');
const { Storage } = require('@google-cloud/storage');

const client = new vision.ImageAnnotatorClient({
    keyFilename: path.join(__dirname, 'single-arcana-439602-n4-f3603f4aa9d6.json')
});

const storage = new Storage();
const bucket = storage.bucket('YOUR_BUCKET_NAME');

const app = express();

const upload = multer({ dest: '/tmp/' });

app.get('/', (req, res) => {
    res.sendFile(path.join(__dirname, 'index.html'));
});

app.post('/upload', upload.single('pic'), async (req, res) => {
    if (!req.file) {
        return res.status(400).send('No file uploaded.');
    }

    const filePath = req.file.path;
    const gcsFileName = `uploads/${req.file.originalname}`;

    await bucket.upload(filePath, {
        destination: gcsFileName,
    });

    const [result] = await client.labelDetection(`gs://${bucket.name}/${gcsFileName}`);
    const labels = result.labelAnnotations;

    res.send(`
        <h1>Labels Detected</h1>
        <ul>
            ${labels.map(label => `<li>${label.description}: ${label.score.toFixed(2)}</li>`).join('')}
        </ul>
        <a href="/">Upload Another Image</a>
    `);
});

const PORT = process.env.PORT || 8080;
app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```
- **Key Elements:**
  - **Multer** stores the image temporarily in `/tmp/`.
  - **Google Cloud Vision API** is used to detect labels in the uploaded image.
  - **Google Cloud Storage** uploads the image to a bucket for analysis.

#### **3. Google App Engine Deployment Configuration**

**app.yaml**
```yaml
runtime: nodejs18
entrypoint: node server.js

handlers:
  - url: /
    static_files: index.html
    upload: index.html
  - url: /upload
    script: auto
```
- This YAML configuration specifies the runtime (Node.js) and the entry point for running your app on GAE. It also configures URL routes for handling the frontend and `/upload` API.

#### **4. Local Testing**
- **Install Dependencies:**
  ```
  npm install express multer @google-cloud/vision @google-cloud/storage
  ```
  
- **Run Locally:**
  ```
  node server.js
  ```
  This runs your app locally at `http://localhost:8080`, where you can test the image upload functionality before deployment.

---

### **5. Deploying to Google App Engine (GAE)**

**a. Initialize Google Cloud SDK:**
   If you haven't installed the [Google Cloud SDK](https://cloud.google.com/sdk/docs/install), follow the instructions on the link to set it up.
   
   After installation, authenticate with your Google account:
   ```
   gcloud auth login
   ```
   Then, set your project:
   ```
   gcloud config set project YOUR_PROJECT_ID
   ```

**b. Deploy to Google App Engine:**
   Deploy the app with the following command:
   ```
   gcloud app deploy
   ```
   This command uses the `app.yaml` file for deployment settings. The process might take a few minutes.

**c. Access the Deployed Application:**
   Once deployed, your application will be live on:
   ```
   https://YOUR_PROJECT_ID.REGION_ID.r.appspot.com/
   ```
   For example:
   ```
   https://single-arcana-439602-n4.wn.r.appspot.com/
   ```

#### **6. Testing on GAE**
- Visit the live URL, upload an image, and the app will process the image and return detected labels.

---

### **Summary of Workflow:**

1. **Frontend:** Users upload an image through a simple HTML form.
2. **Backend (Express.js):** The image is received, stored locally in `/tmp/`, and uploaded to a Google Cloud Storage bucket.
3. **Google Cloud Vision API:** The uploaded image is analyzed for labels, and the results are displayed on the frontend.
4. **Deployment:** The app is deployed on Google App Engine using Node.js runtime and is accessible via the provided URL.

This completes the process of developing and deploying an image upload and label detection web app on Google Cloud!

# State:
Working
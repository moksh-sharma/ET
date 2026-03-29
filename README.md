## **Step 1: Get Your JSON File**

* Make sure you have the `.json` workflow file saved on your system  
* This file contains the complete automation logic

---

## **Step 2: Open n8n**

You can use:

* Cloud version (n8n cloud)  
* Localhost (e.g., [http://localhost:5678](http://localhost:5678))

Login to your n8n dashboard.

---

## **Step 3: Import the JSON Workflow**

### **Method 1 (Recommended):**

1. Click on **“Workflows”** (left sidebar)  
2. Click **“Import from File”**  
3. Select your `.json` file  
4. Click **Open**

---

### **Method 2 (Alternative):**

1. Click **“New Workflow”**  
2. Click the **three dots (⋯)** on top right  
3. Select **“Import from File”**  
4. Upload your JSON file

---

## **Step 4: Set Up Credentials (IMPORTANT)**

After importing:

* Some nodes may show ⚠️ (missing credentials)

To fix:

1. Click on the node  
2. Select or create credentials (API keys, tokens, etc.)  
3. Save the node

👉 Example:

* Telegram Bot → Add Bot Token  
* OpenAI → Add API Key

---

## **Step 5: Activate / Run Workflow**

### **To Test:**

* Click **“Execute Workflow”** (top right)

### **To Run Automatically:**

* Turn on the **“Active” toggle**

---

## **Step 6: Check Execution**

* Go to **Executions tab**  
* See if workflow ran successfully  
* Debug errors if any


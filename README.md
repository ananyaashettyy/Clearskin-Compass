#  Ananya Recipes

An AI-powered full-stack dermatology companion app that predicts skin conditions from uploaded images, provides personalized recommendations, and offers an interactive chatbot for skincare consultation.



---

##  Features

-  Full-stack AI-powered skincare web application
-  Upload skin images for AI-powered condition prediction
-  Get prevention tips, medicines, and product recommendations
-  Chat with Dr. SkinBot, an AI-powered dermatology chatbot
-  View prediction history and recommendations in an interactive UI
-  Use a medical-themed professional interface
  > (Planned)* Admin authentication (email, username, password)

---

##  Tech Stack

### Frontend (React)
- **Framework:** React 19 (with hooks)
- **UI Components:** shadcn/ui + lucide-react icons
- **Styling:** Tailwind CSS (custom medical theme)
- **HTTP Client:** Axios
- **Routing:** React Router DOM

### Backend (FastAPI)
- **Framework:** FastAPI (async/await for speed)
- **Database:** MongoDB (Motor async driver + PyMongo)
- **AI Integration:** emergentintegrations library (Dr. SkinBot chatbot)
- **Image Processing:** Pillow (PIL)
- **File Uploads:** FastAPI with validation



---

##  Installation & Setup

### 1️. Clone the repository

```bash

git clone https://github.com/ananyaashettyy/Clearskin-Compass.git
```
```bash
cd Clearskin-Compass
```

### 2️. Backend setup

```bash
cd backend
```

```bash
# Environment Variables (backend/.env)
MONGO_URL=""
DB_NAME=""
CORS_ORIGINS=""
EMERGENT_LLM_KEY=

```


```bash
# Setup & Run
python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

pip install emergentintegrations --extra-index-url https://d33sy5i8bnduwe.cloudfront.net/simple/

uvicorn server:app --host 0.0.0.0 --port 8001 --reload

```

Backend runs by default at: **http://localhost:8001**  

---

### 3️. Frontend setup

Open a new terminal tab/window:

```bash
cd frontend
```

```bash
# Environment Variables (frontend/.env)
REACT_APP_BACKEND_URL=http://localhost:8001
```

```bash
# Setup & Run
npm install --global yarn
```

```bash
npm config get prefix
```

```bash
$env:PATH += ";C:\Users\user-id\AppData\Roaming\npm"
```

```bash
yarn install
```
```bash
yarn start
```

Frontend dev server: **http://localhost:5173**  

 **Access the Application**  

Frontend: **http://localhost:3000**  


##  Display

<img width="937" height="776" alt="Screenshot 2025-08-21 070544" src="https://github.com/user-attachments/assets/36fe6743-6090-458f-87f6-ef8d4673cdf6" />

<img width="932" height="844" alt="Screenshot 2025-08-21 070621" src="https://github.com/user-attachments/assets/42fdb471-806b-45d9-a66b-85e0907a538a" />

<img width="936" height="756" alt="Screenshot 2025-08-21 070639" src="https://github.com/user-attachments/assets/be8db669-3f73-4cef-ba5d-62e35a5f00a2" />

<img width="904" height="712" alt="Screenshot 2025-08-21 070651" src="https://github.com/user-attachments/assets/063831bf-74c4-4ccb-b2d5-b95f9f1c564b" />

<img width="931" height="710" alt="Screenshot 2025-08-21 070708" src="https://github.com/user-attachments/assets/77a0663e-6856-44cb-8b57-7801a45506d5" />

<img width="710" height="745" alt="Screenshot 2025-08-21 070724" src="https://github.com/user-attachments/assets/b2f78452-ee96-4fa7-a6ae-7f97a4205c1b" />

<img width="418" height="659" alt="Screenshot 2025-08-21 070803" src="https://github.com/user-attachments/assets/091b6498-4577-45a2-9c41-835d79b9ebd4" />




##  License

This project is open source under the **MIT License**.  
You are free to use, modify, and distribute this software with attribution.  

```text
MIT License

Copyright (c) 2025 Ananya R Shetty

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

[...rest of MIT License text...]
```

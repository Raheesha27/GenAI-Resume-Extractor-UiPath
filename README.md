# 🤖 GenAI Resume Extractor using UiPath

An intelligent Robotic Process Automation solution built with UiPath Studio and UiPath GenAI Activities to automate resume processing for HR teams.
The automation retrieves resumes from Gmail, extracts candidate information using Generative AI, generates structured Excel reports, and automatically emails the results to the HR team.

---

## ✨ Features

- Retrieve emails from Gmail using IMAP
- Download PDF resume attachments automatically
- Extract text from PDF resumes
- Extract candidate information using UiPath GenAI
- Convert unstructured resume content into structured JSON
- Generate Candidate Extraction Report
- Generate Execution Report
- Send reports automatically via email
- Exception handling and execution logging

---

## 🛠️ Tech Stack

- UiPath Studio
- UiPath GenAI Activities
- UiPath Mail Activities
- UiPath PDF Activities
- UiPath Excel Activities
- Gmail (IMAP)
- JSON
- Regex
- VB.NET
- Microsoft Excel

---

## 📂 Project Structure

```
GenAI_ResumeExtractor
│
├── Main.xaml
├── project.json
│
├── Workflows
│   ├── 1_DownloadResumes.xaml
│   ├── 2_ReadAndExtract.xaml
│   ├── 3_WriteReports.xaml
│   └── 4_SendEmail.xaml
│
├── Output
├── Resumes
├── Templates
└── Entities
```

---

## 🔄 Workflow

```
Gmail Inbox
      │
      ▼
Retrieve Emails (IMAP)
      │
      ▼
Download PDF Resumes
      │
      ▼
Read Resume Text
      │
      ▼
Generate AI Prompt
      │
      ▼
UiPath GenAI Content Generation
      │
      ▼
Extract Candidate Information (JSON)
      │
      ▼
Generate Excel Reports
      │
      ▼
Email Reports to HR
```

---

## 📄 Candidate Information Extracted

The automation extracts the following information from each resume:

- Candidate Name
- Technology / Skills
- Phone Number
- Email Address
- Current Company
- Years of Experience
- Education
- Current Address

Example JSON:

```json
{
  "Candidate Name": "",
  "Technology": "",
  "Phone": "",
  "Email": "",
  "Company": "",
  "Yrs_of_Experience": "",
  "Education": "",
  "Current Address": ""
}
```

---

## 📊 Reports Generated

### Extracted Report
Contains structured candidate information extracted from resumes.

### Execution Report
Contains processing status and execution logs for each resume.

---

## 🚀 Key Concepts

- Robotic Process Automation (RPA)
- Intelligent Document Processing
- Generative AI Integration
- Email Automation
- PDF Processing
- JSON Parsing
- Excel Automation
- Exception Handling
- Modular Workflow Design

---

## 🔮 Future Enhancements

- Support DOCX resumes
- Resume ranking using AI
- Database integration
- HR analytics dashboard
- OCR support for scanned resumes

---

## 👩‍💻 Author

**Ayishath Raheesha**

Computer Science & Engineering

GitHub: https://github.com/Raheesha27

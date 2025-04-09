## 1. Team members
* Esteban Molina Mejía
* Carlos Arturo Diaz
* Mariana Muñoz Medina


## 2. Product vision board 

**VISION**

KeyWork is a service designed to address the needs of operational employers who manage large volumes of physical resumes that are often lost or mishandled during the application process, as well as individuals who need to create or digitize their resumes. KeyWork is a web application that streamlines the digitization of physical resumes through designated collection points, where applicants can drop off their printed CVs to be scanned and converted into digital formats. Additionally, the platform offers an innovative parallel solution: generating structured digital resumes via short interviews conducted directly at these collection points. Unlike traditional methods or competing services, KeyWork seamlessly integrates physical and digital resume management, featuring voice input capabilities for effortless digital conversion, ensuring that no CV is overlooked.

Develop an efficient solution to digitize physical resumes through accessible collection points and a tool that enables the creation of digital resumes via recordings that can be uploaded. Our goal is to optimize operational talent management, ensuring no profile is lost and enhancing the experience for both candidates and companies.

**TARGET GROUP**

The target group for this product includes operational employers, as well as job seekers who lack access to digital tools for creating resumes. Additionally, recruitment agencies and HR teams responsible for managing large volumes of resumes can benefit from this solution.

**NEEDS**

Our solution revolutionizes resume management by seamlessly digitizing physical resumes, ensuring no candidate profile is lost. For employers, it enhances recruitment efficiency by automating resume processing, reducing manual workload, and structuring candidate data for streamlined decision-making. For job seekers without digital access, it offers an intuitive platform to transform physical resumes into digital formats through guided interviews, making job opportunities more accessible and inclusive.

**PRODUCT**

KeyWork is a platform that streamlines resume digitization and creation for job seekers while optimizing recruitment for employers. Applicants can scan physical resumes, create profiles through guided interviews, and showcase skills via video or audio. Employers benefit from AI-powered keyword extraction for efficient candidate filtering. By integrating physical and digital resumes, KeyWork enhances accessibility and simplifies the hiring process.

**BUSINESS GOALS**

Our initial objective is to provide a free solution that allows individuals to easily and accessible create their resumes, offered as a demo version to assist them in their job search. This approach aims to build trust in our solution, establish credibility, and encourage widespread adoption. In a later phase, we will evaluate the possibility of expanding the project from an academic focus to a professional solution available in the market, tailored to meet the needs of a broader audience.


## 3. Information Gathering
-Zety

* An online platform that allows users to create and edit professional resumes and cover letters.
* Offers pre-designed templates and AI-driven writing suggestions to optimize job applications.
* Focuses on resume creation but lacks integration with AI-based candidate analysis or physical document scanning.

-Resume.io

* A resume and cover letter builder designed to help job seekers craft high-quality, ATS-friendly documents.
* Provides real-time content suggestions and allows users to track resume performance.
* Primarily focused on digital resume creation, without OCR-based physical document processing or automated recruitment tools.

-Jobscan

* Uses AI to compare resumes against job descriptions and improve their chances of passing ATS filters.
* Provides keyword optimization and scoring based on job market trends.
* Does not support document scanning or multimedia-based candidate profiling.

## 4. Project References 
- Backend:

* [Django 5.1.6](https://docs.djangoproject.com/en/5.1/releases/5.1.6/)

* [Python 3.12.4](https://www.python.org/downloads/release/python-3124/)

- Frontend:

* [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)

* [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)

* [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

**APIs and External Services:**

* [Whisper API](https://openai.com/index/whisper/)

* [Tesseract OCR](https://pypi.org/project/pytesseract/)

* [OpenCV](https://docs.opencv.org/4.x/index.html)

* [SendGrid](https://www.twilio.com/docs/sendgrid)

* [Lever API (ATS)](https://hire.lever.co/developer/documentation)

**Infrastructure and DevOps:**

* [Git and GitHub](https://github.com/)

## 5. Functional Requirements
FR01: The Collection Point shall allow users to upload CVs.

FR02: The Home Page shall display the available CV upload options.

FR03: If the user prefers the digitized CV option, the Collection Point shall verify whether the CV is already digitized.

FR04: If the CV is not digitized, the Collection Point shall digitize it automatically.

FR05: If the user prefers to record their CV via voice input, the Collection Point shall provide basic questions for the user to respond to.

FR06: The Collection Point shall show a success message when a CV is uploaded correctly and clearly visible.

FR07: The Collection Point shall allow users to preview their uploaded CVs before submission.

FR08: The AI system shall extract keywords from the CVs and categorize candidates based on relevant skills.

FR09: The system shall store all digitized CVs securely in the database.

FR10: If the user's CV is already digitized, the Collection Point shall allow them to download it.

FR11: Candidates shall be able to update or delete their uploaded CVs.

FR12: Employers shall be able to search and filter candidates based on extracted keywords.

FR13: The platform shall notify candidates when an employer views their CV.

FR14: Employers could receive AI-generated candidate recommendations based on job postings.

FR15: Candidates could have the option to add a short introductory video along with their CV.

FR16: The system should support multi-language CV processing and keyword extraction.

FR17: The AI system should validate CVs for missing or incorrect information and suggest improvements.

FR18: The platform should enable integration with ATS tools.

FR19: The system shall implement user authentication and authorization to protect sensitive CV data.

FR20: Employers shall have controlled access to candidate profiles.

FR21: Employers shall be able to post job vacancies with descriptions and requirements.

FR22: Candidates shall be able to apply for job vacancies directly through the platform.

FR23: The system shall notify employers when a candidate applies for a job vacancy.

FR24: Candidates shall be able to track the status of their applications.

FR25: Employers shall be able to manage (edit, update, or delete) their posted job vacancies.



## 6. Domain Model
![image](https://github.com/user-attachments/assets/a89223b5-d646-481b-9fb6-9b148ae39d98)

## 7. Elevator Pitch

Job hunting can be frustrating, especially when physical and digital resumes are not synchronized, making the process difficult for both applicants and recruiters. KeyWork transforms this experience by allowing candidates to easily scan and digitize their resumes, creating complete profiles through guided interviews and showcasing their skills with videos or audio recordings.  

For employers, our platform leverages artificial intelligence to extract keywords and optimize candidate selection, reducing time and effort in hiring. By integrating physical and digital resumes into a single ecosystem, we ensure that no talent goes unnoticed and that companies quickly find the professionals they need.  

KeyWork is the evolution of recruitment, where technology connects talent and opportunities more efficiently. Would you like to see how it can transform your hiring process?


## 8. High level Diagram 
![logos drawio](https://github.com/user-attachments/assets/5833e009-3247-4eef-81ef-9636d6192002)

## 9. UI Kit Activity

## 10. Logo
![Logo](https://github.com/user-attachments/assets/f978c284-da96-4753-8970-1fe905059c00)


## 11. Font Type
Roboto
https://fonts.google.com/specimen/Roboto?preview.text=Roboto
![image](https://github.com/user-attachments/assets/e08fa026-3aca-462f-a22e-7d850696853a)

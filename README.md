# oddball-code-challenge-repo-1770907489485-thompson-full-stack

# Coding Challenge

## Problem Description
John, for this Full Stack position, you are tasked with building a small service that allows users to upload documents (PDF or text) and ask questions about them using a Large Language Model (LLM). The service should return answers with citations from the document. This challenge is designed to assess your capabilities at a senior level.

## Requirements
- Implement a document upload feature that accepts PDF and text files.
- Create a backend service that processes the uploaded documents and allows users to query them.
- Utilize a Large Language Model to answer questions based on the content of the uploaded documents.
- Ensure that the responses include citations from the document.
- Provide a simple front-end interface for users to upload files and ask questions.

## Technical Specifications  
- The backend should be built using Node.js and Express.
- The front-end should be built using React.
- The application should use a file storage solution (e.g., local storage for simplicity).
- Responses from the LLM should be handled asynchronously.
- You should ensure that your code is modular and maintainable.
- Aim for a clean and user-friendly UI.

## Starter Files

### File 1: server.js
```javascript
const express = require('express');
const multer = require('multer');
const { processDocument, queryDocument } = require('./documentProcessor');

const app = express();
const upload = multer({ dest: 'uploads/' });

app.use(express.json());

app.post('/upload', upload.single('file'), (req, res) => {
    const filePath = req.file.path;
    processDocument(filePath); // Process the uploaded document
    res.status(201).send({ message: 'File uploaded successfully.' });
});

app.post('/query', async (req, res) => {
    const { question } = req.body;
    const answer = await queryDocument(question); // Query the processed document
    res.send({ answer });
});

app.listen(3000, () => {
    console.log('Server is running on port 3000');
});
```

### File 2: documentProcessor.js  
```javascript
const fs = require('fs');
const { LLM } = require('some-llm-library'); // Placeholder for actual LLM library

let documentContent = "";

function processDocument(filePath) {
    // Simulate reading and processing a document
    documentContent = fs.readFileSync(filePath, 'utf-8');
}

async function queryDocument(question) {
    // Simulate querying the LLM
    const response = await LLM.ask(question, documentContent);
    return response;
}

module.exports = { processDocument, queryDocument };
```

### File 3: App.js
```javascript
import React, { useState } from 'react';

const App = () => {
    const [file, setFile] = useState(null);
    const [question, setQuestion] = useState('');
    const [answer, setAnswer] = useState('');

    const handleFileChange = (e) => {
        setFile(e.target.files[0]);
    };

    const uploadFile = async () => {
        const formData = new FormData();
        formData.append('file', file);
        await fetch('/upload', {
            method: 'POST',
            body: formData,
        });
    };

    const askQuestion = async () => {
        const response = await fetch('/query', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ question }),
        });
        const data = await response.json();
        setAnswer(data.answer);
    };

    return (
        <div>
            <input type="file" onChange={handleFileChange} />
            <button onClick={uploadFile}>Upload</button>
            <input 
                type="text" 
                value={question} 
                onChange={(e) => setQuestion(e.target.value)} 
                placeholder="Ask a question"
            />
            <button onClick={askQuestion}>Ask</button>
            <p>Answer: {answer}</p>
        </div>
    );
};

export default App;
```

## Sample Data (if applicable)
The uploaded document can be a simple text file with the following content:
```
This is a sample document. It contains information about various topics.
You can ask questions regarding this document.
```

## Evaluation Criteria
- Correctness: The application must function as described in the requirements.
- Code Quality: The code should be clean, well-structured, and maintainable.
- User Experience: The front-end should be intuitive and user-friendly.
- Performance: The application should handle document processing and querying efficiently.

## Submission Instructions
- Submit the complete project as a ZIP file containing all source files.
- Ensure that your code runs without errors and includes instructions for setup and running the application.
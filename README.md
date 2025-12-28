# Meme Factory 3000: Daily Generator

The **Meme Factory 3000** is an n8n workflow that automates the generation and delivery of memes from a Google Drive image library.

---

## 🚀 Features

- **Daily Scheduling**: The workflow is configured to trigger every day at 9:00 AM.
- **Intelligent Analysis**: Utilizes a Google Gemini AI Agent to describe images and evaluate their "Meme Potential Score".
- **Automatic Filtering**: Only images assigned a potential score greater than 8 are processed into memes.
- **Gen-Z Humor Style**: The AI generates five relatable captions (under 2 words each) and selects the best one.
- **Dynamic Image Editing**: Automatically resizes images to a 1000x1000 square and overlays the chosen caption.
- **Automated Emailing**: Delivers the completed meme to a designated recipient via Gmail.

---

## 🛠️ Workflow Breakdown

1.  **Search & List**: Scans Google Drive for files where the mimeType contains 'image/'.
2.  **Batch Processing**: Splits the file list and processes them in batches for stability.
3.  **AI Evaluation**: The AI Agent downloads the image and generates a single JSON object containing the description, score, and best caption.
4.  **Data Parsing**: A JavaScript node cleans the AI output, removing Markdown fences to extract the raw JSON data.
5.  **Image Processing**:
    - The image is resized to exactly 1000x1000 pixels.
    - The caption is rendered onto the image at X:20, Y:100 with a font size of 100.
6.  **Distribution**: The final binary image is sent via the Gmail "Send a message" node.

---

## 📋 Prerequisites

To run this workflow, the following credentials must be configured in n8n:

- **Google Drive OAuth2 API**: For listing and downloading images.
- **Google Gemini (PaLM) API**: To power the LangChain AI Agent.
- **Gmail OAuth2**: To send the final meme email.

---

## ⚙️ Configuration Notes

- **Recipient Email**: Currently set to `YOUREMAIL@gmail.com`. This should be updated in the Gmail node.
- **AI Prompting**: The system message can be adjusted within the AI Agent node to change the humor style or character limits.
- **Filtering Logic**: The AI is strictly instructed to only proceed if the `meme_potential_score` is > 8.

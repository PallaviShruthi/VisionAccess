# VisionAccess – AI-Powered Image Understanding & Accessibility Assistant

VisionAccess is an AI-powered image understanding and accessibility application that transforms visual content into meaningful text descriptions and spoken audio. It combines BLIP image captioning with Google's Gemini multimodal AI to generate detailed, context-aware descriptions, helping make digital images more accessible, especially for visually impaired users.

## Features

- **Image Captioning:** Generates an initial image caption using BLIP.
- **Multimodal Image Analysis:** Uses Google Gemini to analyze the original image along with the BLIP-generated caption.
- **Short Alt Text:** Creates concise, accessibility-friendly descriptions.
- **Detailed Image Descriptions:** Generates richer descriptions of visible objects, activities, colors, and surroundings.
- **Automatic Image Tagging:** Generates five relevant keywords for each image.
- **Descriptive Filename Generation:** Suggests meaningful filenames based on image content.
- **Text-to-Speech:** Converts both short and detailed descriptions into spoken audio using gTTS.
- **Interactive User Interface:** Provides an easy-to-use Gradio interface for uploading images and viewing results.

## Application Screenshots

### 1. Main Application Interface

![VisionAccess Main Interface](screenshots/app-interface.png)

### 2. AI-Generated Image Descriptions

![Generated Image Descriptions](screenshots/generated-descriptions.png)

### 3. Image Tags and Suggested Filename

![Image Metadata](screenshots/audio-and-metadata.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Hugging Face Transformers | Pretrained model integration |
| BLIP | Initial image caption generation |
| Google Gemini API | Multimodal image analysis and description generation |
| PyTorch | Deep learning framework |
| Pillow (PIL) | Image processing |
| Gradio | Interactive web interface |
| gTTS | Text-to-speech conversion |

## System Workflow

1. **Image Upload:** The user uploads an image through the Gradio interface.
2. **Initial Captioning:** BLIP analyzes the image and generates a basic caption.
3. **Multimodal Analysis:** The original image and BLIP caption are sent to Gemini for further analysis.
4. **Description Generation:** Gemini generates short alt text and a detailed image description.
5. **Metadata Generation:** Five relevant tags and a descriptive filename are generated.
6. **Audio Generation:** gTTS converts both descriptions into spoken audio.
7. **Result Display:** Gradio displays the captions, descriptions, metadata, and audio outputs.

### Architecture

```text
             Image Upload
                  |
                  v
          BLIP Image Captioning
                  |
                  v
       Original Image + BLIP Caption
                  |
                  v
        Gemini Multimodal Analysis
                  |
                  v
          Metadata Generation
          /        |         \
         v         v          v
     Short Alt  Detailed   Five Tags +
       Text   Description  Filename
         |         |
         v         v
          gTTS Audio
                  |
                  v
          Gradio Interface
                  |
                  v
          Display All Results
```

## How to Run the Project

This project is developed using Google Colab.

### 1. Clone the Repository

```bash
git clone https://github.com/PallaviShruthi/VisionAccess.git
```

### 2. Open the Notebook

Open `VisionAccess.ipynb` in Google Colab.

### 3. Install Dependencies

Run the installation cell in the notebook:

```python
!pip install -q transformers torch torchvision pillow gradio gTTS "google-auth==2.49.0" "google-genai>=2.12.1,<3"
```

### 4. Configure Gemini API Key

- Obtain an API key from Google AI Studio.
- Open Google Colab Secrets.
- Add a secret named `GEMINI_API_KEY`.
- Enable notebook access to the secret.

The notebook retrieves the key securely using:

```python
from google.colab import userdata

api_key = userdata.get("GEMINI_API_KEY")
```

**Important:** Never upload your API key or expose it in your source code.

### 5. Run the Notebook

Execute the notebook cells in order, upload an image, and launch the Gradio interface.

## Project Structure

```text
VisionAccess/
│
├── VisionAccess.ipynb
├── README.md
│
└── screenshots/
    ├── app-interface.png
    ├── generated-descriptions.png
    └── audio-and-metadata.png
```

## Future Enhancements

- Allow users to download generated descriptions and metadata as JSON or text files.
- Add image format and file-size validation.
- Improve accessibility through further testing with diverse images.
- Enhance description quality and handling of uncertain visual details.

## Project Objective

To improve image accessibility by combining computer vision, multimodal generative AI, and speech synthesis, making visual information easier to understand through both text and audio.

---

**Developed using Python, BLIP, Google Gemini, and Gradio.**


# VisionAccess – GenAI-Powered Image Understanding and Audio Description

## Overview

VisionAccess is a Generative AI-powered application developed to explore the use of AI in image understanding and processing.

The application takes an image as input and uses a combination of BLIP and Google's Gemini multimodal model to generate meaningful information about the image. It produces short alternative text, detailed image descriptions, relevant tags and a descriptive filename.

Additionally, it integrates Text-to-Speech functionality using gTTS to convert the generated descriptions into audio.

Through this project, I explored how multiple AI models can be integrated into a single application to process visual information and generate both text and audio outputs.

## Features

- **Image Captioning:** Uses the BLIP model to generate an initial caption for an uploaded image.
- **AI-Powered Image Understanding:** Uses Google's Gemini multimodal model to analyze the original image along with the BLIP-generated caption.
- **Alternative Text Generation:** Generates concise alt text describing the image.
- **Detailed Image Description:** Produces a comprehensive explanation of the image content.
- **Automatic Tag Generation:** Generates five relevant tags based on the image.
- **Descriptive Filename Generation:** Suggests a meaningful filename based on the image content.
- **Text-to-Speech Conversion:** Converts generated descriptions into audio using gTTS.

## Application Screenshots

### 1. Main Application Interface

![VisionAccess Main Interface](screenshots/app-interface.png)

### 2. AI-Generated Image Descriptions

![Generated Image Descriptions](screenshots/generated-descriptions.png)

### 3. Tags and Audio Output

![Image Metadata and Audio](screenshots/audio-and-metadata.png)

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| BLIP | Initial image caption generation |
| Hugging Face Transformers | Loading and using the BLIP model |
| Google Gemini API | Multimodal image analysis and description generation |
| PyTorch | Deep learning model execution |
| Pillow (PIL) | Image processing |
| Gradio | Interactive application interface |
| gTTS | Text-to-Speech conversion |
| Google Colab | Development environment |

## How It Works

1. **Image Input:** The user uploads an image through the Gradio interface.
2. **Initial Caption Generation:** BLIP analyzes the image and generates an initial caption.
3. **Multimodal Analysis:** The original image and BLIP-generated caption are passed to Gemini for further analysis.
4. **Metadata Generation:** Gemini generates:
   - Short alternative text
   - Detailed image description
   - Five relevant tags
   - Descriptive filename
5. **Audio Generation:** gTTS converts the generated descriptions into audio.
6. **Result Display:** The application displays the generated descriptions, tags, filename and audio outputs.

## Project Workflow

```text
             Input Image
                  |
                  v
          BLIP Image Captioning
                  |
                  v
          Initial Image Caption
                  |
                  v
         Gemini Multimodal Model
          (Original Image +
            BLIP Caption)
                  |
                  v
         Generated Information
                  |
        -----------------------
        |          |          |
        v          v          v
      Alt Text  Detailed    Tags &
                Description Filename
        |          |
        v          v
          Text-to-Speech
                  |
                  v
             Audio Output
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/PallaviShruthi/VisionAccess.git
cd VisionAccess
```

### 2. Install Dependencies

```bash
pip install transformers torch torchvision pillow gradio gTTS google-genai
```

### 3. Configure Gemini API Key

Obtain a Gemini API key and configure it securely.

For Google Colab:

1. Open the Secrets panel.
2. Add your Gemini API key.
3. Set the secret name as `GEMINI_API_KEY`.
4. Enable notebook access to the secret.

The notebook retrieves the API key securely instead of hardcoding it.

### 4. Run the Notebook

Open `VisionAccess.ipynb` in Google Colab and execute the cells in order.

### 5. Upload an Image

Upload an image through the Gradio interface to generate its descriptions, tags, filename and audio output.

## Project Structure

```text
VisionAccess/
│
├── VisionAccess.ipynb
├── README.md
│
└── screenshots/
    ├── .gitkeep
    ├── app-interface.png
    ├── audio-and-metadata.png
    └── generated-descriptions.png
```

## Learning Outcomes

Through this project, I explored:

- Working with pretrained image-captioning models.
- Integrating Hugging Face Transformers with Python applications.
- Understanding multimodal Generative AI.
- Using the Gemini API for image analysis.
- Writing prompts to generate structured AI responses.
- Processing and validating AI-generated metadata.
- Integrating Text-to-Speech functionality.
- Building interactive applications using Gradio.
- Managing API credentials securely using Colab Secrets.

## Limitations and Future Enhancements

The current implementation has some limitations:

- AI-generated descriptions may occasionally miss objects or contain inaccuracies.
- The application requires an internet connection for Gemini API and gTTS.
- API availability and usage limits may affect application execution.
- The image-upload interface has not been formally tested for screen-reader accessibility.
- Real-time camera-based image understanding is not currently supported.

Possible future enhancements include:

- Improving the accuracy of generated descriptions.
- Adding multilingual audio output.
- Implementing automatic audio playback.
- Adding voice-based image selection and camera integration.
- Improving screen-reader and keyboard accessibility.
- Exploring offline image captioning and speech generation.

## Objective

The objective of VisionAccess is to gain practical experience with Generative AI, image understanding, multimodal models and speech generation by integrating multiple AI technologies into a single interactive application.

---

**Developed using Python, BLIP, Google Gemini, Hugging Face Transformers, Gradio and gTTS.**

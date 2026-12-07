## Prototype Development for Image Captioning Using the BLIP Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image captioning by utilizing the BLIP image-captioning model and integrating it with the Gradio UI framework for user interaction and evaluation.

### PROBLEM STATEMENT: To develop an interactive image captioning application that accepts user-uploaded images, processes them using a vision-enabled AI model through the Groq API, and generates meaningful textual descriptions. The application provides a user-friendly interface using the Gradio framework.

### DESIGN STEPS:

#### STEP 1: Install the required Python libraries, including Gradio, Groq, Pillow and python-dotenv. Create a .env file and configure the Groq API key for authentication.

#### STEP 2: Develop an image captioning function using the Groq API. Convert the uploaded image into Base64 format and send it to the vision-enabled Qwen model to generate a descriptive caption.

#### STEP 3: Create an interactive web interface using Gradio. Add an image upload component and a text output component to display the generated caption. Launch the application and test it with different images.

### PROGRAM:
```python
# Name: Tamilarasan R
# Register No: 212225040459

import gradio as gr
from groq import Groq
import base64

client = Groq(api_key="**********")

def captioner(image):

    if image is None:
        return "Please upload an image."

    image_data = base64.b64encode(open(image, "rb").read()).decode("utf-8")

    response = client.chat.completions.create(
        model="qwen/qwen3.8-27b",
        messages=[{
            "role": "user",
            "content": [
                {"type": "text", "text": "Describe this image."},
                {"type": "image_url", "image_url": {
                    "url": f"data:image/jpeg;base64,{image_data}"
                }}
            ]
        }]
    )

    return response.choices[0].message.content


gr.Interface(
    fn=captioner,
    inputs=gr.Image(type="filepath"),
    outputs=gr.Textbox(label="Image Caption"),
    title="AI Image Captioning"
).launch()
```

### OUTPUT: <img width="1021" height="541" alt="exp6-gen" src="https://github.com/user-attachments/assets/1eefde5f-142c-4e7c-b101-29c303eda8e3" />


### RESULT: Thus, the image captioning prototype was successfully developed using the Groq API and Gradio framework. The application accepts user-uploaded images, analyzes their visual content and generates meaningful textual captions.

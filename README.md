
🎨 PolyGenix – AI Wallpaper Generator

PolyGenix is a desktop AI wallpaper generator built with Tkinter that creates detailed wallpaper ideas and generates high-quality images using the OpenAI API.

It allows users to enter a concept, automatically generates detailed prompts, and then produces AI-generated wallpapers saved locally to your system.

✨ Features

🖼️ AI-generated wallpaper ideas from a simple text prompt

🎨 Automatic detailed prompt enhancement (style, lighting, colors, atmosphere, composition)

📸 Image generation using OpenAI’s gpt-image-1.5 model

💾 Automatically saves images locally as .jpg

🖥️ Clean dark-themed GUI using ttkthemes

🔄 Basic image preview system inside the app

🛠️ Technologies Used

Python

Tkinter

ttkthemes

Pillow (PIL)

OpenAI API

Base64 decoding

OS file handling

📂 Project Structure
ImageGenerator.py
outputs/

ImageGenerator.py → Main application file

outputs/ → Folder where generated images are saved

⚠️ Make sure the outputs directory exists before running the program.

🔧 Installation
1️⃣ Clone or Download the Project
git clone <your-repo-url>
cd <project-folder>
2️⃣ Install Required Dependencies
pip install openai pillow ttkthemes requests
🔑 Setup OpenAI API Key

Inside ImageGenerator.py, locate:

client = openai.OpenAI(api_key = '')

Replace it with:

client = openai.OpenAI(api_key="YOUR_API_KEY_HERE")

Or preferably, use an environment variable:

import os
client = openai.OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

Then set your key:

Windows:

setx OPENAI_API_KEY "your_key_here"

Mac/Linux:

export OPENAI_API_KEY="your_key_here"
▶️ How to Run
python ImageGenerator.py

The application window will open.

🚀 How It Works
1️⃣ User Input

The user enters a concept in the text box.

Example:

Cyberpunk city at sunset
2️⃣ Prompt Generation

The function:

generate_ideas(user_text, n)

Uses the OpenAI Chat API (gpt-4-turbo) to generate detailed wallpaper prompts including:

Visual style

Lighting

Atmosphere

Color palette

Composition

3️⃣ Image Generation

The function:

generate_images_from_ideas2(ideas)

Sends prompts to gpt-image-1.5

Receives Base64 image data

Decodes and saves images to:

outputs/request_1.jpg
outputs/request_2.jpg
4️⃣ Image Preview

Images are resized and displayed inside the application using:

PIL.ImageTk
🎛️ Interface Overview

Text Input → Enter wallpaper idea

Radio Buttons → Intended to control number of results (currently both set to 2)

Bring it to life → Generate wallpapers

Preview Button → (Currently not connected)

Image Display Area → Shows generated image

⚠️ Known Issues / Improvements

Radio buttons do not change number of generated results (both set to n = 2)

nextImg() and prevImg() have incorrect indexing logic

preview_first() is not fully implemented

API key is hardcoded (should use environment variables)

No error handling for failed API calls

No check if outputs/ folder exists

💡 Suggested Improvements

Add error handling (try/except)

Enable multiple image navigation

Add loading indicator while generating

Add image resolution selector

Improve preview functionality

Add progress bar

Implement threading to prevent UI freezing

📸 Example Use Cases

Custom desktop wallpapers

Digital art inspiration

Concept art ideation

Background images for creative projects

📜 License

This project is for educational and experimental use.
Ensure you comply with OpenAI’s API usage policies when deploying or distributing.

👨‍💻 Author

Developed as an AI-powered creative wallpaper generator using OpenAI models.
<img width="805" height="977" alt="image" src="https://github.com/user-attachments/assets/4722a21f-375b-4fe6-b65a-b02ccedc08c9" />

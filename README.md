# Recoverai

PostWorkout AI is a **privacy-first, local AI application** that analyzes post-workout sports videos and generates actionable performance feedback using **computer vision, a locally hosted Large Language Model (LLM), and a local image-generation model**.

The system is designed to work across different sports and physical activities without depending on cloud-based AI services such as OpenAI, Gemini, or Claude.

---

## 📌 Introduction

Video-based sports analysis can provide valuable information about an athlete's movement, technique, posture, and overall performance. However, many modern AI fitness-analysis solutions depend heavily on cloud APIs.

This creates several challenges:

* **Privacy concerns:** Workout videos contain sensitive personal and biometric information.
* **Internet dependency:** Cloud-based systems require a reliable internet connection.
* **API costs:** Processing large numbers of videos through commercial AI APIs can become expensive.
* **Vendor dependency:** Applications become dependent on external AI platforms.
* **Limited offline capability:** Athletes and coaches may want to analyze videos locally without uploading them to third-party services.

**PostWorkout AI addresses these limitations by creating an entirely local AI workflow.**

The user provides a workout or sports video. The application extracts human-pose information using computer vision, calculates movement statistics, sends the structured analysis to a locally running LLM, and finally generates a visual performance/achievement image using a locally hosted image-generation model.

The complete workflow can operate on the user's own computer.

---

# 🎯 Problem Statement

### Problem

Develop a **local AI-based post-workout video analysis system** capable of analyzing different sports and physical activities and providing meaningful performance feedback.

The system should:

1. Accept a sports/workout video as input.
2. Detect and analyze human body movements.
3. Extract relevant pose and movement information.
4. Generate quantitative movement statistics.
5. Produce a natural-language post-workout analysis.
6. Generate a visual representation based on the analysis.
7. Use a **local LLM** instead of cloud-based language models.
8. Use a **local image-generation model** instead of cloud image-generation APIs.
9. Provide the complete workflow through a user-friendly local application.
10. Be documented and deployable through a GitHub repository.

### Proposed Solution

PostWorkout AI combines:

**Computer Vision + Pose Estimation + Local LLM + Local Image Generation**

into a single workflow.

The default technology stack is:

| Component               | Technology                       |
| ----------------------- | -------------------------------- |
| Video Processing        | OpenCV                           |
| Pose Estimation         | MediaPipe                        |
| Programming Language    | Python                           |
| Local LLM               | Ollama + Llama 3                 |
| Local Image Generation  | ComfyUI + FLUX                   |
| Alternative Image Model | Stable Diffusion + AUTOMATIC1111 |
| Web Interface           | Streamlit                        |
| CLI Interface           | Python CLI                       |
| Version Control         | Git + GitHub                     |

---

# ✨ Features

## 1. 🎥 Sports Video Upload

Users can provide a recorded workout or sports-performance video for analysis.

The system is designed to support a broad range of activities, including:

* Cycling
* Running
* Squats
* Walking
* Gym workouts
* Strength training
* Sports drills
* Fitness exercises
* Other activities involving visible human movement

The system does not require a separate AI model for every sport.

---

## 2. 🧍 Human Pose Detection

The application uses **MediaPipe Pose** and computer vision techniques to identify important human body landmarks.

Examples include:

* Shoulders
* Elbows
* Wrists
* Hips
* Knees
* Ankles
* Head/body position

These landmarks provide the foundation for movement analysis.

---

## 3. 📊 Quantitative Movement Analysis

The extracted pose information can be converted into measurable movement characteristics.

Examples include:

* Joint angles
* Repetition patterns
* Movement range
* Body alignment
* Movement consistency
* Motion frequency
* Approximate activity duration
* Dominant movement/joint
* Movement variability

This converts raw video into structured information that can be interpreted by the AI system.

---

## 4. 🧠 Local LLM Analysis

The structured movement data is passed to a locally running LLM through **Ollama**.

### Default model

**Llama 3**

The LLM generates a post-workout coaching report containing information such as:

* Overall performance
* Movement observations
* Strengths
* Potential technique issues
* Consistency
* Recommendations
* Areas for improvement
* Suggested next steps

Because the LLM runs locally, the analysis does not require sending the workout data to a cloud AI provider.

---

## 5. 🎨 Local AI Image Generation

The generated coaching analysis is converted into a visual-generation prompt.

The prompt is sent to a local image-generation system.

### Default

**ComfyUI + FLUX**

### Alternative

**AUTOMATIC1111 + Stable Diffusion**

The generated image can represent the athlete's workout achievement, performance theme, or visual summary.

This satisfies the requirement that the application contains both:

**Text Generation + Image Generation**

within the same workflow.

---

## 6. 🔒 Privacy-First Architecture

The application is designed around local processing.

### No dependency on:

* OpenAI API
* Gemini API
* Claude API
* Other cloud LLM APIs
* Cloud image-generation APIs

The video and analysis pipeline can remain on the user's local machine.

This makes the architecture particularly suitable for applications involving personal workout footage.

---

## 7. 🖥️ Streamlit Web Interface

The project provides a local Streamlit interface where users can:

1. Upload a video.
2. Start analysis.
3. View movement statistics.
4. View the AI-generated coaching report.
5. Generate an AI visual.
6. Review the complete post-workout result.

---

## 8. 💻 Command-Line Interface

The same analysis pipeline can also be executed from a terminal.

This makes the project useful for:

* Development
* Testing
* Automation
* Batch processing
* Research
* Future integration with other applications

---

## 9. 🔄 Swappable Local AI Backends

The architecture separates the application logic from the AI backends.

The default configuration uses:

```text
Ollama → Llama 3
ComfyUI → FLUX
```

The image-generation backend can alternatively be configured for:

```text
AUTOMATIC1111 → Stable Diffusion
```

This makes the system easier to extend with future local models.

---

# 🏗️ Architecture

The overall workflow is:

```text
                    ┌──────────────────────┐
                    │     Sports Video     │
                    │      Input File      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Video Processing   │
                    │      OpenCV           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Pose Estimation    │
                    │      MediaPipe       │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Movement Statistics  │
                    │ Joint Angles / Motion│
                    │ Repetitions / Trends │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    Local LLM         │
                    │   Ollama + Llama 3   │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
       ┌──────────────────┐       ┌──────────────────┐
       │  Coaching Report │       │ Image Generation │
       │      Text        │       │ Prompt Creation  │
       └──────────────────┘       └────────┬─────────┘
                                           │
                                           ▼
                                ┌────────────────────┐
                                │ Local Image Model  │
                                │ ComfyUI + FLUX      │
                                │ / Stable Diffusion │
                                └─────────┬──────────┘
                                          │
                                          ▼
                                ┌────────────────────┐
                                │  Generated Visual  │
                                │ Performance Image  │
                                └────────────────────┘
```

---

# 🔄 End-to-End Workflow

```text
Video Upload
     ↓
Frame Extraction
     ↓
Pose Detection
     ↓
Landmark Extraction
     ↓
Movement Analysis
     ↓
Statistical Summary
     ↓
Ollama / Llama 3
     ↓
Post-Workout Coaching Report
     ↓
Image Prompt Generation
     ↓
ComfyUI / FLUX
     ↓
AI-Generated Performance Image
     ↓
Final Post-Workout Analysis
```

---

# 🧩 Core Architecture Components

### 1. Video Analysis Layer

Responsible for:

* Reading video files
* Extracting frames
* Processing frames
* Detecting movement

**Technologies:** OpenCV + MediaPipe

### 2. Analytics Layer

Responsible for:

* Landmark processing
* Joint-angle calculations
* Movement statistics
* Activity characteristics

### 3. AI Reasoning Layer

Responsible for:

* Understanding structured movement statistics
* Producing coaching feedback
* Identifying performance patterns
* Creating recommendations
* Generating an image prompt

**Technology:** Ollama + Llama 3

### 4. Image Generation Layer

Responsible for:

* Receiving the generated visual prompt
* Generating an image
* Returning the final visual output

**Technology:** ComfyUI + FLUX

### 5. Application Layer

Provides user interaction through:

* Streamlit Web UI
* Command-Line Interface

---

# 🔐 Local-Only AI Architecture

The project follows the following principle:

```text
                    USER COMPUTER
┌─────────────────────────────────────────────────┐
│                                                 │
│  Video                                          │
│    │                                            │
│    ▼                                            │
│  OpenCV + MediaPipe                             │
│    │                                            │
│    ▼                                            │
│  Movement Analysis                              │
│    │                                            │
│    ▼                                            │
│  Ollama + Llama 3                               │
│    │                                            │
│    ├──────────────► Coaching Report             │
│    │                                            │
│    ▼                                            │
│  ComfyUI + FLUX                                 │
│    │                                            │
│    ▼                                            │
│  Generated Image                                │
│                                                 │
└─────────────────────────────────────────────────┘

             ❌ No Cloud AI API Required
```

---

# 📂 Project Structure

```text
postworkout-ai/
│
├── src/
│   ├── pipeline.py
│   ├── pose_analysis.py
│   ├── llm_client.py
│   └── image_generation.py
│
├── workflows/
│   └── flux_txt2img_api.json
│
├── tests/
│   ├── test_pipeline.py
│   ├── test_pose_analysis.py
│   └── test_clients.py
│
├── analyze.py
├── app_streamlit.py
├── requirements.txt
├── .env.example
├── README.md
├── INTRODUCTION.md
└── .gitignore
```

---

# 🚀 Expected Output

After processing a workout video, the application produces two primary AI outputs:

### 📝 Text Output

A structured post-workout report containing:

```text
Overall Performance
        ↓
Movement Analysis
        ↓
Strengths
        ↓
Potential Issues
        ↓
Recommendations
        ↓
Future Improvement Areas
```

### 🎨 Image Output

A locally generated visual representing the workout/performance analysis.

Therefore:

```text
                VIDEO
                  │
                  ▼
          Computer Vision
                  │
                  ▼
        Movement Statistics
                  │
                  ▼
           Local LLM
          ┌───────┴───────┐
          ▼               ▼
       TEXT             PROMPT
                          │
                          ▼
                  Local Image Model
                          │
                          ▼
                       IMAGE
```

---

# 🎯 Project Objectives

The main objectives of PostWorkout AI are:

1. Build a **sport-agnostic video-analysis pipeline**.
2. Perform human-pose analysis using computer vision.
3. Extract meaningful movement statistics.
4. Use a **local LLM** for intelligent post-workout interpretation.
5. Use a **local image-generation model** for visual output.
6. Avoid cloud AI APIs.
7. Provide both Web UI and CLI access.
8. Maintain a modular and extensible architecture.
9. Protect user workout-video privacy.
10. Provide a reproducible GitHub project with complete documentation.

---

# 🔮 Future Enhancements

Potential future improvements include:

* Sport-specific movement classifiers
* Athlete progress tracking
* Before-vs-after workout comparison
* Multi-person analysis
* Automatic exercise recognition
* Injury-risk indicators
* Advanced biomechanics analysis
* 3D pose estimation
* Heart-rate integration
* Wearable-device integration
* Strava integration
* Athlete performance dashboards
* Personalized training recommendations
* Local database for historical workouts
* Automatic PDF performance reports

---

# 📜 Project Philosophy

PostWorkout AI follows three principles:

### Local

AI processing should be capable of running on the user's own machine.

### Modular

The LLM and image-generation systems should be replaceable without redesigning the entire application.

### Sport-Agnostic

The core computer-vision pipeline should focus on human movement rather than being hard-coded for a single exercise or sport.

---

# 📌 Summary

**PostWorkout AI** combines:

> **Computer Vision + Pose Estimation + Local LLM + Local Image Generation**

to create a complete post-workout video-analysis workflow.

The system transforms:

```text
Workout Video
      ↓
Human Movement
      ↓
Pose Data
      ↓
Movement Statistics
      ↓
AI Coaching Analysis
      ↓
Visual AI Generation
      ↓
Post-Workout Performance Result
```

All while keeping the AI processing **local and independent of cloud AI APIs**.

---

## 🏆 Project Name

**PostWorkout AI — Local AI Sports Performance Analyzer**

### Core Technologies

**Python · OpenCV · MediaPipe · Ollama · Llama 3 · ComfyUI · FLUX · Streamlit · GitHub**

#  Kolam Design and Recreation

A Smart India Hackathon 2024 project that identifies design principles of traditional Kolam art and programmatically recreates them using Computer Vision and Django.

---

##  Overview

Kolam is a traditional South Indian art form drawn using rice powder, chalk, or chalk powder. This project analyzes uploaded Kolam images to detect their underlying grid structure and mathematically recreate them — preserving the cultural essence through technology.

---

##  Problem Statement

Traditional Kolam designs are passed down through generations by observation. There is no systematic way to digitally preserve, analyze, or recreate these patterns. This project bridges that gap using image processing and programmatic design generation.

---

##  Solution Approach

The project uses Computer Vision techniques to analyze Kolam images and recreate their patterns:

- **Dot Detection** — Estimates the grid size from an uploaded image
- **Skeletonization** — Extracts the core line structure of the Kolam
- **Path Tracing** — Traces and recreates the design path mathematically
- **Web Interface** — A Django app to upload images and view recreated Kolams

---
##  Key Features

- Upload a Kolam image for analysis
- Automatic dot-grid estimation
- Skeletonization-based path extraction
- Mathematical recreation of Kolam patterns
- Browser-based visualization using Django
- Preservation of traditional Kolam design principles

##  Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Django |
| Image Processing | OpenCV, opencv-contrib-python |
| Image Manipulation | Pillow |
| Data Handling | NumPy |
| Frontend | HTML, Tailwind CSS |

---

##  Project Structure
```text
SIH-Kolam-Project/
│
├── kolam_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── kolam_generator/
│   ├── migrations/
│   ├── templates/
│   │   └── index.html
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── views.py
│   ├── urls.py
│   ├── kolam_logic.py
│   └── kolam_analysis.py
│
├── media/
│   ├── input/
│   └── output/
│
├── manage.py
├── db.sqlite3
├── requirements.txt
└── README.md
```

##  How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/SIH-Kolam-Project.git
cd SIH-Kolam-Project
```

### 2. Set Up a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run Migrations

```bash
python manage.py migrate
```

### 5. Start the Server

```bash
python manage.py runserver
```

### 6. Open in Browser
http://127.0.0.1:8000/

---
## 🖼️ Sample Outputs

## 📸 Input → Output Comparison

<table>
  <tr>
    <th>Input Image</th>
    <th>Recreated Output</th>
  </tr>

  <tr>
    <td>
      <img src="media/input/kolam_test_image.jpg" width="300"/><br>
      Sample 1 Input
    </td>
    <td>
      <img src="media/output/test_output1.png" width="300"/><br>
      Sample 1 Output
    </td>
  </tr>

  <tr>
    <td>
      <img src="media/input/Kolam_test_image3.png" width="300"/><br>
      Sample 2 Input
    </td>
    <td>
      <img src="media/output/test_output3.png" width="300"/><br>
      Sample 2 Output
    </td>
  </tr>
</table>

---
##  Project Phases

- [x] **Phase 1–3:** Core web app with pre-defined Kolam patterns
- [x] **Phase 4:** Dot detection to estimate grid size from uploaded images
- [x] **Phase 5:** Skeletonization, path tracing, and exact recreation

---

##  Future Improvements

- Support for complex multi-loop Kolam patterns
- Colored and themed Kolam generation
- SVG and PDF export functionality
- Mobile-responsive user interface
- Pattern editing and customization tools
- Machine-learning-assisted Kolam reconstruction
---

## Author

Muskan Gulia

Developed as part of the Smart India Hackathon project exploring the intersection of traditional Indian art and modern computer vision techniques.
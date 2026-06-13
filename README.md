# classCheck | AI-Powered Attendance System Landing Page

Welcome to the frontend repository for the **classCheck** landing page. This landing page is built using **Flask**, **HTML5**, **CSS3 (Vanilla)**, and **JavaScript**. It is designed with premium, modern aesthetics (such as glassmorphism, smooth micro-animations, and vibrant, harmonious color schemes) and is fully mobile responsive.

---

## 🌟 Key Features of classCheck

* **AI Face Analysis**: Advance neural networks recognize student faces from a single class photo, making attendance instant and accurate.
* **Voice Biometric ID**: Student voice recognition offers high-fidelity biometric ID verification without requiring a facial scan.
* **QR-Driven Roster**: Instantly enroll students using unique course QR codes to minimize manual database entry.
* **Responsive Layout**: Tailored viewports for desktop, tablet, and mobile screens.
* **Interactive Mobile Menu**: A smooth, slide-down hamburger menu handles navigation links and call-to-actions on mobile viewports.

---

## 🛠️ Landing Page Tech Stack

* **Backend Framework**: [Flask](https://flask.palletsprojects.com/) (Python)
* **Frontend**: Vanilla HTML5, CSS3, JavaScript (ES6)
* **Typography**: Outfit & Chelsea Market (imported via Google Fonts)
* **Icons**: Inline SVG Icons

---

## 🚀 Running the Landing Page Locally

### Prerequisites
Make sure you have Python (version 3.10+) installed.

### 1. Set Up and Activating the Virtual Environment
Navigate to the root directory of this repository:

**Using PowerShell:**
```powershell
# Activate the virtual environment
.\venv\Scripts\Activate.ps1
```

**Using Command Prompt (cmd):**
```cmd
# Activate the virtual environment
.\venv\Scripts\activate.bat
```

### 2. Install Dependencies
Install the required packages from `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 3. Run the Development Server
Launch the Flask application:
```bash
python app.py
```

By default, the application runs on **`http://127.0.0.1:5002`**. Open this address in your web browser to view the site.

---

## 📂 Repository Structure

```text
├── app.py                  # Flask application entrypoint
├── requirements.txt        # Python dependencies
├── static/
│   ├── css/
│   │   └── style.css       # Core stylesheet containing desktop & responsive rules
│   └── image/              # Visual assets, branding logos, and app screenshots
└── templates/
    └── index.html          # Main HTML structure with mobile hamburger JS script
```

---

## 📱 Mobile Responsiveness Design Details
The design system features a custom CSS media query framework (`max-width: 1200px`, `max-width: 768px`, and `max-width: 480px`):
* **Hamburger Toggle Menu**: Activates a slide-down vertical overlay for smooth, mobile-friendly navigation.
* **Fluid Spacing and Typography**: Title headings scale down automatically on smaller viewports to prevent line breakages.
* **Container Wrapping**: Grid layouts (such as features, journey steps, and footer links) stack into clean columns on mobile.

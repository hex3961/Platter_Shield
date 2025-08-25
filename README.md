ALLERAY - Food Allergen Detection System
<p align="center"> <img src="Alleray_LOGO.jpg" alt="ALLERAY Logo" width="200"/> </p>
ALLERAY is a comprehensive web-based food allergen detection and management system designed to help users identify potential allergens in food products through QR code scanning and provide personalized safety recommendations.

🚀 Features
Core Functionality
Smart QR Code Scanner: Scan food product QR codes using your device's camera

Real-time Allergen Detection: Instantly identify allergens in scanned products

Personalized Safety Alerts: Get customized warnings based on your allergy profile

Alternative Food Suggestions: Discover safe alternatives for foods containing your allergens

User-friendly Interface: Clean, responsive design optimized for mobile and desktop

Key Services
Allergy Profile Management

Create and manage your personal allergen profile

Input and track your specific allergies and sensitivities

Smart Food Scanning

QR code scanning with HTML5 camera integration

Product ingredient analysis and allergen identification

Database-driven ingredient matching

Safety Check & Alerts

Real-time allergen risk assessment

Visual and text-based safety notifications

Comprehensive ingredient breakdown

Safe Alternatives Discovery

AI-powered food alternative recommendations

Filter suggestions based on your dietary restrictions

Maintain your favorite foods safely

🛠️ Technology Stack
Frontend
HTML5: Semantic markup and structure

CSS3: Responsive design with custom styling

JavaScript: Interactive functionality and API integration

HTML5 QR Code Library: Camera-based QR code scanning

Backend Integration
REST API: /api/check_json endpoint for product analysis

JSON Data Exchange: Structured data communication

Real-time Processing: Instant allergen detection and ana📁 Project Structure
text
Platter_Shield/
├── index_1.02.html          # Main application interface
├── styles.css               # Application styling and responsive design
├── Alleray_LOGO.jpg         # Brand logo and visual identity
├── /static/
│   └── client.js            # Client-side JavaScript functionality
└── README.md                # Project documentation
🎨 Design Features
Visual Design
Color Scheme: Forest green (#12372A) primary with cream accents (#FBFADA, #fffcee)

Typography: Clean, readable fonts optimized for accessibility

Responsive Layout: Mobile-first design approach

Modern UI Elements: Card-based service presentation with subtle shadows

User Experience
Intuitive Navigation: Fixed navbar with smooth scrolling

Accessible Design: High contrast colors and clear visual hierarchy

Interactive Elements: Hover effects and responsive buttons

Mobile Optimized: Touch-friendly interface for smartphone users

🚦 Getting Started
Prerequisites
Modern web browser with camera access

Internet connection for QR code library and API calls

Backend server running the allergen detection API

Installation
Clone the repository:

bash
git clone https://github.com/yourusername/Platter_Shield.git
cd Platter_Shield
Open index_1.02.html in your web browser or serve it using a local web server

Ensure your backend API is running and accessible at the configured endpoint

Usage
Navigate to the Application: Open the main interface

Access the Scanner: Click "Scan QR Code" button in the Home section

Grant Camera Permission: Allow browser access to your device camera

Scan Product: Point camera at food product QR code

Review Results: Check allergen detection results and safety recommendations

Explore Services: Use navigation to access different features

🔌 API Integration
Endpoint: /api/check_json
Method: POST
Content-Type: application/json

Request Body:

json
{
  "product": "scanned_product_identifier"
}
Response Format:

json
{
  "product": "Product Name",
  "matched_ingredients": ["ingredient1", "ingredient2"],
  "detected_allergens": ["allergen1", "allergen2"],
  "error": "error_message_if_any"
}
🎯 Target Users
Individuals with Food Allergies: People managing specific food allergies and sensitivities

Parents of Allergic Children: Caregivers ensuring safe food choices for their families

Healthcare Providers: Medical professionals supporting allergy management

Food Service Industry: Restaurants and food providers prioritizing customer safety

🔮 Future Enhancements
Machine Learning Integration: Advanced allergen prediction algorithms

Barcode Support: Extended scanning capabilities beyond QR codes

Social Features: Community-driven food safety ratings and reviews

Offline Mode: Local database for scanning without internet connectivity

Multi-language Support: Localization for global accessibility

Wearable Integration: Smartwatch notifications and quick scanning

📞 Contact & Support
For questions, suggestions, or support, please contact:

Email: sushantrsbth@gmail.com

Project Location: Vellore, Tamil Nadu, India

📄 License
© 2025 ALLERAY. All rights reserved.

ALLERAY - Your gateway to comprehensive allergy solutions.
Eat what you love, Safely.

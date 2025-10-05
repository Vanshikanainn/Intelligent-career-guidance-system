# Intelligent Career Guidance System

A comprehensive web-based platform that helps engineering graduates discover their ideal career paths through intelligent prediction, personalized recommendations, and extensive knowledge resources.

## 🚀 Features

### Core Functionality
- **Career Prediction**: AI-powered career assessment using machine learning algorithms
- **Personalized Recommendations**: Tailored career suggestions based on user profiles
- **Knowledge Network**: Access to blogs, articles, and educational resources
- **Online Courses**: Curated course recommendations for skill development
- **User Authentication**: Secure login and registration system

### Technical Features
- **Machine Learning Integration**: Python-based ML models for career prediction
- **Responsive Design**: Mobile-friendly Bootstrap-based UI
- **Database Integration**: MySQL/PHP backend for user management
- **Interactive UI**: Modern, intuitive user interface with animations

## 🛠️ Technology Stack

### Frontend
- **HTML5/CSS3**: Semantic markup and responsive styling
- **Bootstrap**: Responsive framework for mobile-first design
- **JavaScript/jQuery**: Interactive elements and animations
- **Font Awesome**: Icon library for enhanced UI

### Backend
- **PHP**: Server-side scripting for web functionality
- **Python**: Machine learning models and data processing
- **MySQL**: Database management (assumed from config.php)

### Machine Learning
- **Scikit-learn**: ML algorithms for career prediction
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Flask**: Python web framework for ML API

## 📁 Project Structure

```
CAREERLY/
├── css/                    # Stylesheets
│   ├── bootstrap.min.css
│   ├── font-awesome.min.css
│   └── s.css              # Custom styles
├── js/                     # JavaScript files
│   ├── bootstrap.min.js
│   ├── jquery.min.js
│   └── main.js
├── fonts/                  # Font files
├── img/                    # Images and assets
├── static/                 # Static resources
├── templates/              # HTML templates
├── *.php                   # PHP pages (main, login, register, etc.)
├── *.py                    # Python scripts (ML models)
├── dataset9000.csv         # Training dataset
├── careerlast.pkl          # Trained ML model
└── config.php              # Database configuration
```

## 🔧 Installation & Setup

### Prerequisites
- **Web Server**: Apache/Nginx with PHP support
- **Database**: MySQL
- **Python**: 3.7+ with required packages
- **PHP**: 7.0+ with MySQL extension

### Backend Setup (PHP/MySQL)
1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CAREERLY
   ```

2. **Database Setup**
   - Create a MySQL database
   - Import the database schema (if available)
   - Update `config.php` with your database credentials

3. **Web Server Configuration**
   - Place the project in your web server's root directory
   - Ensure PHP and MySQL extensions are enabled
   - Set proper file permissions

### Machine Learning Setup (Python)
1. **Install Python Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Required Packages**
   - scikit-learn
   - pandas
   - numpy
   - flask
   - joblib

3. **Run ML Service**
   ```bash
   python testapp.py  # or your main ML script
   ```

### Frontend Setup
- The frontend is ready to use with the provided HTML/CSS/JS files
- Ensure all asset paths are correct in your server environment

## 🚀 Usage

### For Users
1. **Registration**: Create an account on the platform
2. **Login**: Access your personalized dashboard
3. **Career Assessment**: Take the intelligent career prediction test
4. **Explore Resources**: Browse courses, blogs, and knowledge materials
5. **Track Progress**: Monitor your career development journey

### For Developers
1. **Local Development**: Set up a local PHP server (XAMPP/WAMP/MAMP)
2. **Database**: Configure local MySQL instance
3. **ML Service**: Run Python Flask server on port 5000
4. **Testing**: Access the application at `http://localhost`

## 🤖 Machine Learning Models

### Career Prediction Algorithm
- **Input**: User responses to career assessment questions
- **Processing**: Feature extraction and preprocessing
- **Model**: Ensemble learning with bagging classifier
- **Output**: Predicted career roles with confidence scores

### Available Career Paths
- Software Developer
- Data Scientist
- AI/ML Specialist
- Cyber Security Specialist
- Network Engineer
- Database Administrator
- And many more engineering roles...

## 📊 Dataset

- **Source**: `dataset9000.csv` - Comprehensive career dataset
- **Features**: Engineering background, skills, interests, personality traits
- **Size**: 9000+ samples for robust model training

## 🎨 UI/UX Features

- **Modern Design**: Gradient backgrounds and contemporary styling
- **Responsive Layout**: Optimized for desktop, tablet, and mobile
- **Interactive Elements**: Hover effects and smooth animations
- **Accessibility**: Semantic HTML and keyboard navigation support

## 🔒 Security Features

- **User Authentication**: Secure login/logout system
- **Session Management**: PHP sessions for user state
- **Input Validation**: Server-side validation for forms
- **SQL Injection Protection**: Prepared statements (recommended)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.
=

## 🔄 Future Enhancements

- [ ] Mobile App Development
- [ ] Advanced ML Models (Deep Learning)
- [ ] Real-time Career Trends Integration
- [ ] Video Content Platform
- [ ] Mentorship Matching System
- [ ] Career Path Visualization
- [ ] Multi-language Support

---


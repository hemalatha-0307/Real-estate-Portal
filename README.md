# 🏠 Real Estate Portal

**A property marketplace built design-first: architecture, UML, SOLID and a test plan before the first line of Flask.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white) ![Flask-Login](https://img.shields.io/badge/Flask--Login-000000?logo=flask&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

A Flask-based web application for managing real estate properties.

## Features
- User registration and login
- Add and view properties
- Favorites

## 🏗️ Architecture
```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, Arial, sans-serif","fontSize":"18px","primaryTextColor":"#0f172a","lineColor":"#9ca3af","edgeLabelBackground":"#ffffff"},"flowchart":{"curve":"basis","nodeSpacing":18,"rankSpacing":38,"padding":10,"diagramPadding":4,"subGraphTitleMargin":{"top":6,"bottom":8}}}}%%
flowchart LR
    subgraph USERS["#nbsp;#nbsp;#nbsp;👥 Users#nbsp;#nbsp;#nbsp;"]
        direction TB
        A1["👤 Buyer"]:::user
        A2["👤 Seller"]:::user
    end

    subgraph FE["#nbsp;#nbsp;#nbsp;💻 Frontend · Jinja#nbsp;#nbsp;#nbsp;"]
        direction TB
        F1["🔐 Login /<br/>Register"]:::fe
        F2["🏘️ Property<br/>Listings"]:::fe
        F3["➕ Add<br/>Property"]:::fe
        F4["❤️ Favorites"]:::fe
    end

    subgraph BE["#nbsp;#nbsp;#nbsp;⚙️ Flask Backend#nbsp;#nbsp;#nbsp;"]
        direction TB
        B1["/login<br/>/register"]:::be
        B2["/properties"]:::be
        B3["/add-property"]:::be
        B4["/toggle-favorite<br/>/favorites"]:::be
        B5["🛡️ Flask-Login<br/>sessions"]:::docs
    end

    subgraph DB["#nbsp;#nbsp;#nbsp;🗄️ SQLite · SQLAlchemy#nbsp;#nbsp;#nbsp;"]
        direction TB
        D1[("users")]:::db
        D2[("properties")]:::db
        D3[("favorites")]:::db
        D4[("property<br/>images")]:::db
    end

    A1 --> F1
    A2 --> F1
    F1 --> F2
    F2 -- seller --> F3
    F2 -- buyer --> F4
    F1 --> B1
    F2 --> B2
    F3 --> B3
    F4 --> B4
    B1 --> B5
    B1 --> D1
    B2 --> D2
    B3 --> D2
    B3 --> D4
    B4 --> D3

    classDef user fill:#ffffff,stroke:#c084fc,stroke-width:2.2px,color:#581c87,rx:16,ry:16
    classDef fe fill:#ffffff,stroke:#60a5fa,stroke-width:2.2px,color:#1e3a8a,rx:16,ry:16
    classDef be fill:#ffffff,stroke:#34d399,stroke-width:2.2px,color:#064e3b,rx:16,ry:16
    classDef docs fill:#ffffff,stroke:#34d399,stroke-width:2px,stroke-dasharray:6 4,color:#065f46,rx:16,ry:16
    classDef db fill:#ffffff,stroke:#fbbf24,stroke-width:2.2px,color:#78350f
    style USERS fill:#f3e8ff,stroke:#e9d5ff,stroke-width:1px,rx:20,ry:20
    style FE fill:#dbeafe,stroke:#bfdbfe,stroke-width:1px,rx:20,ry:20
    style BE fill:#d1fae5,stroke:#a7f3d0,stroke-width:1px,rx:20,ry:20
    style DB fill:#fef3c7,stroke:#fde68a,stroke-width:1px,rx:20,ry:20
    linkStyle 0,1 stroke:#c084fc,stroke-width:2.2px
    linkStyle 2,3,4,5,6,7,8 stroke:#60a5fa,stroke-width:2.2px
    linkStyle 9 stroke:#34d399,stroke-width:2.2px
    linkStyle 10,11,12,13,14 stroke:#fbbf24,stroke-width:2.2px
```

## 📐 Design Documentation
The system was designed end to end before implementation. Each document covers one layer of that design.

| Document | What it covers |
|---|---|
| [Business Architecture](business_architecture.md) | Capabilities, business processes, and the conceptual and logical data models |
| [MVC Architecture](mvc_architecture.md) | How models, views and controllers are split in the Flask app |
| [Class Diagram](class_diagram.md) | UML classes and relationships for User, Property and Review |
| [Sequence Diagrams](sequence_diagrams.md) | Request flows for user registration and writing a review |
| [SOLID Principles](solid_principles.md) | How each SOLID principle applies to the codebase |
| [Test Plan](test_plan.md) | Test strategy and test cases for each user story |
| [CI/CD Pipeline](ci_cd_pipeline.md) | Azure DevOps pipeline design: build, test, deploy to App Service |

## Setup
1. Install dependencies: `pip install -r requirements.txt`
2. Set a secret key: `export SECRET_KEY=your-secret-key` (Windows: `set SECRET_KEY=your-secret-key`)
3. Run the app: `python app.py`

## Project Structure
- `app.py`: Main Flask application (models are defined in `app.py`)
- `templates/`: HTML templates
- `static/`: CSS and static files
- `tests/`: Unit tests

---

## 👩‍💻 Author
**Hemalatha M**  
*I build AI that people rely on, and the systems that keep it honest.*

[GitHub](https://github.com/hemalatha-0307) · [LinkedIn](https://www.linkedin.com/in/hemalatha-m07)

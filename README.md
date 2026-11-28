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
%%{init: {'theme':'base','themeVariables':{'lineColor':'#9AA5B1','fontFamily':'Inter, sans-serif','clusterBkg':'#FAFBFC','clusterBorder':'#D8DEE4'},'flowchart':{'nodeSpacing':20,'rankSpacing':34,'curve':'basis'}}}%%
flowchart LR
    U([👤 Buyer / Seller]):::user --> V[Views<br/>Jinja templates + CSS]:::view
    subgraph APP["⚙️ Flask app (MVC)"]
      direction TB
      C[Controllers<br/>auth · properties · favorites]:::ctrl
      A[Flask-Login<br/>sessions + login_required]:::ctrl
      M[Models · SQLAlchemy<br/>User · Property · Review · Inquiry]:::model
      C --> A
      C --> M
    end
    V <--> C
    M --> DB[(SQLite)]:::db
    C --> UP[(static/uploads<br/>property images)]:::db

    classDef user fill:#FDE2E4,stroke:#F4A6AE,color:#333
    classDef view fill:#E3F6EC,stroke:#9ED9B8,color:#333
    classDef ctrl fill:#FFF4DC,stroke:#F2D28B,color:#333
    classDef model fill:#EFE7FB,stroke:#C6B1EE,color:#333
    classDef db fill:#E2ECFD,stroke:#A7C4F2,color:#333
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

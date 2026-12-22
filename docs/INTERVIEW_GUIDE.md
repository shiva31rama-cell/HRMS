# HostelHub HRMS — Project and Interview Guide

## 1. Explain it simply

HostelHub is a hostel management application with a student-facing Flutter interface, a Node.js backend, a MongoDB database, and a separate Python machine-learning service. Students can view room information, submit maintenance requests and read notices. Staff can manage hostel records and review maintenance requests. A staff-only insights area uses a text classifier to suggest a maintenance category and priority and presents analytics derived from stored maintenance records.

A concise interview introduction:

> “I built a hostel management system that connects a Flutter frontend to a Node/Express REST API and MongoDB. I also developed a separate Python FastAPI service for maintenance-ticket classification and analytics. The ML service uses TF-IDF text features and Multinomial Naive Bayes. The backend controls authentication and staff permissions, and only selected maintenance fields are passed to the ML service.”

## 2. Architecture

```text
Flutter Web / Mobile UI
        |
        | HTTPS + bearer token
        v
Node.js + Express API
        |                  |
        |                  | staff-only ML request
        v                  v
MongoDB / Atlas       Python FastAPI service
                           |
                           v
                  TF-IDF + Multinomial Naive Bayes
                           |
                           v
                  Category / priority suggestion
                  + maintenance analytics
```

Node.js is responsible for authentication, authorization and database access. The Python ML service does not connect directly to MongoDB; the authenticated backend selects the fields sent to the ML service.

## 3. Technology choices

| Technology | Responsibility |
| --- | --- |
| Flutter / Dart | Cross-platform user interface |
| Node.js / Express | REST API, validation, authentication and role checks |
| MongoDB / Atlas | Users, rooms, maintenance requests and notices |
| Python / FastAPI | Separate ML and analytics API |
| scikit-learn | TF-IDF vectorization and Multinomial Naive Bayes |
| JWT | Bearer-token authentication between client and backend |
| Render | Hosting for API and ML service |
| GitHub Pages | Hosting for Flutter Web frontend |
| GitHub Actions | Backend, Flutter build and ML service checks |

## 4. Main user workflow

1. The user opens the Flutter application and signs in.
2. The frontend sends authenticated requests to the Node/Express API.
3. The backend verifies the token and user role before returning protected information.
4. A student can view rooms, submit a maintenance request and read announcements.
5. Staff can manage records and review maintenance tickets.
6. For an authorized ML request, the Node API forwards selected ticket text/fields to the FastAPI service.
7. The ML service converts text to TF-IDF features and predicts a suggested category/priority using the trained Multinomial Naive Bayes model.
8. Staff review the suggestion; it is not an automatic decision or substitute for human judgement.
9. Analytics summarise selected maintenance records from the database.

## 5. ML implementation in plain language

- **Input:** maintenance-ticket text and supported fields.
- **TF-IDF:** converts text into numeric features based on term importance.
- **Multinomial Naive Bayes:** estimates the likely class from the feature representation.
- **Output:** a suggested maintenance category and/or priority.
- **Evaluation:** the training/evaluation script uses a held-out test split and reports class-wise precision, recall, F1, confusion matrices and a majority-class baseline.

Important: the repository's sample dataset contains 60 synthetic educational records. Metrics from this small synthetic dataset demonstrate the evaluation workflow; they do not prove real-world predictive reliability.

## 6. Repository structure

- `app/`: Flutter source, screens, services, widgets and Web shell.
- `backend/`: Node API, validation, server configuration and tests.
- `ml-service/`: FastAPI application, synthetic dataset, training/evaluation script and tests.
- `docs/PROJECT_DOCUMENTATION.md`: project design and implementation notes.
- `docs/USER_GUIDE.md`: setup and user guidance.
- `docs/DWDM_IMPLEMENTATION_GUIDE.md`: ML/DWDM methodology.
- `render.yaml`: API and ML service hosting blueprint.
- `.github/workflows/`: CI/build/deployment workflows.

## 7. Run and test

The main README contains environment setup commands for the Node API, Python service and Flutter client. They run as separate processes during local development.

Useful checks:

```bash
# Backend
cd backend
npm test

# ML service
cd ../ml-service
python -m unittest discover -s . -p test_app.py
python scripts/train_evaluate.py

# Flutter
cd ../app
flutter pub get
flutter analyze
```

Use the actual API URL in Flutter configuration. The example URLs in build commands may only be placeholders for compilation checks.

## 8. Interview questions

**Why separate the ML service?**  
It isolates Python/scikit-learn dependencies and model code from the Node API, while allowing the main backend to keep control of authentication and database access.

**What does TF-IDF do?**  
It represents words in a document based on how important they are in that document relative to the training corpus.

**Why Multinomial Naive Bayes?**  
It is a simple baseline classifier commonly used with non-negative word-count or TF-IDF-style text features. It is fast and interpretable enough for an educational text-classification example.

**Why should staff review the prediction?**  
The dataset is small and synthetic. A model can be wrong or biased by the training examples, so its output should be treated as a suggestion.

**Why not let the ML service access MongoDB directly?**  
Keeping database ownership in the Node backend preserves a clearer security boundary. Only the authenticated, selected data needed for a prediction is forwarded.

**What metrics matter beyond accuracy?**  
Per-class precision, recall and F1, plus a confusion matrix and baseline comparison, especially when class counts are imbalanced.

## 9. Suggested interview demonstration

1. Sign in with an appropriate test account.
2. Show a student maintenance request workflow.
3. Sign in as staff and show maintenance management.
4. Open ML Insights and demonstrate a category/priority suggestion using non-sensitive sample text.
5. Trace the request from Flutter to Node API and then to FastAPI.
6. Show the evaluation script and explain why the synthetic dataset limits the conclusion.

## 10. Honest limitations

- The training dataset is synthetic and small (60 sample rows).
- The classifier is an educational prototype, not a validated maintenance decision system.
- Deployment health checks do not prove every production workflow is configured correctly.
- Free hosting services may sleep or have resource limits.
- Real-world data would need permission, de-identification, quality review and a stronger evaluation plan before model claims are made.

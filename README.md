# Transparent Resource Allocation and Public Welfare Monitoring System

A web-based platform designed to improve transparency, accountability and monitoring in public welfare schemes. The system brings resource allocation, fund utilization, beneficiary management and transaction monitoring together in one place.

## Overview

Managing public welfare schemes involves several activities, including allocating resources, releasing funds, tracking utilization and distributing benefits to eligible beneficiaries.

This project provides a centralized platform to manage these activities, monitor scheme performance and make welfare-related information more accessible. It also includes analytical dashboards and anomaly screening to help identify unusual transaction patterns that may require further investigation.

## Key Features

- **Admin Dashboard:** Centralized management of welfare schemes, beneficiaries, allocations and transactions.
- **Scheme Management:** Create and manage welfare schemes.
- **Resource Allocation:** Track resources allocated to different schemes.
- **Fund Monitoring:** Monitor fund releases and utilization.
- **Beneficiary Management:** Maintain beneficiary records and manage benefit distribution.
- **Beneficiary Portal:** Allows beneficiaries to view their assigned benefits and distribution status.
- **Public Dashboard:** Displays aggregated welfare statistics and financial information without exposing individual beneficiary details.
- **Financial Analytics:** Provides insights into fund allocation, release and utilization.
- **Anomaly Screening:** Uses statistical methods and machine learning techniques to flag unusual transactions for further review.

## Technologies Used

| Component | Technology |
|---|---|
| Backend | Python |
| Web Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL |
| Data Analysis | Pandas |
| Machine Learning | Scikit-learn |
| Anomaly Detection | Isolation Forest and statistical threshold methods |

## Project Structure

```text
Transparent-Resource-Allocation/
│
├── app.py
├── config.py
├── anomaly_detector.py
├── analyze_transactions.py
├── evaluate_anomalies.py
├── generate_test_data.py
│
├── requirements.txt
├── anomaly_evaluation_results.csv
├── synthetic_transactions.csv
│
├── static/
│   └── css/
│       └── style.css
│
└── templates/
    ├── dashboard.html
    ├── schemes.html
    ├── beneficiaries.html
    ├── allocations.html
    ├── transactions.html
    ├── analytics.html
    ├── anomalies.html
    └── ...
```

*The structure above highlights the main uploaded files. Additional templates and resources may be present.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/dhanushba3004/Transparent-Resource-Allocation-and-Public-Welfare-Monitoring-System.git
```

### 2. Navigate to the project directory

```bash
cd Transparent-Resource-Allocation-and-Public-Welfare-Monitoring-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the database

- Install and start MySQL Server.
- Create the project database.
- Configure the database connection settings in `config.py`.
- Ensure the required database tables are created before running the application.

Do not publish real database passwords or sensitive credentials in the repository.

### 6. Run the application

```bash
python app.py
```

Open the application in your browser at:

```text
http://127.0.0.1:5000/
```

## Anomaly Detection

The project includes an anomaly screening component to identify transactions that differ significantly from expected patterns.

The implementation explores:

- Statistical threshold-based anomaly detection.
- Isolation Forest using transaction amount.
- Isolation Forest using multiple transaction features.

The evaluation includes synthetic transaction data containing deliberately unusual records.

Anomaly flags are intended to support further investigation. They do not independently establish fraud or financial misconduct.

## Privacy and Transparency

The system separates administrative and beneficiary information from public-facing analytics.

- Administrators can manage welfare-related records.
- Beneficiaries can view their assigned benefit information.
- Public users can access aggregated statistics.
- Individual beneficiary information is not displayed on the public dashboard.

## Future Enhancements

- Integration with real government welfare datasets.
- More advanced anomaly detection and validation.
- Automated notifications for beneficiaries.
- Enhanced reporting and visualization.
- Improved authentication and role-based access control.
- Deployment on a cloud platform.

## Author

**Dhanush B A**

GitHub: [@dhanushba3004](https://github.com/dhanushba3004)

---

*This project demonstrates how web technologies, database management and analytical techniques can be combined to support more transparent and accountable public welfare administration.*

## Application Screenshots

### 1. Admin Dashboard
![Admin Dashboard](admin-dashboard.png.png)

### 2. Beneficiary Dashboard
![Beneficiary Dashboard](beneficiary-dashboard.png.png)

### 3. Public Analytics Dashboard
![Public Analytics Dashboard](public-dashboard.png.png)

### 4. Anomaly Detection
![Anomaly Detection](anomaly-detection.png.png)


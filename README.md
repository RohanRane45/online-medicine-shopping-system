# Online Medicine Shopping System

A web-based e-commerce platform developed for **Ayodhya Medical, Gadhinglaj** to streamline online medicine browsing, ordering, and inventory management[cite: 8, 16, 19].

> **Note:** This repository hosts the official project report PDF documenting the system analysis (DFDs, ER Diagram), database design, UI screens, reports, and sample source code[cite: 9].

## Objectives
- Provide an accessible, convenient platform to browse and order medicines online from home[cite: 19].
- Display detailed medicine descriptions, manufacturing/expiry dates, and pricing[cite: 19, 31].
- Maintain organized records of categories, pharmaceutical companies, user orders, and customer feedback[cite: 28].

## Tech Stack
- **Frontend:** ASP.NET, HTML, CSS[cite: 40]
- **Backend Language:** C# (`System.Web.UI`, `MySql.Data.MySqlClient`)[cite: 45, 49]
- **Database:** MySQL (RDBMS)[cite: 14, 49]
- **IDE / Tools:** Visual Studio[cite: 40]
- **Methodology:** Classic Waterfall Life Cycle (System Requirement → Analysis → Design → Code → Testing → Maintenance)[cite: 21]

## Key Features
### User Module
- **Registration & Login:** User account creation and authentication (`register` & `login_tbl`)[cite: 28, 34].
- **Browse by Category:** View medicine categories such as *Tablet, Syrup, Suspension, Cream, Drop, Capsule,* and *Ointment*[cite: 37].
- **Browse by Company:** Filter products by pharmaceutical manufacturers (*Sun Pharma, Cipla, Zydus, Lupin, Biocon, Dr. Reddy's, Glenmark, Blue Cross*)[cite: 37].
- **Order & Payment Flow:** Place medicine orders with delivery address and card payment processing[cite: 32].
- **Feedback:** Submit feedback and queries directly through the portal[cite: 38].

### Admin Module
- **Manage Categories & Companies:** Add, update, delete, search, and upload images/logos (`category` & `company`)[cite: 35, 49, 50, 51, 52].
- **Manage Medicines:** Add and maintain medicine records including composition description, manufacturing date, expiry date, quantity, and MRP[cite: 36].
- **Reports:** View structured tables for Category Reports, Company Reports, Medicine Reports, and Feedback Reports[cite: 42, 43].

## Database Design (8 Tables)
| Table Name | Purpose |
| :--- | :--- |
| `category` | Stores medicine category ID, name, image path, and description[cite: 28, 29]. |
| `company` | Stores pharmaceutical company ID, name, logo, and description[cite: 28, 29]. |
| `feedback` | Stores customer email, subject, and feedback description[cite: 28, 29]. |
| `register` | Stores registered user profiles, contact details, and credentials[cite: 28, 30]. |
| `login_tbl` | Stores login credentials (`login_id`, `username`, `password`)[cite: 28, 30]. |
| `medicine` | Stores medicine details including company, category, mfg/exp dates, quantity, and MRP[cite: 28, 31]. |
| `medicine_order` | Stores order ID, medicine name, quantity, total price, delivery address, and payment status[cite: 28, 32]. |
| `payment` | Stores payment records (`med_id`, `med_name`, card info, payable amount)[cite: 28, 32]. |

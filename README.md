# FitMetrics Pro - SQL-Based Health & Fitness Analytics

**SQL-powered Health & Fitness Analytics project** designed to track and analyze personal health data using **Oracle Database**.  
This project simulates a fitness tracking system where users' daily activities such as steps, sleep, workouts, and calorie intake are stored and analyzed through advanced SQL queries.

---

## 📊 Project Overview
**FitMetrics Pro** is a beginner-to-intermediate SQL project aimed at improving database design and query writing skills.  
It focuses on managing health-related data and generating actionable insights using **realistic dummy datasets**.

The project covers:
- Database design and normalization
- Data insertion and management
- Health and fitness analytics
- Use of **window functions**, **aggregate queries**, and **joins** for insights

---

## 📌 Objective
To create a robust health and fitness analytics system that:
- Monitors and tracks users' activity and diet data
- Provides meaningful insights such as leaderboards, trends, and patterns
- Strengthens SQL skills with real-world use cases

---

## 🛠️ Tools & Technologies
- **Database:** Oracle Database 21c Express Edition  
- **Language:** Oracle SQL  
- **IDE/Platform:** Oracle SQL Developer

---

## 📁 Project Structure
FitMetrics Pro/
│
├── FitMetrics Pro/
│ ├── SQL_Scripts/
│ │ ├── create_table.sql # Table creation scripts
│ │ └── insert_table.sql # Insert realistic dummy data
│ │
│ ├── Oracle.sql/
│ │ └── Analysis.sql # Analytical SQL queries
│
└── README.md # Project overview

---

## 👥 Dataset Description
Custom data generated for **20 users**, including:

- **User Info:** Name, gender, age, height, weight  
- **Daily Activity Logs:** Steps, sleep duration, workout minutes, water intake  
- **Meal Logs:** Calories, protein, carbs, fat, and other nutritional data

---

## 🚀 Key Features
✅ **Database Design**
- Normalized tables with proper primary and foreign keys

✅ **Data Management**
- Insertion of realistic, dummy health tracking data for 20 users

✅ **Analytics & Insights**
- Complex SQL queries for:
  - JOIN operations  
  - GROUP BY and HAVING clauses  
  - Window functions like `ROW_NUMBER`, `RANK`, and `AVG OVER`  
  - Weekly trend analysis  
  - Leaderboards for step counts and workouts  
  - Correlation checks between sleep and workouts  

---

## 🔍 Sample Analysis Queries
- Top 5 most active users in the past week  
- Users consuming more than 2000 calories per day  
- Weekly step count leaderboard using `RANK()`  
- Moving average of water intake (window function)  
- Sleep vs. workout correlation query  
- Join-based user summaries for total calories and steps

---

## 📈 Example Insight
> *"Amit Sharma maintained the highest average daily steps last week, while Deepa More consistently met her water intake goal throughout the month."*

---

## ⚡ How to Run the Project
1. Install **Oracle Database 21c XE**  
2. Open **Oracle SQL Developer**  
3. Run the following SQL scripts in order:
   - `create_table.sql`
   - `insert_table.sql`
   - `analysis.sql`
4. Explore the outputs and generate insights

---

## 💡 What I Learned
- Designing a normalized database schema for health analytics  
- Writing efficient and clean SQL queries  
- Using advanced **Oracle SQL window functions** for analysis  
- Building a project structure suitable for GitHub portfolios  
- Turning raw data into meaningful health insights

---

## 📬 Feedback & Contributions
Feedback and suggestions are always welcome!  
If you’d like to contribute, feel free to open an **issue** or **pull request**.

---

## 🙋 About Me

Hi, I'm **Krutik Yograj Kukde** — a B.Tech Civil Engineering student at IIT Guwahati, passionate about Product Management, data analytics, machine learning*, and solving real-world problems through data-driven insights.  

This project demonstrates my SQL skills and interest in **health & fitness analytics**.

- 🌍 From: Maharastra, India  
- 🎓 4th-year student, IIT Guwahati  
- 💼 Career interests: **Product Management & Data Analytics**
- 📫 Connect with me: [LinkedIn](https://www.linkedin.com/in/krutik-kukde-383390281/)

---

## 📜 License
This project is open-sourced under the MIT License — feel free to use and modify with proper attribution.

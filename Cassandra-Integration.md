1. CREATE TABLE emp1.emp_data (satisfaction_level float, last_evaluation float, number_project text, average_montly_hours text, time_spend_company text, Work_accident text, left text, promotion_last_5years text, sales text, salary text, PRIMARY KEY(satisfaction_level)) ;

2. COPY emp1.emp_data FROM '/home/awantik/JPM/HR_comma_sep.csv' WITH DELIMITER = ',' AND HEADER = TRUE;


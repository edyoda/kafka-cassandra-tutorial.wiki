1. CREATE TABLE emp1.emp_data (satisfaction_level float, last_evaluation float, number_project text, average_montly_hours text, time_spend_company text, Work_accident text, left text, promotion_last_5years text, sales text, salary text, PRIMARY KEY(satisfaction_level)) ;

2. COPY emp1.emp_data FROM '/home/awantik/JPM/HR_comma_sep.csv' WITH DELIMITER = ',' AND HEADER = TRUE;

CREATE TABLE jpm.house_rental_data2 (id int, Sqft text, Floor text, TotalFloor text, Bedroom text, LivingRoom text, Bathroom text, Price text, PRIMARY KEY(id));

COPY jpm.house_rental_data FROM '/home/awantik/Downloads/house_rental_data.csv.txt' WITH DELIMITER = ',' AND HEADER = TRUE;

3. Run spark with kafka
~/Downloads/spark-2.4.0-bin-hadoop2.7/bin/spark-submit --master local --jars spark-sql-kafka-0-10_2.11-2.4.0.jar,spark-streaming_2.11-2.4.0.jar,kafka-clients-0.11.0.3.jar,jsr166e-1.1.0.jar spark_json_kafka.py


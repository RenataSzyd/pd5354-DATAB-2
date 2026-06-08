# pd5354-DATAB-2

**Schema (MySQL v5.7)**

    CREATE TABLE patients (
        patient_id INT PRIMARY KEY,
    	name VARCHAR(255),
    	age SMALLINT,
    	gender VARCHAR(10)
    );
    
    INSERT INTO patients (patient_id, name, age, gender)
    VALUES 
    (1, 'John Doe', 30, 'M'),
    (2,	'Jane Smith', 25, 'F'),
    (3, 'Alice Brown', 35, 'F'),
    (4, 'Bob Johnson', 40, 'M'),
    (5, 'Emma Wilson', 50,	'F'),
    (6,	'Chris Taylor', 45,	'M'),
    (7,	'Sophia Davis',	28,	'F');
    
    CREATE TABLE tests (
        test_id INT PRIMARY KEY,
        patient_id INT,
    	test_name VARCHAR(255),
    	result DECIMAL(8,2),
    	test_date DATE,
    FOREIGN KEY (patient_id) REFERENCES patients(patient_id)
    );
    
    INSERT INTO tests (test_id, patient_id, test_name, result, test_date)
    VALUES 
    (1, 1, 'Blood Sugar', 85.50, '2023-10-01'),
    (2,	1,	'Cholesterol', 200.00, '2023-10-03'),
    (3,	2,	'Blood Sugar', 95.00, '2023-10-02'),
    (4,	3,	'Cholesterol', 180.00, '2023-10-04'),
    (5,	4,	'Blood Sugar', 120.00,	'2023-10-05'),
    (6,	5,	'Cholesterol', 210.00, '2023-10-06'),
    (7,	5,	'Blood Sugar', 98.00, '2023-10-07'),
    (8,	6,	'Cholesterol', 190.00, '2023-10-08'),
    (9,	6,	'Blood Sugar', 110.00, '2023-10-09'),
    (10, 7,	'Blood Sugar', 92.00, '2023-10-10'),
    (11, 7,	'Cholesterol', 170.00, '2023-10-11'),
    (12, 1,	'Vitamin D', 30.00, '2023-10-12'),
    (13, 3,	'Vitamin D', 28.00, '2023-10-13'),
    (14, 5,	'Blood Sugar', 105.00, '2023-10-14'),
    (15, 2,	'Cholesterol', 190.00, '2023-10-15');
    
    

---

**Query #1**

    SELECT name, test_name, result, test_date
    FROM patients
    INNER JOIN tests
      ON patients.patient_id = tests.patient_id
    WHERE test_name = 'Blood Sugar'
    ORDER BY name;

| name         | test_name   | result | test_date  |
| ------------ | ----------- | ------ | ---------- |
| Bob Johnson  | Blood Sugar | 120.0  | 2023-10-05 |
| Chris Taylor | Blood Sugar | 110.0  | 2023-10-09 |
| Emma Wilson  | Blood Sugar | 98.0   | 2023-10-07 |
| Emma Wilson  | Blood Sugar | 105.0  | 2023-10-14 |
| Jane Smith   | Blood Sugar | 95.0   | 2023-10-02 |
| John Doe     | Blood Sugar | 85.5   | 2023-10-01 |
| Sophia Davis | Blood Sugar | 92.0   | 2023-10-10 |

---
**Query #2**

    SELECT AVG(result) AS avg_blood_sugar
    FROM tests
    WHERE test_name = 'Blood Sugar';

| avg_blood_sugar |
| --------------- |
| 100.785714      |

---
**Query #3**

    SELECT name, test_date, result
    FROM patients
    INNER JOIN tests
        ON patients.patient_id = tests.patient_id
    WHERE result = (
          SELECT MAX(result)
          FROM tests
          WHERE test_name = 'Cholesterol'
      );

| name        | test_date  | result |
| ----------- | ---------- | ------ |
| Emma Wilson | 2023-10-06 | 210.0  |

---
**Query #4**

    SELECT name, test_name,
        CASE
            WHEN test_name = 'Blood Sugar' AND result < 100 THEN 'Normalny'
            WHEN test_name = 'Blood Sugar' AND result >= 100 THEN 'Wysoki'
            WHEN test_name = 'Cholesterol' AND result < 200 THEN 'Normalny'
            WHEN test_name = 'Cholesterol' AND result >= 200 THEN 'Wysoki'
        END AS poziom
    FROM patients
    INNER JOIN tests
        ON patients.patient_id = tests.patient_id
    WHERE test_name IN ('Blood Sugar', 'Cholesterol');

| name         | test_name   | poziom   |
| ------------ | ----------- | -------- |
| John Doe     | Blood Sugar | Normalny |
| John Doe     | Cholesterol | Wysoki   |
| Jane Smith   | Blood Sugar | Normalny |
| Alice Brown  | Cholesterol | Normalny |
| Bob Johnson  | Blood Sugar | Wysoki   |
| Emma Wilson  | Cholesterol | Wysoki   |
| Emma Wilson  | Blood Sugar | Normalny |
| Chris Taylor | Cholesterol | Normalny |
| Chris Taylor | Blood Sugar | Wysoki   |
| Sophia Davis | Blood Sugar | Normalny |
| Sophia Davis | Cholesterol | Normalny |
| Emma Wilson  | Blood Sugar | Wysoki   |
| Jane Smith   | Cholesterol | Normalny |

---
**Query #5**

    SELECT name
    FROM patients
    INNER JOIN tests
        ON patients.patient_id = tests.patient_id
    WHERE test_name IN ('Blood Sugar', 'Vitamin D')
    GROUP BY patients.patient_id, name
    HAVING COUNT(DISTINCT test_name) = 2;

| name     |
| -------- |
| John Doe |

---

[View on DB Fiddle](https://www.db-fiddle.com/f/nV8RZrto8gGeXYghsS271g/0)

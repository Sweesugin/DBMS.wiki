-- Creating the modified AttendanceRecords table
CREATE TABLE AttendanceRecords (
    record_id INT PRIMARY KEY,
    attendee_name VARCHAR(100) NOT NULL,
    attendance_date DATE DEFAULT CURRENT_DATE,
    check_in_time TIME,
    check_out_time TIME,
    status VARCHAR(10) CHECK (status IN ('Present', 'Absent', 'Late'))
);

INSERT INTO AttendanceRecords (record_id, attendee_name, attendance_date, check_in_time, check_out_time, status) VALUES
    (1, 'Amit', '2024-10-01', '09:00:00', '17:00:00', 'Present'),
    (2, 'Rita', '2024-10-01', NULL, NULL, 'Absent'),
    (3, 'Sanjay', '2024-10-02', '09:15:00', '17:05:00', 'Late'),
    (4, 'Priya', '2024-10-02', '09:00:00', '17:00:00', 'Present'),
    (5, 'Arjun', '2024-10-03', '09:30:00', '17:10:00', 'Late');
SELECT * FROM AttendanceRecords;
![Screenshot_20241104-203428_Chrome](https://github.com/user-attachments/assets/9e46e0e2-e4bd-4f52-b5ac-333b3e9e9f40)

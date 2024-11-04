
CREATE TABLE AttendanceRecords (
    record_id INT PRIMARY KEY,
    attendee_id INT,
    attendee_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10) CHECK (status IN ('Present', 'Absent', 'Late'))
);

-- Inserting data into AttendanceRecords
INSERT INTO AttendanceRecords (record_id, attendee_id, attendee_name, attendance_date, status) VALUES
    (1, 101, 'Amit', '2024-10-01', 'Present'),
    (2, 102, 'Rita', '2024-10-01', 'Absent'),
    (3, 103, 'Sanjay', '2024-10-02', 'Late'),
    (4, 104, 'Priya', '2024-10-02', 'Present'),
    (5, 105, 'Arjun', '2024-10-03', 'Absent');

SELECT * FROM AttendanceRecords;
![Screenshot_20241104-202427_Chrome](https://github.com/user-attachments/assets/20027a0f-467d-4ff3-939b-3efad2577fc5)

CREATE TABLE Event (
    event_id INT PRIMARY KEY,
    event_name VARCHAR(100),
    event_date DATE
);

INSERT INTO Event (event_id, event_name, event_date) VALUES
    (1, 'Team Meeting', '2024-10-01'),
    (2, 'Project Launch', '2024-10-02'),
    (3, 'Year-End Review', '2024-10-03'),
    (4, 'Annual Conference', '2024-10-04');
![Screenshot_20241104-202409_Chrome](https://github.com/user-attachments/assets/06b5539e-3fd9-41ea-a0c6-6f609335c146)

SELECT AttendanceRecords.attendee_name, AttendanceRecords.status, Event.event_name, Event.event_date
FROM AttendanceRecords
INNER JOIN Event ON AttendanceRecords.attendance_date = Event.event_date;
![Screenshot_20241104-201625_Chrome](https://github.com/user-attachments/assets/ca6a7393-478f-4439-956a-6b66bec773f7)
SELECT AttendanceRecords.attendee_name, AttendanceRecords.status, Event.event_name, Event.event_date
FROM AttendanceRecords
LEFT JOIN Event ON AttendanceRecords.attendance_date = Event.event_date;
![Screenshot_20241104-201809_Chrome](https://github.com/user-attachments/assets/0c03693c-c1b6-4c9d-b32b-a5b63fccd1f8)

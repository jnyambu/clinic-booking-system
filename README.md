<<<<<<< HEAD
-- clinic_db.sql
-- Clinic Booking System
-- Requires MySQL 8.0+ (InnoDB, utf8mb4)

CREATE DATABASE IF NOT EXISTS clinic_db
  CHARACTER SET = utf8mb4CREATE 

  COLLATE = utf8mb4_general_ci;
USE clinic_db;
-- ---------------------------------------------------------
-- Table: patients
-- ---------------------------------------------------------
CREATE TABLE patients (
  patient_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE,
  gender ENUM('Male','Female','Other') DEFAULT 'Other',
  email VARCHAR(255),
  phone VARCHAR(30),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (patient_id),
  UNIQUE KEY uq_patients_email (email),
  UNIQUE KEY uq_patients_phone (phone)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: doctors
-- ---------------------------------------------------------
CREATE TABLE doctors (
  doctor_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  title VARCHAR(50), -- e.g., Dr., Prof.
  email VARCHAR(255),
  phone VARCHAR(30),
  hire_date DATE,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (doctor_id),
  UNIQUE KEY uq_doctors_email (email),
  UNIQUE KEY uq_doctors_phone (phone)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: specialties
-- ---------------------------------------------------------
CREATE TABLE specialties (
  specialty_id SMALLINT UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(100) NOT NULL,
  description TEXT,
  PRIMARY KEY (specialty_id),
  UNIQUE KEY uq_specialty_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Junction table: doctor_specialties  (Many-to-Many)
-- A doctor can have multiple specialties and a specialty many doctors
-- ---------------------------------------------------------
CREATE TABLE doctor_specialties (
  doctor_id INT UNSIGNED NOT NULL,
  specialty_id SMALLINT UNSIGNED NOT NULL,
  assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (doctor_id, specialty_id),
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (specialty_id) REFERENCES specialties(specialty_id) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: rooms
-- ---------------------------------------------------------
CREATE TABLE rooms (
  room_id SMALLINT UNSIGNED NOT NULL AUTO_INCREMENT,
  room_number VARCHAR(20) NOT NULL,
  floor TINYINT,
  type ENUM('Consultation','Treatment','Operating','Observation') DEFAULT 'Consultation',
  is_active BOOLEAN DEFAULT TRUE,
  PRIMARY KEY (room_id),
  UNIQUE KEY uq_room_number (room_number)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: appointment_statuses (lookup)
-- ---------------------------------------------------------
CREATE TABLE appointment_statuses (
  status_id TINYINT UNSIGNED NOT NULL AUTO_INCREMENT,
  code VARCHAR(30) NOT NULL, -- e.g., SCHEDULED, CANCELLED, COMPLETED, NO_SHOW
  description VARCHAR(255),
  PRIMARY KEY (status_id),
  UNIQUE KEY uq_status_code (code)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Seed standard statuses
INSERT INTO appointment_statuses (code, description)
  VALUES
    ('SCHEDULED','Appointment scheduled and pending'),
    ('CHECKED_IN','Patient checked in'),
    ('COMPLETED','Appointment completed'),
    ('CANCELLED','Appointment cancelled'),
    ('NO_SHOW','Patient did not show up')
  ON DUPLICATE KEY UPDATE code=VALUES(code);

-- ---------------------------------------------------------
-- Table: appointments
-- ---------------------------------------------------------
CREATE TABLE appointments (
  appointment_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  patient_id INT UNSIGNED NOT NULL,
  doctor_id INT UNSIGNED NOT NULL,
  status_id TINYINT UNSIGNED NOT NULL DEFAULT 1,
  room_id SMALLINT UNSIGNED,
  scheduled_start DATETIME NOT NULL,
  scheduled_end DATETIME NOT NULL,
  reason VARCHAR(500),
  notes TEXT,
  created_by VARCHAR(100),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (appointment_id),
  CONSTRAINT chk_appointment_times CHECK (scheduled_end > scheduled_start),
  FOREIGN KEY (patient_id) REFERENCES patients(patient_id) ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id) ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY (status_id) REFERENCES appointment_statuses(status_id) ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY (room_id) REFERENCES rooms(room_id) ON DELETE SET NULL ON UPDATE CASCADE,
  -- Prevent double-booking: same doctor cannot have overlapping appointment start at same datetime
  UNIQUE KEY uq_doctor_start (doctor_id, scheduled_start)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Note: The unique on (doctor_id, scheduled_start) is a simple guard against identical start times.
-- For full overlap prevention you'd implement application-level checks or add more complex constraints/triggers.

-- ---------------------------------------------------------
-----------------------------------------------
-- clinic_db.sql
-- Clinic Booking System
-- Requires MySQL 8.0+ (InnoDB, utf8mb4)
CREATE DATABASE IF NOT EXISTS clinic_db
  COLLATE = utf8mb4_general_ci;
USE clinic_db;

CREATE TABLE insurances (
  insurance_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  provider_name VARCHAR(255) NOT NULL,
  contact_phone VARCHAR(30),
  website VARCHAR(255),
  PRIMARY KEY (insurance_id),
  UNIQUE KEY uq_insurance_provider (provider_name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Junction table: patient_insurances (One patient may have many insurance policies)
-- ---------------------------------------------------------
CREATE TABLE patient_insurances (
  patient_insurance_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  patient_id INT UNSIGNED NOT NULL,
  insurance_id INT UNSIGNED NOT NULL,
  policy_number VARCHAR(100) NOT NULL,
  coverage_start DATE,
  coverage_end DATE,
  is_primary BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (patient_insurance_id),
  UNIQUE KEY uq_patient_policy (patient_id, policy_number),
  FOREIGN KEY (patient_id) REFERENCES patients(patient_id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (insurance_id) REFERENCES insurances(insurance_id) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: medications
-- ---------------------------------------------------------
CREATE TABLE medications (
  medication_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(255) NOT NULL,
  brand VARCHAR(255),
  description TEXT,
  primary_strength VARCHAR(50), -- e.g., "500 mg"
  is_active BOOLEAN DEFAULT TRUE,
  PRIMARY KEY (medication_id),
  UNIQUE KEY uq_medication_name_brand (name, brand)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: prescriptions
-- ---------------------------------------------------------
CREATE TABLE prescriptions (
  prescription_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  patient_id INT UNSIGNED NOT NULL,
  doctor_id INT UNSIGNED NOT NULL,
  appointment_id BIGINT UNSIGNED,
  issued_date DATE NOT NULL DEFAULT (CURRENT_DATE),
  notes TEXT,
  PRIMARY KEY (prescription_id),
  FOREIGN KEY (patient_id) REFERENCES patients(patient_id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id) ON DELETE RESTRICT ON UPDATE CASCADE,
  FOREIGN KEY (appointment_id) REFERENCES appointments(appointment_id) ON DELETE SET NULL ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Junction table: prescription_medications (Many-to-Many with extra columns)
-- ---------------------------------------------------------
CREATE TABLE prescription_medications (
  prescription_id BIGINT UNSIGNED NOT NULL,
  medication_id INT UNSIGNED NOT NULL,
  dose VARCHAR(100) NOT NULL,       -- e.g., "500 mg"
  frequency VARCHAR(100) NOT NULL,  -- e.g., "Twice daily"
  duration_days SMALLINT UNSIGNED,  -- e.g., 7
  instructions TEXT,
  PRIMARY KEY (prescription_id, medication_id),
  FOREIGN KEY (prescription_id) REFERENCES prescriptions(prescription_id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (medication_id) REFERENCES medications(medication_id) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: invoices
-- (One-to-One-ish with appointment: one appointment can generate one invoice)
-- ---------------------------------------------------------
CREATE TABLE invoices (
  invoice_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  appointment_id BIGINT UNSIGNED NOT NULL,
  patient_id INT UNSIGNED NOT NULL,
  total_amount DECIMAL(10,2) NOT NULL DEFAULT 0.00,
  currency CHAR(3) DEFAULT 'USD',
  issued_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  due_at DATETIME,
  status ENUM('UNPAID','PARTIAL','PAID','VOID') DEFAULT 'UNPAID',
  PRIMARY KEY (invoice_id),
  UNIQUE KEY uq_invoice_appointment (appointment_id),
  FOREIGN KEY (appointment_id) REFERENCES appointments(appointment_id) ON DELETE CASCADE ON UPDATE CASCADE,
  FOREIGN KEY (patient_id) REFERENCES patients(patient_id) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Table: payments
-- ---------------------------------------------------------
CREATE TABLE payments (
  payment_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  invoice_id BIGINT UNSIGNED NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  method ENUM('CASH','CARD','INSURANCE','TRANSFER','OTHER') DEFAULT 'CASH',
  reference VARCHAR(255),
  paid_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  recorded_by VARCHAR(100),
  PRIMARY KEY (payment_id),
  FOREIGN KEY (invoice_id) REFERENCES invoices(invoice_id) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Optional: doctor_availability (One-to-Many)
-- A doctor's recurring or ad-hoc available slots (for scheduling help)
-- ---------------------------------------------------------
CREATE TABLE doctor_availability (
  availability_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  doctor_id INT UNSIGNED NOT NULL,
  available_from DATETIME NOT NULL,
  available_to DATETIME NOT NULL,
  note VARCHAR(255),
  PRIMARY KEY (availability_id),
  CONSTRAINT chk_availability_times CHECK (available_to > available_from),
  FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- ---------------------------------------------------------
-- Useful Indexes for lookups
-- ---------------------------------------------------------
CREATE INDEX idx_appointments_patient ON appointments(patient_id);
CREATE INDEX idx_appointments_doctor ON appointments(doctor_id);
CREATE INDEX idx_prescriptions_patient ON prescriptions(patient_id);
CREATE INDEX idx_invoices_patient ON invoices(patient_id);

-- ---------------------------------------------------------
-- Example: A simple view showing upcoming appointments (optional)
-- ---------------------------------------------------------
DROP VIEW IF EXISTS v_upcoming_appointments;
CREATE VIEW v_upcoming_appointments AS
SELECT
  a.appointment_id,
  a.scheduled_start,
  a.scheduled_end,
  p.patient_id,
  CONCAT(p.first_name,' ',p.last_name) AS patient_name,
  d.doctor_id,
  CONCAT(d.first_name,' ',d.last_name) AS doctor_name,
  s.code AS status
FROM appointments a
JOIN patients p ON a.patient_id = p.patient_id
JOIN doctors d ON a.doctor_id = d.doctor_id
JOIN appointment_statuses s ON a.status_id = s.status_id
WHERE a.scheduled_start >= NOW();

-- ---------------------------------------------------------
-- Final notes:
-- - Use application logic to enforce complex business rules such as overlapping appointment prevention across time windows.
-- - Consider triggers if you want automatic invoice creation after appointment completion (not included here).
-- - All tables use InnoDB to support transactions and FK constraints.
-- ------------------------------------------------------






=======
# clinic-booking-system
>>>>>>> 479898014cee6306b31b13536c256c4eec246afe

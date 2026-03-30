# Create, sequence, trigger



\#####################(((((1)))))########################



CREATE TABLE Airlines (
AirlineID NUMBER PRIMARY KEY,
Name VARCHAR2(100)
);

CREATE SEQUENCE airlines\_seq START WITH 1 INCREMENT BY 1;

CREATE OR REPLACE TRIGGER airlines\_trg
BEFORE INSERT ON Airlines
FOR EACH ROW
BEGIN
SELECT airlines\_seq.NEXTVAL INTO :NEW.AirlineID FROM dual;
END;
/



\#####################(((((2)))))########################



CREATE TABLE AircraftAssignments (
AssignID NUMBER PRIMARY KEY,
AircraftID NUMBER,
FlightID NUMBER,
FOREIGN KEY (AircraftID) REFERENCES Aircraft(AircraftID),
FOREIGN KEY (FlightID) REFERENCES Flights(FlightID)
);



CREATE SEQUENCE aircraft\_assign\_seq START WITH 1;



CREATE OR REPLACE TRIGGER aircraft\_assign\_trg
BEFORE INSERT ON AircraftAssignments
FOR EACH ROW
BEGIN
SELECT aircraft\_assign\_seq.NEXTVAL INTO :NEW.AssignID FROM dual;
END;
/



\#####################(((((3)))))########################



CREATE TABLE Aircraft (
AircraftID NUMBER PRIMARY KEY,
Model VARCHAR2(50),
Capacity NUMBER,
Status VARCHAR2(20),
AirlineID NUMBER,
FOREIGN KEY (AirlineID) REFERENCES Airlines(AirlineID)
);

CREATE SEQUENCE aircraft\_seq START WITH 1;

CREATE OR REPLACE TRIGGER aircraft\_trg
BEFORE INSERT ON Aircraft
FOR EACH ROW
BEGIN
SELECT aircraft\_seq.NEXTVAL INTO :NEW.AircraftID FROM dual;
END;
/



\#####################(((((4)))))########################



CREATE TABLE Flights (
FlightID NUMBER PRIMARY KEY,
SourceAirportID NUMBER,
DestinationAirportID NUMBER,
Distance NUMBER,
Duration NUMBER,
FOREIGN KEY (SourceAirportID) REFERENCES Airports(AirportID),
FOREIGN KEY (DestinationAirportID) REFERENCES Airports(AirportID)
);

CREATE SEQUENCE flights\_seq START WITH 1;

CREATE OR REPLACE TRIGGER flights\_trg
BEFORE INSERT ON Flights
FOR EACH ROW
BEGIN
SELECT flights\_seq.NEXTVAL INTO :NEW.FlightID FROM dual;
END;
/



\#####################(((((5)))))########################



CREATE TABLE FlightSchedules (
ScheduleID NUMBER PRIMARY KEY,
FlightID NUMBER,
AircraftID NUMBER,
DepartureTime DATE,
ArrivalTime DATE,
FOREIGN KEY (FlightID) REFERENCES Flights(FlightID),
FOREIGN KEY (AircraftID) REFERENCES Aircraft(AircraftID)
);

CREATE SEQUENCE schedules\_seq START WITH 1;

CREATE OR REPLACE TRIGGER schedules\_trg
BEFORE INSERT ON FlightSchedules
FOR EACH ROW
BEGIN
SELECT schedules\_seq.NEXTVAL INTO :NEW.ScheduleID FROM dual;
END;
/



\#####################(((((6)))))########################



CREATE TABLE FlightDelays (
DelayID NUMBER PRIMARY KEY,
FlightID NUMBER,
DelayTime NUMBER,
Reason VARCHAR2(100),
FOREIGN KEY (FlightID) REFERENCES Flights(FlightID)
);

CREATE SEQUENCE delay\_seq START WITH 1;

CREATE OR REPLACE TRIGGER delay\_trg
BEFORE INSERT ON FlightDelays
FOR EACH ROW
BEGIN
SELECT delay\_seq.NEXTVAL INTO :NEW.DelayID FROM dual;
END;
/



\#####################(((((7)))))########################



CREATE TABLE Pilots (
PilotID NUMBER PRIMARY KEY,
Name VARCHAR2(100),
LicenseNumber VARCHAR2(50)
);

CREATE SEQUENCE pilot\_seq START WITH 1;

CREATE OR REPLACE TRIGGER pilot\_trg
BEFORE INSERT ON Pilots
FOR EACH ROW
BEGIN
SELECT pilot\_seq.NEXTVAL INTO :NEW.PilotID FROM dual;
END;
/



\#####################(((((8)))))########################



CREATE TABLE PilotAssignments (
AssignmentID NUMBER PRIMARY KEY,
PilotID NUMBER,
FlightID NUMBER,
Role VARCHAR2(50),
FOREIGN KEY (PilotID) REFERENCES Pilots(PilotID),
FOREIGN KEY (FlightID) REFERENCES Flights(FlightID)
);

CREATE SEQUENCE pilot\_assign\_seq START WITH 1;

CREATE OR REPLACE TRIGGER pilot\_assign\_trg
BEFORE INSERT ON PilotAssignments
FOR EACH ROW
BEGIN
SELECT pilot\_assign\_seq.NEXTVAL INTO :NEW.AssignmentID FROM dual;
END;
/



\#####################(((((9)))))########################



CREATE TABLE Tickets (
TicketID NUMBER PRIMARY KEY,
BookingID NUMBER,
SeatNumber VARCHAR2(10),
FOREIGN KEY (BookingID) REFERENCES Bookings(BookingID)
);

CREATE SEQUENCE ticket\_seq START WITH 1;

CREATE OR REPLACE TRIGGER ticket\_trg
BEFORE INSERT ON Tickets
FOR EACH ROW
BEGIN
SELECT ticket\_seq.NEXTVAL INTO :NEW.TicketID FROM dual;
END;
/



\#####################(((((10)))))########################



CREATE TABLE MaintenanceRecords (
MaintenanceID NUMBER PRIMARY KEY,
AircraftID NUMBER,
Date\_ DATE,
Status VARCHAR2(50),
FOREIGN KEY (AircraftID) REFERENCES Aircraft(AircraftID)
);

CREATE SEQUENCE maintenance\_seq START WITH 1;

CREATE OR REPLACE TRIGGER maintenance\_trg
BEFORE INSERT ON MaintenanceRecords
FOR EACH ROW
BEGIN
SELECT maintenance\_seq.NEXTVAL INTO :NEW.MaintenanceID FROM dual;
END;
/





\#####################(((((11)))))########################



CREATE TABLE Passengers (
PassengerID NUMBER PRIMARY KEY,
Name VARCHAR2(100),
PassportNo VARCHAR2(50)
);

CREATE SEQUENCE passenger\_seq START WITH 1;

CREATE OR REPLACE TRIGGER passenger\_trg
BEFORE INSERT ON Passengers
FOR EACH ROW
BEGIN
SELECT passenger\_seq.NEXTVAL INTO :NEW.PassengerID FROM dual;
END;
/



\#####################(((((12)))))########################



CREATE TABLE Bookings (
BookingID NUMBER PRIMARY KEY,
PassengerID NUMBER,
FlightID NUMBER,
FOREIGN KEY (PassengerID) REFERENCES Passengers(PassengerID),
FOREIGN KEY (FlightID) REFERENCES Flights(FlightID)
);

CREATE SEQUENCE booking\_seq START WITH 1;

CREATE OR REPLACE TRIGGER booking\_trg
BEFORE INSERT ON Bookings
FOR EACH ROW
BEGIN
SELECT booking\_seq.NEXTVAL INTO :NEW.BookingID FROM dual;
END;
/













# Insert



\#####################((((( Insert )))))########################

INSERT INTO Airlines(Name) VALUES ('IndiGo');
INSERT INTO Airlines(Name) VALUES ('Air India');



INSERT INTO Aircraft(Model, Capacity, Status, AirlineID)
VALUES ('A320', 180, 'Active', 1);

INSERT INTO Aircraft(Model, Capacity, Status, AirlineID)
VALUES ('B737', 160, 'Active', 2);



INSERT INTO Flights(SourceAirportID, DestinationAirportID, Distance, Duration)
VALUES (1, 2, 800, 90);

INSERT INTO Flights(SourceAirportID, DestinationAirportID, Distance, Duration)
VALUES (2, 3, 1200, 120);



INSERT INTO Pilots(Name, LicenseNumber)
VALUES ('Raj Mehta', 'LIC123');

INSERT INTO Pilots(Name, LicenseNumber)
VALUES ('Amit Shah', 'LIC456');



INSERT INTO Passengers(Name, PassportNo)
VALUES ('Shreena Patel', 'P12345');

INSERT INTO Passengers(Name, Passport No)
VALUES ('Dhyey Patel', 'P67890');



INSERT INTO FlightSchedules(FlightID, AircraftID, DepartureTime, ArrivalTime)
VALUES (1, 1, SYSDATE+1, SYSDATE+1.1);

INSERT INTO FlightSchedules(FlightID, AircraftID, DepartureTime, ArrivalTime)
VALUES (2, 2, SYSDATE+2, SYSDATE+2.2);



INSERT INTO Bookings(PassengerID, FlightID)
VALUES (1, 1);



INSERT INTO Tickets(BookingID, SeatNumber)
VALUES (1, 'A1');

